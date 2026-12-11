---
layout: article
title: 시스템 관리_86 Linux IPsec 및 WireGuard VPN 터널 MTU MSS 패킷 단편화와 블랙홀 해결 가이드
tags: [Linux, Network, VPN, WireGuard, IPsec, MTU, MSS-Clamping, PMTUD, Packet-Fragmentation, Troubleshooting]
keys: 261208-linux-network-086
---

- 출처 / 참고: IETF RFC 4459 (MTU and Fragmentation Issues with In-the-Network Tunneling), Linux Kernel Documentation (WireGuard & IPsec XFRM MTU/MSS Clamping), iptables-extensions(8)

> 명령어: `ping`, `tracepath`, `ip`, `iptables`, `nft`, `tcpdump`  
> 키워드: VPN Tunnel, WireGuard, IPsec, MTU, MSS Clamping, PMTUD Blackhole, ICMP Fragmentation Needed, TCPMSS, Don't Fragment  
> 사용처: 사내망-클라우드 간 VPN 터널(IPsec/WireGuard) 연결 후 Ping과 SSH 로그인까지는 정상이나 대용량 웹 페이지 로딩, API JSON 응답, 파일 다운로드가 멈추는 현상 해결

---

> 실행예제

VPN 터널(WireGuard `wg0` 또는 IPsec `vti0`) 수립 후 `ping` 테스트나 짧은 터미널 명령어는 잘 동작하지만, 웹 브라우저 접속 시 로딩이 무한 대기하거나 `curl`로 대용량 데이터를 받을 때 멈추는 **PMTUD(Path MTU Discovery) 블랙홀** 현상을 진단합니다.

```bash
# 1. VPN 터널 인터페이스(wg0) 및 물리 NIC(eth0)의 현재 MTU 설정 확인
$ ip link show | grep -E "eth0|wg0|vti0"
# 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
# 5: wg0: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1420 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000

# 2. 단편화 금지(DF: Don't Fragment) 플래그를 걸고 패킷 크기를 키워가며 실제 통과 가능한 최대 MTU 측정
# (1420 MTU 기준 IP 헤더 20B + ICMP 헤더 8B = 1392 바이트가 최대 페이로드)
$ ping -M do -s 1472 -c 2 10.200.0.1
# PING 10.200.0.1 (10.200.0.1) 1472(1500) bytes of data.
# ping: local error: message too long, mtu=1420
$ ping -M do -s 1392 -c 2 10.200.0.1
# 1400 bytes from 10.200.0.1: icmp_seq=1 ttl=64 time=12.4 ms
# -> 터널 내 실제 통과 가능한 최대 페이로드가 1392(전체 패킷 1420 바이트)임을 확인

# 3. tracepath를 이용한 경로 상의 PMTU(Path MTU) 자동 추적
$ tracepath -n 10.200.0.1
#  1?: [LOCALHOST]                        pmtu 1420
#  1:  10.200.0.1                                           12.512ms reached
#      Resume: pmtu 1420 hops 1 back 1

# 4. TCP 3-way 핸드셰이크 중 SYN 패킷의 MSS(Maximum Segment Size) 값 협상 상태 캡처
$ sudo tcpdump -ni wg0 'tcp[tcpflags] & tcp-syn != 0' -c 6
# 10:15:01.102 IP 10.10.10.20.48120 > 10.200.0.50.443: Flags [S], seq 1001, win 64240, options [mss 1460,...]
# -> 터널 MTU는 1420(최대 MSS 1380)인데 내부 서버가 여전히 물리 NIC 기준인 'mss 1460'을 광고하여 대용량 패킷이 터널 입구에서 폐기됨!
```

&nbsp;
&nbsp;

## 스크립트

리눅스 VPN 게이트웨이 서버에서 **1) 터널 인터페이스(`wg*`, `tun*`, `vti*`, `gre*`)의 MTU를 자동 스캔하여 최적의 TCP MSS(`MTU - 40`) 값을 산출**하고, **2) 커널 방화벽(`iptables` / `nftables`)에 `TCPMSS --clamp-mss-to-pmtu` 규칙이 누락되었는지 점검하여 즉시 적용**해 주는 진단/복구 쉘 스크립트입니다.

```bash
#!/bin/bash
# fix_vpn_mtu_mss.sh - Diagnose VPN tunnel MTU/MSS blackholes and apply TCP MSS clamping

TUN_IFACE=${1:-""}

echo "=========================================="
echo " [VPN 터널 MTU / MSS 블랙홀 진단 및 복구기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 방화벽 MSS Clamping 규칙 적용을 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

# 1. 터널 인터페이스 자동 탐지 (인자 미입력 시)
if [ -z "$TUN_IFACE" ]; then
    TUN_IFACE=$(ip -o link show up | awk -F': ' '{print $2}' | grep -E "^(wg|tun|vti|gre|ipsec)" | head -n 1)
fi

if [ -z "$TUN_IFACE" ] || [ ! -d "/sys/class/net/${TUN_IFACE}" ]; then
    echo "  [오류] 활성화된 VPN 터널 인터페이스를 찾을 수 없습니다."
    echo "  사용법: $0 <터널_인터페이스명> (예: $0 wg0)"
    exit 1
fi

TUN_MTU=$(cat "/sys/class/net/${TUN_IFACE}/mtu")
# IPv4 헤더(20B) + TCP 헤더(20B) = 40B 차감한 최적 MSS 산출
OPTIMAL_MSS=$((TUN_MTU - 40))

echo "  - 대상 터널 인터페이스 : ${TUN_IFACE}"
echo "  - 현재 설정된 터널 MTU : ${TUN_MTU} Bytes"
echo "  - 산출된 최적 TCP MSS  : ${OPTIMAL_MSS} Bytes"

# 2. 커널 ICMP 차단 여부 점검 (PMTUD 블랙홀 주원인)
echo -e "\n[1] 커널 ICMP 및 PMTUD 설정 점검:"
ICMP_IGNORE=$(sysctl -n net.ipv4.icmp_echo_ignore_all)
echo "  - icmp_echo_ignore_all : ${ICMP_IGNORE}"

# 방화벽에서 ICMP Type 3 Code 4 (Fragmentation Needed) 차단 여부 확인
if iptables -L INPUT -n 2>/dev/null | grep -qE "^(DROP|REJECT)\s+icmp" && ! iptables -L INPUT -n 2>/dev/null | grep -q "fragmentation-needed"; then
    echo "  [경고] 방화벽에서 ICMP 'fragmentation-needed' 패킷이 차단되어 PMTUD 블랙홀이 발생하고 있습니다!"
fi

# 3. iptables FORWARD 체인의 TCPMSS Clamping 규칙 존재 여부 확인 및 적용
echo -e "\n[2] 방화벽 TCP MSS Clamping 규칙 점검 및 적용:"
if iptables -t mangle -C FORWARD -o "$TUN_IFACE" -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu 2>/dev/null; then
    echo "  [정상] ${TUN_IFACE} 송신 방향 TCPMSS Clamping 규칙이 이미 적용되어 있습니다."
else
    echo "  [미설정] ${TUN_IFACE} 터널에 TCPMSS Clamping 규칙이 없습니다! 즉시 적용 중..."
    iptables -t mangle -A FORWARD -o "$TUN_IFACE" -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
    iptables -t mangle -A FORWARD -i "$TUN_IFACE" -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
    
    if [ $? -eq 0 ]; then
        echo "  [성공] 양방향 TCPMSS --clamp-mss-to-pmtu 규칙이 적용되었습니다."
        echo "  -> 이제 터널을 통과하는 모든 TCP 세션의 SYN 패킷 MSS가 자동으로 ${OPTIMAL_MSS} 이하로 조정됩니다."
    else
        echo "  [실패] iptables mangle 테이블 규칙 추가에 실패했습니다."
    fi
fi

# 4. 현재 적용된 mangle 테이블 TCPMSS 규칙 출력
echo -e "\n[3] 현재 활성화된 TCPMSS 규칙 목록:"
iptables -t mangle -L FORWARD -n -v | grep -i "TCPMSS" | sed 's/^/  /'

echo -e "\n=========================================="
echo " [진단 및 조치 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

VPN(WireGuard, IPsec, OpenVPN, GRE) 구축 직후 엔지니어들이 가장 당혹스러워하는 장애는 **"Ping도 나가고 SSH 접속도 되는데, 유독 웹 페이지가 하얗게 멈추거나 파일 전송 시 타임아웃이 나는 현상"**입니다. 이는 100% **터널 캡슐화 오버헤드(Encapsulation Overhead)로 인한 MTU 초과 및 PMTUD 블랙홀** 때문입니다.

### 1. 캡슐화 오버헤드와 PMTUD 블랙홀의 원리

일반 이더넷의 표준 MTU는 **1,500 바이트**이며, 여기서 IP 헤더(20B)와 TCP 헤더(20B)를 뺀 순수 데이터 크기인 **MSS(Maximum Segment Size)는 1,460 바이트**입니다.

1. 사내 서버는 자신이 일반 이더넷(MTU 1500)에 물려 있으므로 상대방 서버와 TCP 3-Way Handshake를 맺을 때 `MSS = 1460`으로 합의하고 1,500바이트 꽉 찬 패킷을 보냅니다.
2. 이 패킷이 VPN 게이트웨이에 도착하면 게이트웨이는 암호화를 위해 **외부 IP 헤더 + UDP/ESP 헤더 + 암호화 태그(WireGuard의 경우 총 60~80바이트)**를 앞부분에 추가로 덧붙입니다.
3. 결과적으로 패킷 전체 크기가 **1,560~1,580바이트**로 커져 물리 회선 한계(1,500바이트)를 초과합니다.
4. 현대 OS는 패킷에 `DF(Don't Fragment, 분할 금지)` 비트를 켜서 보내므로, 라우터는 이 패킷을 버리고 출발지 서버에게 `ICMP Type 3 Code 4 (Fragmentation Needed)` 알림을 보냅니다.
5. 하지만 중간 방화벽이 보안상 **모든 ICMP 패킷을 차단(Drop)**해 놓았기 때문에 출발지 서버는 패킷이 버려졌다는 사실을 영원히 모른 채 1,500바이트 패킷만 무한 재전송하다가 연결이 끊어집니다(**PMTUD 블랙홀**).

### 2. 프로토콜별 권장 터널 MTU 및 MSS 기준표

| VPN / 터널 프로토콜 | 캡슐화 오버헤드 | 권장 터널 MTU | 권장 TCP MSS |
| :--- | :--- | :--- | :--- |
| **일반 이더넷 (비터널)** | 0 Bytes | 1500 | 1460 |
| **WireGuard (IPv4 기준)** | 60 Bytes (IPv6 시 80B) | **1420** | **1380** |
| **IPsec (AES-256 + SHA-256 + NAT-T)** | 73 ~ 88 Bytes | **1400 ~ 1412** | **1360 ~ 1372** |
| **GRE / VXLAN 오버레이** | 24 ~ 50 Bytes | **1450** | **1410** |

### 3. 가장 확실한 영구 해결책: `TCPMSS Clamping`

방화벽의 ICMP 정책을 일일이 고치거나 사내 수백 대 서버의 NIC MTU를 전부 낮추는 것은 비현실적입니다. VPN 게이트웨이의 방화벽(`mangle` 테이블)에서 **터널을 통과하는 TCP `SYN` 패킷을 가로채어 MSS 값을 터널 MTU에 맞게 강제로 깎아주는(`--clamp-mss-to-pmtu`)** 것이 업계 표준 해결책입니다.

* **`iptables` 환경**:
  ```bash
  sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
  ```
* **`nftables` 환경**:
  ```bash
  sudo nft add rule inet filter forward tcp flags syn tcp option maxseg size set rt mtu
  ```

&nbsp;
&nbsp;

## 주의사항

1. **UDP 기반 애플리케이션(DNS, QUIC/HTTP3, VoIP)은 `TCPMSS`가 적용되지 않음**:
   * `TCPMSS Clamping`은 이름 그대로 TCP 핸드셰이크 패킷(`SYN`)의 헤더 옵션만 수정하므로 UDP 패킷에는 영향을 주지 못합니다. VPN 터널 위로 대용량 UDP 트래픽(예: QUIC 기반 웹 트래픽이나 대용량 DNS 응답)이 지나간다면 반드시 터널 인터페이스 자체의 MTU(`ip link set dev wg0 mtu 1400`)를 보수적으로 낮춰야 합니다.

2. **방화벽에서 ICMP Type 3 Code 4 (Packet Too Big) 허용 필수**:
   * 보안 정책상 모든 ICMP Echo(Ping)를 막더라도, 네트워크 정상 동작을 위한 필수 제어 메시지인 **`ICMPv4 Type 3 Code 4 (Fragmentation Needed)`** 및 **`ICMPv6 Type 2 (Packet Too Big)`**는 반드시 인바운드/아웃바운드 모두 허용해야 합니다.

3. **클라우드(AWS/NCP) VPN 연동 시 MSS 1360 고정 권고**:
   * 퍼블릭 클라우드 관리형 VPN 게이트웨이와 연동할 때는 클라우드 측에서 경로 계산에 따라 실제 유효 MTU가 1400 이하로 떨어지는 경우가 많으므로, 온프레미스 방화벽에서 `--clamp-mss-to-pmtu` 대신 명확한 상수값인 `--set-mss 1350` 또는 `1360`으로 고정 지정하는 것이 가장 안전합니다.