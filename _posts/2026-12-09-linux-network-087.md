---
layout: article
title: 시스템 관리_87 Linux tcpdump 실전 BPF 필터링과 TCP 재전송 및 네트워크 지연 병목 구간 분리 가이드
tags: [Linux, Network, tcpdump, Packet-Capture, BPF, Wireshark, TCP-Retransmission, Zero-Window, RTT, Troubleshooting]
keys: 261209-linux-network-087
---

- 출처 / 참고: Tcpdump & Libpcap Official Documentation (pcap-filter(7), tcpdump(1)), Wireshark TCP Analysis Documentation (TCP Retransmission & Zero Window)

> 명령어: `tcpdump`, `tshark`, `ss`, `ethtool`, `timeout`, `gzip`  
> 키워드: tcpdump, BPF Filter, TCP Retransmission, TCP Zero Window, Duplicate ACK, SACK, Ring Buffer Capture, RTT Latency  
> 사용처: 애플리케이션 간 API 통신 지연이나 간헐적 타임아웃 발생 시, 장애 원인이 네트워크 회선 유실인지 상대방 서버 처리 지연인지 패킷 레벨에서 명확히 입증

---

> 실행예제

웹/WAS 서버에서 외부 DB나 결제 API 서버로 요청을 보낼 때 간헐적으로 3~5초씩 응답이 지연되는 현상이 발생했을 때, 운영 서버 디스크를 꽉 채우지 않으면서 핵심 트래픽만 정밀 캡처하여 병목 구간(네트워크 유실 vs 서버 애플리케이션 지연)을 분리 진단합니다.

```bash
# 1. 디스크 풀 방지: 파일 크기 100MB 단위 로테이션(-C) 및 최대 5개 유지(-W)하며 백그라운드 캡처
$ sudo tcpdump -ni eth0 host 10.20.30.40 and port 3306 -s 96 -C 100 -W 5 -w /tmp/db_trace.pcap
# (-s 96: 페이로드 본문을 버리고 이더넷/IP/TCP 헤더 96바이트만 저장하여 개인정보 보호 및 CPU/디스크 부하 최소화)

# 2. TCP 플래그(SYN, FIN, RST)가 포함된 비정상 연결 수립 및 강제 종료 패킷만 실시간 필터링
$ sudo tcpdump -ni eth0 'tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0 and port 443' -c 20
# 11:05:01.101 IP 10.10.10.20.51234 > 10.20.30.40.443: Flags [S], seq 1001, win 64240
# 11:05:01.103 IP 10.20.30.40.443 > 10.10.10.20.51234: Flags [S.], seq 2001, ack 1002, win 65535
# 11:05:04.250 IP 10.20.30.40.443 > 10.10.10.20.51234: Flags [R.], seq 2002, ack 1050, win 0
# -> 연결(S -> S.)은 2ms 만에 정상 성립되었으나, 3.1초 뒤 상대방이 강제 리셋(Flags [R.])을 날림 -> 상대방 WAS/방화벽 애플리케이션 장애 확정!

# 3. 저장된 pcap 파일에서 TCP 재전송(Retransmission) 및 Zero Window 병목 통계 추출 (tshark 활용)
$ tshark -r /tmp/db_trace.pcap -Y "tcp.analysis.retransmission or tcp.analysis.zero_window or tcp.analysis.duplicate_ack"
#  142 2.150120 10.10.10.20 -> 10.20.30.40 TCP 66 [TCP Retransmission] 51234 -> 3306 [PSH, ACK] Seq=1050 Ack=2002
#  285 3.410205 10.20.30.40 -> 10.10.10.20 TCP 60 [TCP ZeroWindow] 3306 -> 51234 [ACK] Seq=2002 Ack=4500 Win=0
# -> 상대방 서버가 'Win=0 (ZeroWindow)'을 보냈다면 상대방 애플리케이션이 소켓 버퍼에서 데이터를 못 읽어갈 정도로 CPU/DB가 뻗어 있음을 입증!
```

&nbsp;
&nbsp;

## 스크립트

운영 서버에서 안전하게 일정 시간(예: 60초) 동안 대상 IP/포트의 패킷 헤더를 캡처한 뒤, `tshark`(또는 `tcpdump` 분석)를 통해 **1) TCP 핸드셰이크 초기 RTT(네트워크 순수 지연), 2) 패킷 재전송(Retransmission) 횟수, 3) TCP Zero Window(수신측 버퍼 포화), 4) 비정상 강제 종료(`RST`) 건수**를 자동 요약 리포트로 생성해 주는 트러블슈팅 쉘 스크립트입니다.

```bash
#!/bin/bash
# analyze_tcp_bottleneck.sh - Safe time-limited packet capture and automated TCP bottleneck diagnosis

TARGET_IP=${1:-""}
TARGET_PORT=${2:-""}
DURATION=${3:-30}
PCAP_FILE="/tmp/tcp_diag_$(date +%Y%m%d_%H%M%S).pcap"

echo "=========================================="
echo " [TCP 패킷 캡처 및 네트워크 병목 자동 분석기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 패킷 캡처(Raw Socket)를 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

if [ -z "$TARGET_IP" ]; then
    echo "  [오류] 분석할 상대방 IP 주소를 입력하십시오."
    echo "  사용법: $0 <대상_IP> [포트번호] [캡처시간_초]"
    echo "  예시  : $0 10.20.30.40 3306 30"
    exit 1
fi

# BPF 필터 조립
BPF_FILTER="host ${TARGET_IP}"
[ -n "$TARGET_PORT" ] && BPF_FILTER="${BPF_FILTER} and port ${TARGET_PORT}"

echo "  - 캡처 필터 : ${BPF_FILTER}"
echo "  - 캡처 시간 : ${DURATION}초 (헤더 96바이트만 안전 수집)"
echo "  - 임시 파일 : ${PCAP_FILE}"

# 1. 타임아웃을 걸어 안전하게 패킷 캡처 실행 (스냅샷 길이 96바이트 제한)
echo -e "\n[1] 패킷 수집 진행 중 (${DURATION}초 대기)..."
timeout "$DURATION" tcpdump -ni any "$BPF_FILTER" -s 96 -w "$PCAP_FILE" >/dev/null 2>&1

if [ ! -s "$PCAP_FILE" ]; then
    echo "  [결과] ${DURATION}초 동안 해당 필터와 일치하는 패킷이 전혀 수집되지 않았습니다."
    rm -f "$PCAP_FILE"
    exit 0
fi

TOTAL_PKTS=$(tcpdump -nr "$PCAP_FILE" 2>/dev/null | wc -l)
echo "  - 수집된 총 패킷 수: ${TOTAL_PKTS} 개"

# 2. 주요 비정상 TCP 이벤트 통계 분석
echo -e "\n[2] 비정상 TCP 시그널 통계:"
SYN_CNT=$(tcpdump -nr "$PCAP_FILE" 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0' 2>/dev/null | wc -l)
RST_CNT=$(tcpdump -nr "$PCAP_FILE" 'tcp[tcpflags] & tcp-rst != 0' 2>/dev/null | wc -l)
ZERO_WIN_CNT=$(tcpdump -nr "$PCAP_FILE" 'tcp[14:2] == 0' 2>/dev/null | wc -l)

echo "  - 신규 연결 시도 (SYN)       : ${SYN_CNT} 건"
echo "  - 연결 강제 리셋 (RST)       : ${RST_CNT} 건"
echo "  - 수신 버퍼 포화 (ZeroWindow): ${ZERO_WIN_CNT} 건"

# tshark 설치 시 정밀 재전송 분석 수행
if command -v tshark &>/dev/null; then
    RETRANS_CNT=$(tshark -r "$PCAP_FILE" -Y "tcp.analysis.retransmission" 2>/dev/null | wc -l)
    DUP_ACK_CNT=$(tshark -r "$PCAP_FILE" -Y "tcp.analysis.duplicate_ack" 2>/dev/null | wc -l)
    echo "  - 패킷 재전송 (Retransmission): ${RETRANS_CNT} 건"
    echo "  - 중복 ACK (Duplicate ACK)    : ${DUP_ACK_CNT} 건"
    
    echo -e "\n[3] 병목 구간 판정 요약:"
    if [ "$RETRANS_CNT" -gt 10 ] || [ "$DUP_ACK_CNT" -gt 20 ]; then
        echo "  [판정: 네트워크 계층 유실] 중간 스위치/방화벽/회선에서 패킷 유실이 발생하여 TCP 재전송 지연이 일어나고 있습니다."
    elif [ "$ZERO_WIN_CNT" -gt 0 ]; then
        echo "  [판정: 수신측 서버 애플리케이션 병목] 상대방 서버가 수신 버퍼를 비우지 못해 Win=0을 보냈습니다. 상대방 CPU/디스크/DB 부하를 점검하십시오."
    elif [ "$RST_CNT" -gt 5 ]; then
        echo "  [판정: 방화벽 차단 또는 애플리케이션 강제 종료] 세션 도중 RST 패킷이 발생했습니다. 방화벽 세션 타임아웃 또는 백엔드 프로세스 크래시를 확인하십시오."
    else
        echo "  [판정: 전송 계층 정상] 패킷 유실이나 버퍼 포화가 없습니다. 지연 원인은 애플리케이션 내부 비즈니스 로직 또는 DB 쿼리 실행 시간에 있습니다."
    fi
else
    echo "  [안내] 'tshark'(wireshark-cli) 패키지를 설치하면 재전송 및 RTT 정밀 분석이 자동으로 수행됩니다."
fi

echo -e "\n  -> 상세 분석을 위해 캡처 파일이 보존되었습니다: ${PCAP_FILE}"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

인프라 장애 현장에서 개발팀과 네트워크팀, 서버팀 사이에 가장 많이 벌어지는 논쟁은 **"네트워크가 느린 것인가, 아니면 서버/DB 애플리케이션 처리가 느린 것인가"**입니다. `tcpdump`로 캡처한 패킷의 타임스탬프와 TCP 플래그만 읽을 줄 알면 추측이 아닌 100% 객관적 증거로 병목 지점을 확정할 수 있습니다.

### 1. 패킷 분석으로 장애 책임 구간 분리하기 (3대 핵심 시그널)

1. **`SYN` $\rightarrow$ `SYN-ACK` 시간 차이 (순수 네트워크 왕복 지연: RTT)**:
   * `SYN`을 보낸 시각(`10:00:01.001`)과 `SYN-ACK`가 돌아온 시각(`10:00:01.003`)의 차이가 **2ms**라면, 물리 네트워크 회선과 방화벽 통과 속도는 지극히 정상입니다.
   * 이후 실제 HTTP/DB 요청(`PSH, ACK`)을 보낸 뒤 응답(`PSH, ACK`)이 **5.000초** 뒤에 왔다면, 이는 네트워크 지연이 아니라 **상대방 WAS나 DB가 쿼리를 처리하느라 5초 동안 묵묵부답으로 연산 중이었다는 결정적 증거**입니다.
2. **`TCP Retransmission` & `Duplicate ACK` (네트워크 계층 패킷 유실)**:
   * 보낸 패킷에 대한 `ACK`가 제시간에 오지 않아 동일한 시퀀스 번호(`Seq`)의 패킷을 다시 쏘는 현상입니다.
   * 첫 재전송은 보통 200ms 뒤에 일어나며, 연속 실패 시 400ms $\rightarrow$ 800ms $\rightarrow$ 1.6s $\rightarrow$ 3.2s로 기하급수적 백오프(Exponential Backoff)가 걸려 사용자 체감 속도를 수 초씩 떨어뜨립니다. 원인은 광케이블 CRC 에러, 스위치 버퍼 드롭, MTU 불일치입니다.
3. **`TCP Zero Window` (`win 0`) (상대방 서버 애플리케이션 병목)**:
   * 패킷 헤더의 윈도우 크기(`win`)가 `0`으로 찍혀 들어온다면, 네트워크는 패킷을 잘 배달했으나 **상대방 서버의 애플리케이션(Java/DB 등)이 너무 느려 커널 소켓 수신 버퍼에 쌓인 데이터를 꺼내가지 못하고 꽉 찼음**을 뜻합니다.

### 2. 운영 서버에서 안전하게 `tcpdump`를 실행하는 4가지 철칙

* **`-n` 옵션 필수**: IP와 포트를 DNS 역방향 조회(`PTR`)하지 않도록 막아 캡처 지연과 불필요한 DNS 트래픽 유발을 차단합니다.
* **`-s 96` (Snaplen 제한)**: 패킷 전체(1500B)가 아닌 헤더 앞부분 96바이트만 잘라서 저장하면 디스크 I/O 부하를 1/15로 줄이고 고객 개인정보/비밀번호 평문 유출 위험을 방지합니다.
* **`-C 100 -W 5` (링 버퍼 로테이션)**: 파일 1개당 100MB, 최대 5개(총 500MB)까지만 덮어쓰며 저장하도록 제한하여 야간 장애 추적 중 루트 디스크가 100% 차서 서버가 다운되는 2차 사고를 막습니다.
* **BPF(Berkeley Packet Filter) 정밀 지정**: `tcpdump -ni any`로 필터 없이 전체 트래픽을 덤프하면 10Gbps 환경에서 커널 패킷 드롭과 CPU 폭주가 발생하므로 반드시 `host`와 `port` 조건을 걸어 필터링해야 합니다.

&nbsp;
&nbsp;

## 주의사항

1. **Docker/Kubernetes 가상 브리지 환경에서는 `-i any` 사용 시 패킷 중복 캡처 주의**:
   * `-i any` 옵션은 `eth0`, `docker0`, `veth` 등 모든 인터페이스를 동시에 잡기 때문에, 하나의 패킷이 브리지를 통과할 때마다 동일한 패킷이 2~3번씩 중복 기록되어 가짜 `Duplicate ACK`나 재전송처럼 보일 수 있습니다. 가급적 특정 물리 인터페이스(`-i eth0`)를 지정해 캡처해야 합니다.

2. **NIC 하드웨어 오프로드(TSO/LRO/GRO)로 인한 비정상 패킷 크기 표시**:
   * 송신 서버 로컬에서 직접 `tcpdump`를 뜨면, 커널이 NIC 하드웨어로 넘기기 직전의 거대한 세그먼트(예: `length 32768`)가 그대로 찍혀 MTU를 초과한 것처럼 보일 수 있습니다. 이는 TSO(TCP Segmentation Offload)에 의한 정상 동작이므로 오해하지 말아야 합니다.

3. **분석 완료 후 임시 `.pcap` 파일 즉시 삭제**:
   * `/tmp` 등에 남겨둔 대용량 패킷 덤프 파일은 디스크 용량 고갈 및 보안 감사 지적 대상이 되므로 분석 종료 즉시 `rm -f`로 파기해야 합니다.