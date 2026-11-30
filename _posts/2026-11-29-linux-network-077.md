---
layout: article
title: 시스템 관리_77 Linux ARP 캐시 테이블 포화 Neighbor Table Overflow 및 중복 IP 충돌 해결 가이드
tags: [Linux, Network, Security, ARP, Neighbor-Table-Overflow, IP-Conflict, arping, arp_ignore, Gratuitous-ARP, Troubleshooting]
keys: 261129-linux-network-077
---

- 출처 / 참고: Linux Kernel Documentation (IP Sysctl - ARP parameters & gc_thresh), IETF RFC 826 (An Ethernet Address Resolution Protocol), IETF RFC 5227 (IPv4 Address Conflict Detection)

> 명령어: `ip neigh`, `arping`, `tcpdump`, `dmesg`, `sysctl`, `arp`  
> 키워드: ARP Table Overflow, Neighbor table overflow, gc_thresh1, gc_thresh2, gc_thresh3, IP Conflict, Gratuitous ARP, arp_ignore, arp_announce  
> 사용처: 대규모 L2 서브넷(/16, /20) 환경에서 'Neighbour table overflow' 커널 에러로 통신이 두절되거나, 동일 IP 할당/VIP 절체 후 잘못된 MAC 캐시로 패킷이 엉뚱한 서버로 흘러가는 장애 해결

---

> 실행예제

대규모 사설 네트워크나 가상화 브리지 환경에서 특정 호스트로의 핑이나 TCP 연결이 갑자기 실패하고 커널 로그에 `Neighbour table overflow`가 찍히거나, 동일 IP를 가진 두 장비 간 충돌로 연결이 간헐적으로 끊기는 현상을 진단합니다.

```bash
# 1. 커널 로그에서 ARP 이웃 테이블 오버플로우(Neighbour table overflow) 확인
$ sudo dmesg -T | grep -iE "neighbour|arp|overflow"
# [Sun Nov 29 10:12:04 2026] net_ratelimit: 482 callbacks suppressed
# [Sun Nov 29 10:12:04 2026] neighbour: arp_cache: neighbor table overflow!
# -> 커널이 관리하는 ARP 엔트리 수가 최대 한계치(gc_thresh3, 기본 1024개)를 초과하여 신규 MAC 주소 학습을 거부함

# 2. 현재 커널 ARP 테이블 엔트리 개수 및 가비지 컬렉션 임계치 확인
$ ip neigh show | wc -l
# 1024
$ sysctl net.ipv4.neigh.default.gc_thresh1 net.ipv4.neigh.default.gc_thresh2 net.ipv4.neigh.default.gc_thresh3
# net.ipv4.neigh.default.gc_thresh1 = 128
# net.ipv4.neigh.default.gc_thresh2 = 512
# net.ipv4.neigh.default.gc_thresh3 = 1024

# 3. 중복 IP(IP Conflict) 및 비정상 MAC 변경 여부 탐색 (arping)
$ sudo arping -D -I eth0 -c 3 10.10.10.50
# ARPING 10.10.10.50 from 0.0.0.0 eth0
# Unicast reply from 10.10.10.50 [00:50:56:8A:11:22]  0.612ms
# Unicast reply from 10.10.10.50 [00:50:56:9B:33:44]  0.845ms
# -> 동일한 IP(10.10.10.50)에 대해 서로 다른 두 개의 MAC 주소가 동시에 응답하고 있음(IP 충돌 확정)!

# 4. 특정 인터페이스 ARP 캐시 내 FAILED / STALE 엔트리 상태 점검
$ ip neigh show dev eth0 | grep -E "FAILED|INCOMPLETE"
# 10.10.10.99 dev eth0  FAILED
```

&nbsp;
&nbsp;

## 스크립트

리눅스 서버에서 **1) 현재 ARP 캐시 테이블의 총 엔트리 수와 `gc_thresh` 상한선 대비 포화율을 점검하고 임계치 초과 시 8192 수준으로 자동 증설**하며, **2) 동일한 L2 대역 내 중복 IP(Duplicate IP) 응답이 존재하는지 `arping`으로 스캔**하고, **3) 다중 NIC 환경에서의 ARP Flux(엉뚱한 인터페이스로 ARP 응답) 차단 파라미터(`arp_ignore`, `arp_announce`)를 검증**하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# diagnose_arp_issues.sh - Diagnose ARP table overflow, duplicate IP conflicts, and ARP flux on Linux

CHECK_IFACE=${1:-""}

echo "=========================================="
echo " [Linux ARP 캐시 포화 및 중복 IP 정밀 진단기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 커널 ARP 파라미터 및 arping 실행을 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

if [ -z "$CHECK_IFACE" ]; then
    CHECK_IFACE=$(ip route | awk '/default/ {print $5}' | head -n 1)
fi

# 1. ARP 테이블 점유율 및 gc_thresh 임계치 점검
CURR_ENTRIES=$(ip neigh show | wc -l)
THRESH1=$(sysctl -n net.ipv4.neigh.default.gc_thresh1)
THRESH2=$(sysctl -n net.ipv4.neigh.default.gc_thresh2)
THRESH3=$(sysctl -n net.ipv4.neigh.default.gc_thresh3)

USAGE_PCT=$(awk "BEGIN {printf \"%.1f\", ($CURR_ENTRIES / $THRESH3) * 100}")

echo -e "\n[1] 커널 ARP 이웃 테이블(Neighbor Table) 포화도:"
echo "  - 현재 ARP 엔트리 수 : ${CURR_ENTRIES} 개"
echo "  - 임계치 설정 (1/2/3): ${THRESH1} / ${THRESH2} / ${THRESH3} (포화율: ${USAGE_PCT}%)"

if [ "$THRESH3" -le 1024 ] || [ $(awk "BEGIN {print ($USAGE_PCT > 75.0)}") -eq 1 ]; then
    echo "  [경고] 대규모 서브넷(/16, /20) 또는 컨테이너 환경에서 ARP 오버플로우 위험이 높습니다!"
    echo "  -> gc_thresh 상향 튜닝 적용 중 (1024 / 4096 / 8192)..."
    
    SYSCTL_ARP="/etc/sysctl.d/99-arp-tuning.conf"
    cat << 'EOF' > "$SYSCTL_ARP"
# Prevent Neighbour table overflow in large L2 subnets
net.ipv4.neigh.default.gc_thresh1 = 1024
net.ipv4.neigh.default.gc_thresh2 = 4096
net.ipv4.neigh.default.gc_thresh3 = 8192
EOF
    sysctl -p "$SYSCTL_ARP" >/dev/null 2>&1
    echo "  [성공] ARP 캐시 최대 한도를 8,192개로 확장했습니다."
fi

# 2. 내 서버 IP에 대한 중복 IP(IP Conflict) 충돌 검사
if [ -n "$CHECK_IFACE" ] && command -v arping &>/dev/null; then
    MY_IP=$(ip -4 addr show "$CHECK_IFACE" | awk '/inet / {print $2}' | cut -d'/' -f1 | head -n 1)
    if [ -n "$MY_IP" ]; then
        echo -e "\n[2] 로컬 인터페이스(${CHECK_IFACE} - ${MY_IP}) 중복 IP 충돌 검사:"
        DUP_OUT=$(arping -D -I "$CHECK_IFACE" -c 2 -w 2 "$MY_IP" 2>&1)
        if echo "$DUP_OUT" | grep -q "Unicast reply"; then
            echo "  [치명적 경고] 네트워크 상의 다른 장비가 동일한 IP(${MY_IP})를 사용하고 있습니다!"
            echo "$DUP_OUT" | grep "Unicast reply" | sed 's/^/    /'
        else
            echo "  [정상] 동일 서브넷 내 중복 IP 충돌이 감지되지 않았습니다."
        fi
    fi
fi

# 3. 다중 NIC 환경에서의 ARP Flux(비정상 인터페이스 ARP 응답) 설정 점검
echo -e "\n[3] 다중 NIC ARP 응답 격리(arp_ignore / arp_announce) 설정:"
ARP_IGNORE=$(sysctl -n net.ipv4.conf.all.arp_ignore)
ARP_ANNOUNCE=$(sysctl -n net.ipv4.conf.all.arp_announce)
echo "  - net.ipv4.conf.all.arp_ignore   : ${ARP_IGNORE} (권장: 1)"
echo "  - net.ipv4.conf.all.arp_announce : ${ARP_ANNOUNCE} (권장: 2)"

if [ "$ARP_IGNORE" -eq 0 ]; then
    echo "  [안내] 동일 서브넷에 2개 이상의 NIC가 연결된 경우 arp_ignore=1, arp_announce=2 설정을 권장합니다."
fi

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

L2 이더넷 구간에서 IP 주소를 물리 MAC 주소로 변환하는 **ARP(Address Resolution Protocol)**는 단순해 보이지만, 네트워크 규모가 커지거나 고가용성(HA) VIP 환경이 도입되면 치명적인 통신 단절을 일으킵니다.

### 1. `Neighbour table overflow` 발생 원리

리눅스 커널은 메모리 고갈을 막기 위해 ARP 캐시 엔트리 개수에 3단계 임계치를 둡니다.
* **`gc_thresh1` (기본 128)**: 엔트리 수가 이 값 미만이면 가비지 컬렉션(GC)을 수행하지 않습니다.
* **`gc_thresh2` (기본 512)**: 이 값을 초과하면 5초 유예 후 오래된 엔트리를 정리하는 소프트 임계치입니다.
* **`gc_thresh3` (기본 1024)**: 하드 임계치입니다. `/16`(65,536개 호스트)처럼 브로드캐스트 도메인이 넓은 망이나 수천 개의 파드(Pod)가 떠 있는 쿠버네티스 노드에서는 1,024개가 순식간에 차버리며, 이후 들어오는 모든 신규 호스트 통신이 차단됩니다.

### 2. HA VIP(Keepalived / Pacemaker) 절체 시 ARP 캐시 갱신 문제 (GARP)

Active-Standby 이중화 서버에서 Active 노드가 죽고 Standby 노드가 VIP(`10.10.10.100`)를 가져갔음에도 외부에서 접속이 안 되는 경우가 있습니다.
* Standby 노드가 VIP를 할당받은 직후 네트워크 전체에 **"이제 이 IP는 내 MAC 주소다"**라고 브로드캐스트하는 **Gratuitous ARP (GARP)** 패킷을 쏘지 않거나, 상위 스위치/방화벽 보안 기능(DAI: Dynamic ARP Inspection)이 GARP 패킷을 스푸핑 공격으로 오인해 차단하면, 주변 장비들이 여전히 죽은 Active 서버의 옛날 MAC 주소로 패킷을 보내게 됩니다.
* 수동 GARP 강제 발송 명령:
  ```bash
  sudo arping -U -I eth0 -c 3 10.10.10.100
  ```

### 3. 다중 NIC 환경의 ARP Flux 현상 방지

한 서버의 `eth0`과 `eth1`에 같은 서브넷 대역의 IP가 각각 부여되어 있을 때, 리눅스 커널은 기본적으로 IP를 NIC가 아닌 **호스트 전체에 귀속**된 것으로 봅니다. 따라서 `eth0` IP에 대한 ARP 질의가 `eth1`로 들어오면 `eth1`이 자신의 MAC 주소로 대답해 버리는 **ARP Flux**가 발생합니다.

```ini
# /etc/sysctl.d/99-arp-flux.conf
# 해당 인터페이스에 직접 할당된 IP 주소에 대해서만 ARP 응답 허용
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.default.arp_ignore = 1

# 송신 패킷의 출발지 IP와 일치하는 인터페이스의 MAC으로 ARP 요청 발송
net.ipv4.conf.all.arp_announce = 2
net.ipv4.conf.default.arp_announce = 2
```

&nbsp;
&nbsp;

## 주의사항

1. **L4 로드밸런서 DSR(Direct Server Return) 백엔드 서버는 `arp_ignore=1` 필수**:
   * DSR 구성 시 백엔드 리눅스 서버의 루프백(`lo:0`)에 L4와 동일한 VIP를 등록합니다. 이때 `arp_ignore=1`과 `arp_announce=2`를 설정하지 않으면, 백엔드 서버가 직접 스위치의 ARP 질의에 응답해 버려 L4 로드밸런서를 거치지 않고 트래픽이 단일 서버로 쏠리는 **VIP 하이재킹 장애**가 발생합니다.

2. **ARP 스푸핑(ARP Spoofing) 의심 시 스위치 DAI(Dynamic ARP Inspection) 점검**:
   * 특정 서버의 ARP 테이블에서 게이트웨이 IP의 MAC 주소가 수시로 바뀌거나 알 수 없는 단말 MAC으로 변조된다면, 동일 VLAN 내 감염된 PC나 비인가 장비가 ARP 스푸핑 공격을 수행 중인 것입니다. 즉시 L2 스위치에서 DHCP Snooping 및 DAI 기능을 활성화하여 비인가 ARP 패킷을 차단해야 합니다.

3. **손상된 로컬 ARP 캐시 수동 초기화 방법**:
   * IP 충돌이나 장비 교체 후에도 통신이 복구되지 않는다면 로컬 커널의 오래된 ARP 캐시를 강제로 비워야 합니다.
   * 전체 플러시 명령: `sudo ip -s -s neigh flush all`