---
layout: article
title: 시스템 관리_82 Linux 커널 SYN Flood DDoS 방어 및 TCP SYN Cookies 튜닝 해결 가이드
tags: [Linux, Security, DDoS, SYN-Flood, SYN-Cookies, TCP-Backlog, sysctl, iptables, Network-Security, Troubleshooting]
keys: 261204-linux-network-082
---

- 출처 / 참고: IETF RFC 4987 (TCP SYN Flooding Attacks and Common Mitigations), Linux Kernel Documentation (IP Sysctl - tcp_syncookies & tcp_max_syn_backlog), Cloudflare DDoS Mitigation Architecture Guide

> 명령어: `ss`, `netstat`, `sysctl`, `tcpdump`, `iptables`, `conntrack`  
> 키워드: SYN Flood, DDoS Mitigation, TCP SYN Cookies, tcp_syncookies, SYN_RECV, tcp_max_syn_backlog, tcp_synack_retries, Half-Open Connection  
> 사용처: 외부에서 대량의 위조된 TCP SYN 패킷이 유입되어 서버의 반열림(SYN_RECV) 연결 대기열이 포화되고 정상 사용자의 웹 서비스 접속이 마비되는 L4 DDoS 장애 대응

---

> 실행예제

외부 인터넷에 노출된 웹/프록시 서버로 비정상적인 대량 트래픽이 인입되면서 정상적인 사용자 접속이 타임아웃되고 있을 때, 커널의 `SYN_RECV` 소켓 폭증 여부와 SYN Flood 드롭 통계를 진단합니다.

```bash
# 1. TCP 상태별 소켓 분포 집계 (SYN_RECV 급증 여부 확인)
$ ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c | sort -nr
#   14820 SYN-RECV
#    1240 ESTAB
#     410 TIME-WAIT
# -> 반열림 상태인 SYN-RECV 소켓이 14,820개에 달해 정상 핸드셰이크를 방해하고 있음

# 2. 커널 네트워크 통계에서 SYN 백로그 오버플로우 및 SYN Cookies 발동 이력 확인
$ netstat -s | grep -iE "SYNs to LISTEN|cookies|dropped"
#     45120 SYNs to LISTEN sockets dropped
#     189400 SYN cookies sent
#     120 SYN cookies received
# -> 정상 ACK가 돌아오지 않는 위조 SYN 패킷(18만 건 이상)이 쏟아져 SYN Cookies가 자동 발동됨

# 3. 현재 커널의 SYN 방어 핵심 파라미터 설정 확인
$ sysctl net.ipv4.tcp_syncookies net.ipv4.tcp_max_syn_backlog net.ipv4.tcp_synack_retries
# net.ipv4.tcp_syncookies = 1
# net.ipv4.tcp_max_syn_backlog = 1024
# net.ipv4.tcp_synack_retries = 5
# -> tcp_synack_retries가 5회로 되어 있어 공격자의 가짜 IP로 SYN-ACK를 5번씩 재전송하느라 소켓 메모리를 63초간 점유함!

# 4. tcpdump로 무작위 출발지 IP에서 쏟아지는 비정상 SYN 패킷 패턴 캡처
$ sudo tcpdump -ni eth0 'tcp[tcpflags] == tcp-syn' -c 15
# 09:20:01.001 IP 45.12.88.10.41201 > 203.0.113.50.443: Flags [S], seq 1029384, win 1024, length 0
# 09:20:01.001 IP 185.220.101.4.55120 > 203.0.113.50.443: Flags [S], seq 9928172, win 1024, length 0
# -> 윈도우 크기(win 1024)가 고정되고 TCP 옵션이 없는 전형적인 봇넷 SYN Flood 패턴 확인
```

&nbsp;
&nbsp;

## 스크립트

리눅스 서버에서 **1) 실시간 `SYN_RECV` 소켓 비율과 백로그 큐 포화 상태를 점검하여 SYN Flood 공격 징후를 조기 탐지**하고, **2) 커널의 `tcp_syncookies`, `tcp_max_syn_backlog`, `tcp_synack_retries` 파라미터를 L4 DDoS 방어 표준으로 즉시 최적화**하며, **3) `iptables` 해시리밋(`hashlimit`) 기반의 출발지별 초당 SYN 패킷 속도 제한 규칙**을 제시하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# harden_syn_flood_defense.sh - Diagnose SYN Flood DDoS attacks and harden Linux kernel TCP stack

echo "=========================================="
echo " [Linux 커널 SYN Flood DDoS 진단 및 방어기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 커널 TCP 파라미터 튜닝을 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

# 1. 현재 SYN_RECV 소켓 수 및 비율 분석
SYN_RECV_CNT=$(ss -tan state syn-recv | wc -l)
# 헤더 줄 제외 보정
[ "$SYN_RECV_CNT" -gt 0 ] && SYN_RECV_CNT=$((SYN_RECV_CNT - 1))
ESTAB_CNT=$(ss -tan state established | wc -l)
[ "$ESTAB_CNT" -gt 0 ] && ESTAB_CNT=$((ESTAB_CNT - 1))

echo -e "\n[1] 현재 TCP 핸드셰이크 소켓 분포:"
echo "  - 반열림 소켓 (SYN-RECV)    : ${SYN_RECV_CNT} 개"
echo "  - 정상 연결 (ESTABLISHED)   : ${ESTAB_CNT} 개"

if [ "$SYN_RECV_CNT" -gt 1000 ]; then
    echo "  [치명적 경고] SYN-RECV 소켓이 1,000개를 초과했습니다! 현재 SYN Flood 공격이 유입 중일 가능성이 높습니다!"
fi

# 2. 커널 SYN 방어 파라미터 점검
CUR_COOKIES=$(sysctl -n net.ipv4.tcp_syncookies)
CUR_SYN_BACKLOG=$(sysctl -n net.ipv4.tcp_max_syn_backlog)
CUR_SYNACK_RET=$(sysctl -n net.ipv4.tcp_synack_retries)

echo -e "\n[2] 현재 커널 TCP SYN 방어 설정:"
echo "  - tcp_syncookies       : ${CUR_COOKIES} (권장: 1)"
echo "  - tcp_max_syn_backlog  : ${CUR_SYN_BACKLOG} (권장: 8192)"
echo "  - tcp_synack_retries   : ${CUR_SYNACK_RET} (권장: 2)"

# 3. 커널 DDoS 방어 최적화 적용
echo -e "\n[3] 커널 SYN Flood 방어 파라미터 영구 적용 중..."
SYSCTL_DDOS="/etc/sysctl.d/99-ddos-syn-defense.conf"

cat << 'EOF' > "$SYSCTL_DDOS"
# Enable TCP SYN Cookies to prevent SYN backlog exhaustion
net.ipv4.tcp_syncookies = 1

# Increase SYN backlog queue and socket listen backlog
net.ipv4.tcp_max_syn_backlog = 8192
net.core.somaxconn = 8192
net.core.netdev_max_backlog = 16384

# Reduce SYN-ACK retries to release half-open connections faster (2 retries = ~7 seconds)
net.ipv4.tcp_synack_retries = 2
net.ipv4.tcp_syn_retries = 2

# Ignore bogus ICMP error responses and protect against IP spoofing
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.conf.all.rp_filter = 1
EOF

sysctl -p "$SYSCTL_DDOS" >/dev/null 2>&1
echo "  [성공] 커널 TCP 스택 DDoS 방어 설정 반영 완료 (${SYSCTL_DDOS})."

# 4. 출발지 IP별 초당 SYN 패킷 속도 제한(Rate Limiting) 방화벽 규칙 안내
echo -e "\n[4] 추가 방화벽(iptables) 출발지 IP당 SYN 속도 제한 권장 규칙:"
echo "  -> 단일 공격자 IP가 초당 30개 이상의 신규 TCP 연결을 시도할 경우 커널에서 즉시 폐기:"
echo "  iptables -N SYN_FLOOD"
echo "  iptables -A INPUT -p tcp --syn -j SYN_FLOOD"
echo "  iptables -A SYN_FLOOD -m hashlimit --hashlimit-name syn_limit --hashlimit-mode srcip --hashlimit-above 30/sec --hashlimit-burst 60 -j DROP"
echo "  iptables -A SYN_FLOOD -j RETURN"

echo -e "\n=========================================="
echo " [진단 및 튜닝 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

**SYN Flood**는 TCP 프로토콜의 3-Way Handshake 구조적 허점을 노리는 가장 고전적이면서도 여전히 강력한 L4 계층 DDoS 공격입니다.

### 1. SYN Flood 공격 원리와 커널 메모리 고갈 과정

1. 공격자가 존재하지 않는 위조된 출발지 IP(IP Spoofing)를 달아 대상 서버로 대량의 `SYN` 패킷을 보냅니다.
2. 서버 커널은 각 `SYN` 요청마다 연결 상태 정보를 저장하기 위해 커널 메모리에 `request_sock` 구조체를 할당(SYN Backlog Queue 적재)하고, 위조된 IP를 향해 `SYN-ACK` 응답을 보낸 뒤 마지막 `ACK`를 기다리는 **`SYN_RECV`** 상태에 들어갑니다.
3. 가짜 IP이므로 `ACK`는 영원히 돌아오지 않습니다. 리눅스 커널 기본값(`tcp_synack_retries = 5`) 상태에서는 1초 $\rightarrow$ 2초 $\rightarrow$ 4초 $\rightarrow$ 8초 $\rightarrow$ 16초 $\rightarrow$ 32초 간격으로 **총 63초 동안 소켓 메모리를 붙잡고 재전송**합니다.
4. 그 사이 수만 개의 가짜 요청이 들어오면 `SYN Backlog Queue`가 100% 꽉 차면서, 정상 사용자의 `SYN` 패킷이 모두 버려져 웹 서비스가 전면 불능에 빠집니다.

### 2. TCP SYN Cookies의 동작 메커니즘

`net.ipv4.tcp_syncookies = 1`이 활성화되어 있으면, 백로그 큐가 가득 찼을 때 커널은 더 이상 서버 메모리에 반열림 연결 상태를 저장하지 않습니다.
* 대신 서버는 클라이언트의 IP, 포트, 타임스탬프와 서버 비밀키를 해싱하여 생성한 **암호학적 쿠키 값을 `SYN-ACK` 패킷의 초기 시퀀스 번호(ISN: Initial Sequence Number)**에 심어서 보냅니다.
* 정상 클라이언트라면 이 시퀀스 번호에 `+1`을 더한 `ACK` 패킷을 돌려보낼 것이고, 서버는 그 `ACK` 패킷의 시퀀스 번호를 역산해 쿠키가 유효함을 검증한 뒤에야 비로소 서버 메모리에 정식 소켓(`ESTABLISHED`)을 할당합니다.
* 가짜 IP를 쓴 공격자는 `ACK`를 보낼 수 없으므로 **서버 메모리를 단 1바이트도 소모시키지 못하고 방어**됩니다.

### 3. `tcp_synack_retries` 단축 효과

* `tcp_synack_retries = 5` (기본값): 약 63초간 반열림 소켓 점유
* `tcp_synack_retries = 2` (권장값): 약 7초 만에 타임아웃 처리 후 메모리 즉시 회수

&nbsp;
&nbsp;

## 주의사항

1. **SYN Cookies 발동 시 일부 고성능 TCP 확장 옵션(Window Scaling, SACK) 제약**:
   * SYN Cookies는 백로그 큐가 가득 찬 비상 상황에서만 작동하며, 시퀀스 번호 32비트 공간 안에 상태 정보를 우겨넣어야 하므로 TCP `Window Scaling`이나 `TSO/SACK` 같은 고급 옵션 정보가 일부 제한될 수 있습니다. 따라서 평시 트래픽에서 SYN Cookies가 불필요하게 발동하지 않도록 `tcp_max_syn_backlog`와 `somaxconn`을 8192 이상으로 넉넉히 늘려두는 것이 우선입니다.

2. **대규모 볼류메트릭(Volumetric) 회선 포화 공격 시 한계**:
   * 커널 튜닝과 `iptables` 방어는 서버의 CPU/메모리 고갈을 막아주지만, 공격 트래픽 자체가 IDC 인입 회선 대역폭(예: 1Gbps 또는 10Gbps)을 100% 물리적으로 꽉 채워버리는 대역폭 공격(UDP Flood, DNS Amplification 등)에는 호스트 단독으로 방어가 불가능합니다. 이 경우 반드시 상위 통신사(ISP)의 **클린존(Clean Zone / Blackhole RTBH)** 또는 **Cloudflare / AWS Shield 같은 클라우드 스크러빙 센터**로 트래픽을 우회시켜야 합니다.

3. **정상 프록시/NAT 게이트웨이 트래픽 오탐 차단 주의**:
   * `iptables`에서 출발지 IP당 SYN 속도 제한(`hashlimit`)을 걸 때 임계치를 너무 낮게(예: 초당 5회) 잡으면, 수백 명의 직원이 하나의 공인 IP로 접속하는 대기업/관공서 사용자들이 정상 접속 시에도 차단될 수 있으므로 사내 프록시 IP 대역은 화이트리스트로 예외 처리해야 합니다.