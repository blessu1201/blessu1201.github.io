---
layout: article
title: 시스템 관리_79 HAProxy 및 Nginx L4 L7 로드밸런서 502 Bad Gateway 및 504 Gateway Timeout 해결 가이드
tags: [Network, Load-Balancer, HAProxy, Nginx, 502-Bad-Gateway, 504-Gateway-Timeout, Keepalive, somaxconn, Troubleshooting]
keys: 261201-linux-network-079
---

- 출처 / 참고: HAProxy Enterprise Documentation (Troubleshooting 502 & 504 Errors, HTTP Keep-Alive), Nginx Admin Guide (Reverse Proxy & Upstream Keepalive Tuning), Linux man-pages (ss(8), sysctl(8))

> 명령어: `ss`, `curl`, `haproxy`, `nginx`, `tail`, `sysctl`  
> 키워드: Load Balancer, HAProxy, Nginx, 502 Bad Gateway, 504 Gateway Timeout, somaxconn, Upstream Keepalive, Connection Reset, Backend Timeout  
> 사용처: 앞단 L7 로드밸런서(HAProxy/Nginx)를 통과하는 웹 및 API 서비스에서 간헐적 502/504 에러가 발생하여 사용자 요청이 실패하는 장애 해결

---

> 실행예제

로드밸런서(Nginx 또는 HAProxy) 앞단에서 간헐적으로 `502 Bad Gateway` 또는 `504 Gateway Timeout` 응답이 반환될 때, 로드밸런서 에러 로그, 백엔드 WAS의 소켓 대기열(Listen Queue) 오버플로우 여부, 그리고 Keepalive 타임아웃 불일치를 진단합니다.

```bash
# 1. Nginx 로드밸런서 에러 로그에서 502(연결 거부/리셋)와 504(응답 시간 초과) 구분 확인
$ sudo tail -n 30 /var/log/nginx/error.log | grep -E "502|504|upstream"
# [출력 예시 A - 502 Bad Gateway: 백엔드가 소켓을 끊거나 받지 못함]
# 2026/12/01 10:15:10 [error] 4120#4120: *89124 recv() failed (104: Connection reset by peer) while reading response header from upstream
# [출력 예시 B - 504 Gateway Timeout: 백엔드 쿼리/로직 처리 지연]
# 2026/12/01 10:16:45 [error] 4120#4120: *89510 upstream timed out (110: Connection timed out) while reading response header from upstream

# 2. 백엔드 WAS 서버 관점: 소켓 백로그 큐(Listen Queue) 오버플로우 드롭 확인
$ ss -tlnp | grep :8080
# LISTEN 129    128          *:8080               *:*    users:(("java",pid=5120,fd=45))
# -> Recv-Q(129)가 Send-Q(128, 커널 somaxconn 기본값)를 초과하여 신규 연결 요청이 커널 단에서 드롭됨!

$ netstat -s | grep -iE "listen queue|SYNs to LISTEN"
#     14520 times the listen queue of a socket overflowed
#     14520 SYNs to LISTEN sockets dropped
# -> 백엔드 소켓 백로그 오버플로우로 인해 14,520건의 로드밸런서 연결이 502 에러로 튕겨나감 확인

# 3. HAProxy 상태 소켓(Stats Socket)에서 백엔드 서버별 세션 큐 및 에러 카운트 조회
$ echo "show stat" | sudo socat stdio /var/run/haproxy.sock | awk -F',' 'NR==1 || $2=="BACKEND" || $18=="DOWN" {print $1, $2, $18, $14, $15}'
# web_backend BACKEND UP 4520 120
# -> econ(연결 에러) 및 eresp(응답 에러) 카운터 급증 여부 확인
```

&nbsp;
&nbsp;

## 스크립트

로드밸런서 및 백엔드 WAS 노드에서 **1) 최근 웹 로그의 502 vs 504 에러 비율을 자동 분류하고, 2) 커널 소켓 백로그(`net.core.somaxconn`) 및 임시 포트 고갈 상태를 점검하며, 3) Nginx/HAProxy와 백엔드 간 Keepalive 타임아웃 비대칭(Race Condition) 위험을 진단**하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# diagnose_lb_502_504.sh - Diagnose L7 Load Balancer 502 Bad Gateway and 504 Gateway Timeout issues

NGINX_ERR_LOG=${1:-"/var/log/nginx/error.log"}

echo "=========================================="
echo " [L7 로드밸런서 502 / 504 장애 정밀 진단기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 커널 소켓 통계 및 로그 분석을 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

# 1. 커널 소켓 Listen Queue 오버플로우 점검 (502 에러 핵심 주원인)
echo -e "\n[1] 커널 소켓 백로그(somaxconn) 및 오버플로우 점검:"
SOMAXCONN=$(sysctl -n net.core.somaxconn)
SYN_BACKLOG=$(sysctl -n net.ipv4.tcp_max_syn_backlog)
OVERFLOW_CNT=$(netstat -s 2>/dev/null | awk '/listen queue of a socket overflowed/ {print $1}')

echo "  - 현재 net.core.somaxconn         : ${SOMAXCONN} (권장: 4096 이상)"
echo "  - 현재 tcp_max_syn_backlog        : ${SYN_BACKLOG} (권장: 4096 이상)"
echo "  - 누적 소켓 백로그 오버플로우 횟수: ${OVERFLOW_CNT:-0} 회"

if [ "$SOMAXCONN" -lt 1024 ] || [ "${OVERFLOW_CNT:-0}" -gt 0 ]; then
    echo "  [경고] 소켓 대기열(Listen Queue) 부족으로 트래픽 폭증 시 502 Connection Reset이 발생합니다!"
    echo "  -> 즉시 튜닝 권장: sysctl -w net.core.somaxconn=4096 net.ipv4.tcp_max_syn_backlog=4096"
fi

# 2. 현재 리스닝 중인 웹/WAS 포트의 큐 포화 여부 확인
echo -e "\n[2] 로컬 리스닝 포트(80/443/8080/8443) 큐 점유 상태:"
ss -tln | awk '$4 ~ /:(80|443|8080|8443)$/ {printf "  - 포트: %-22s | 현재대기(Recv-Q): %-6s | 한계(Send-Q): %s\n", $4, $2, $3}'

# 3. Nginx 에러 로그 502 vs 504 원인 분류
if [ -f "$NGINX_ERR_LOG" ]; then
    echo -e "\n[3] Nginx 업스트림 에러 패턴 분석 (${NGINX_ERR_LOG}):"
    RESET_CNT=$(grep -c "Connection reset by peer" "$NGINX_ERR_LOG" 2>/dev/null)
    REFUSED_CNT=$(grep -c "Connection refused" "$NGINX_ERR_LOG" 2>/dev/null)
    TIMEOUT_CNT=$(grep -c "upstream timed out" "$NGINX_ERR_LOG" 2>/dev/null)
    
    echo "  - Connection refused (백엔드 프로세스 다운/포트 닫힘 -> 502) : ${REFUSED_CNT} 건"
    echo "  - Connection reset by peer (Keepalive 경합/큐 초과 -> 502) : ${RESET_CNT} 건"
    echo "  - upstream timed out (백엔드 응답 시간 초과 -> 504)       : ${TIMEOUT_CNT} 건"
    
    if [ "$RESET_CNT" -gt 10 ]; then
        echo "  [해설] 'Connection reset by peer'가 다수 발생 중입니다."
        echo "  -> 백엔드 WAS의 Keepalive Timeout이 로드밸런서보다 짧게 설정되어 소켓을 먼저 끊어버리는 경합(Race Condition)을 점검하십시오."
    fi
fi

# 4. TIME_WAIT 소켓 누적 확인
TW_CNT=$(ss -tan state time-wait | wc -l)
echo -e "\n[4] 현재 TIME_WAIT 소켓 수: ${TW_CNT} 개"

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

L4/L7 로드밸런서 환경에서 `502 Bad Gateway`와 `504 Gateway Timeout`은 코드 숫자는 비슷하지만 **장애의 발생 원인과 해결 위치가 완전히 다릅니다.**

### 1. `502 Bad Gateway` vs `504 Gateway Timeout` 완벽 비교

| 구분 | `502 Bad Gateway` | `504 Gateway Timeout` |
| :--- | :--- | :--- |
| **핵심 의미** | 로드밸런서가 백엔드 서버와 **정상적인 TCP 연결/응답 수령 자체에 실패** (잘못된 응답 또는 연결 강제 종료) | TCP 연결은 성공하고 요청도 보냈으나, 백엔드가 **제한 시간 내에 응답 데이터를 주지 않음** |
| **주요 로그** | `Connection refused`<br>`Connection reset by peer`<br>`upstream prematurely closed connection` | `upstream timed out (110: Connection timed out)` |
| **핵심 원인** | 1. 백엔드 WAS 프로세스 크래시/OOM<br>2. 커널 `somaxconn` 소켓 큐 오버플로우<br>3. **Keepalive 타임아웃 경합(Race Condition)** | 1. 백엔드 DB 슬로우 쿼리 및 락 경합<br>2. 대용량 엑셀 다운로드/배치 API 처리 지연<br>3. 로드밸런서 `proxy_read_timeout`이 WAS 처리 시간보다 짧음 |

### 2. 실무 최다 빈발 장애: Keepalive Timeout 경합(Race Condition) 해결

평소에는 멀쩡하다가 트래픽이 몰릴 때 간헐적으로 1~2%씩 `502 Bad Gateway (Connection reset by peer)`가 튀는 현상의 주범은 **로드밸런서와 백엔드 서버 간의 Keepalive Timeout 비대칭**입니다.

* **장애 메커니즘**:
  * 백엔드 WAS(Tomcat/Spring Boot, 기본 `keepAliveTimeout` 20초 또는 60초)가 유휴 연결을 먼저 끊기 위해 `FIN` 패킷을 보내는 바로 그 찰나(0.001초 차이)에, 로드밸런서(Nginx/HAProxy)가 그 커넥션이 아직 살아있는 줄 알고 신규 HTTP 요청 패킷을 쏘아 버립니다.
  * 이미 소켓을 닫은 백엔드 서버는 해당 패킷을 받고 즉각 **`TCP RST(Reset)`**를 날리며, 로드밸런서는 사용자에게 `502 Bad Gateway`를 반환합니다.
* **해결 원칙 (로드밸런서 < 백엔드 서버)**:
  * **항상 로드밸런서의 업스트림 Keepalive 타임아웃을 백엔드 WAS보다 짧게(예: 5~10초 이상 여유를 두고) 설정**하여, 로드밸런서가 먼저 안전하게 연결을 정리하도록 만들어야 합니다.

#### Nginx + Spring Boot/Tomcat 표준 Keepalive 정합성 설정 예시

```nginx
# Nginx Upstream 설정
upstream backend_was {
    server 10.10.20.11:8080 max_fails=3 fail_timeout=10s;
    server 10.10.20.12:8080 max_fails=3 fail_timeout=10s;
    
    # 백엔드와 유지할 유휴 커넥션 풀 수
    keepalive 64;
    # 백엔드 WAS의 keepAliveTimeout(예: 60초)보다 반드시 짧게 설정 (50초)
    keepalive_timeout 50s;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend_was;
        # HTTP 1.1 및 Connection 헤더 초기화 필수 (미설정 시 Keepalive 미작동)
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        
        # 504 방지를 위한 적절한 읽기 타임아웃 설정
        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

### 3. 커널 백로그 큐 확장 (`/etc/sysctl.conf`)
```ini
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 4096
```
* **주의**: 리눅스 커널의 `somaxconn`만 늘리고 애플리케이션(Nginx `listen 80 backlog=4096;`, Tomcat `acceptCount="4096"`) 설정을 안 늘리면 작은 쪽 값을 따르므로 양쪽 모두 상향해야 합니다.

&nbsp;
&nbsp;

## 주의사항

1. **502 에러 발생 시 `proxy_next_upstream` 재시도 설정의 양면성**:
   * Nginx의 `proxy_next_upstream error timeout http_502;`를 켜두면 1번 WAS에서 502가 났을 때 자동으로 2번 WAS로 재전송하여 사용자 에러를 가려줍니다. 그러나 결제 승인이나 포인트 차감 같은 **비멱등(Non-idempotent) POST 요청까지 자동 재시도하면 중복 결제 장애**가 터지므로 `proxy_next_upstream_tries`와 HTTP 메서드 제한(`non_idempotent` 제외)을 철저히 통제해야 합니다.

2. **504 Timeout 값을 무작정 수 분(300초 이상)으로 늘리지 말 것**:
   * 느린 API 때문에 `proxy_read_timeout`을 300초로 늘리면, 백엔드 DB가 행(Hang)에 걸렸을 때 로드밸런서의 워커 커넥션과 파일 디스크립터가 모두 5분간 묶여 정상적인 다른 빠른 API 페이지까지 함께 마비되는 **연쇄 고갈(Cascading Failure)**이 발생합니다.

3. **헬스체크(Health Check) 엔드포인트 경량화**:
   * 로드밸런서가 2초마다 호출하는 헬스체크 URL(`/health`) 내부에 무거운 DB 쿼리나 외부 API 호출을 넣어두면, DB 부하 시 헬스체크마저 타임아웃되어 모든 백엔드 서버가 일제히 `DOWN` 처리되는 플랩 장애가 발생합니다. 헬스체크는 가벼운 애플리케이션 메모리 상태만 반환하도록 분리해야 합니다.