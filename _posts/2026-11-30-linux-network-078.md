---
layout: article
title: 시스템 관리_78 Linux 권한 DNS BIND9 응답 지연 및 DNSSEC SERVFAIL 장애 해결 가이드
tags: [Linux, Network, DNS, BIND9, named, SERVFAIL, DNSSEC, Recursive-Query, dig, rndc, Troubleshooting]
keys: 261130-linux-network-078
---

- 출처 / 참고: ISC BIND 9 Administrator Reference Manual (Troubleshooting DNSSEC & Recursive Client Limits), IETF RFC 4035 (Protocol Modifications for the DNS Security Extensions)

> 명령어: `dig`, `rndc`, `named-checkconf`, `named-checkzone`, `ss`, `tcpdump`  
> 키워드: BIND9, named, SERVFAIL, NXDOMAIN, DNSSEC, recursive-clients, EDNS0, UDP 53, TCP 53 Fallback, Forwarders  
> 사용처: 사내 권한/캐싱 DNS(BIND9) 서버에서 도메인 질의 시 SERVFAIL 반환, 응답 지연(Timeout), 혹은 DNSSEC 서명 검증 실패로 외부/내부 도메인 접속이 마비되는 장애 해결

---

> 실행예제

사내망 서버나 PC에서 특정 도메인 질의 시 `SERVFAIL` 에러가 떨어지거나 DNS 응답이 2~5초씩 지연될 때, `dig`의 `+trace` 및 `+cd`(Checking Disabled) 옵션과 `rndc status`로 원인을 정확히 분리 진단합니다.

```bash
# 1. dig로 문제 도메인 질의 및 응답 상태 코드(RCODE: SERVFAIL / REFUSED / NXDOMAIN) 확인
$ dig @127.0.0.1 api.partner.co.kr
# ;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 41205
# ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
# -> 권한 없음(NXDOMAIN)이 아니라 서버 내부 처리 실패인 'SERVFAIL'이 반환됨

# 2. DNSSEC 검증 실패 여부 판별 (+cd: Checking Disabled 옵션으로 재질의)
$ dig @127.0.0.1 api.partner.co.kr +cd +short
# 203.0.113.77
# -> +cd 옵션을 붙이자마자 정상 IP(203.0.113.77)가 응답됨!
# -> 즉, 상대방 도메인의 DNSSEC 서명(RRSIG)이 만료되었거나 DS 레코드가 깨져 우리 DNS가 검증 실패로 차단했음을 의미

# 3. BIND9(named) 데몬 실시간 상태 및 재귀 클라이언트(Recursive Clients) 포화 여부 확인
$ sudo rndc status
# version: BIND 9.16.23-RH
# recursive clients: 998/1000/1000 (1000 soft limit, 1000 hard limit)
# tcp clients: 45/150
# server is up and running
# -> recursive clients가 한계치(1000/1000)에 100% 도달하여 신규 외부 도메인 질의를 모두 드롭 중!

# 4. EDNS0 대용량 UDP 패킷(512바이트 초과) 방화벽 드롭 테스트
$ dig @8.8.8.8 cloudflare.com +dnssec +bufsize=4096
# -> 타임아웃 발생 후 TCP 53번으로 폴백(Fallback)된다면 중간 방화벽이 단편화된 UDP 53 패킷이나 TCP 53 포트를 차단 중임
```

&nbsp;
&nbsp;

## 스크립트

리눅스 BIND9(`named`) DNS 서버에서 **1) 설정 파일 및 존(Zone) 파일 문법 무결성 검증, 2) `rndc status`를 통한 재귀 클라이언트(Recursive Clients) 및 TCP 소켓 포화율 진단, 3) DNSSEC 검증 실패(`SERVFAIL`) 및 EDNS0 UDP/TCP 53번 포트 통신 상태**를 종합 진단하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# diagnose_bind9_dns.sh - Diagnose BIND9 SERVFAIL, recursive client exhaustion, and DNSSEC/EDNS issues

TEST_DOMAIN=${1:-"google.com"}

echo "=========================================="
echo " [BIND9 DNS 서버 응답 지연 및 SERVFAIL 진단기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] rndc 및 설정 파일 검사를 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

# 1. named 서비스 구동 상태 확인
echo -e "\n[1] BIND9(named) 서비스 및 포트 상태 점검:"
if systemctl is-active --quiet named || systemctl is-active --quiet bind9; then
    echo "  [정상] DNS 서비스 데몬 구동 중"
else
    echo "  [치명적] named/bind9 서비스가 중지되어 있습니다!"
    exit 1
fi

# 2. named.conf 문법 무결성 검사
NAMED_CONF="/etc/named.conf"
[ ! -f "$NAMED_CONF" ] && NAMED_CONF="/etc/bind/named.conf"

if [ -f "$NAMED_CONF" ] && command -v named-checkconf &>/dev/null; then
    echo -e "\n[2] 설정 파일(${NAMED_CONF}) 문법 검증:"
    if named-checkconf "$NAMED_CONF"; then
        echo "  [정상] 설정 파일 문법 오류 없음"
    else
        echo "  [오류] 설정 파일 문법 에러가 발견되었습니다!"
    fi
fi

# 3. rndc status를 통한 재귀 클라이언트 큐 포화율 분석
echo -e "\n[3] 재귀 질의(Recursive Clients) 및 TCP 연결 점유율:"
if command -v rndc &>/dev/null; then
    RNDC_OUT=$(rndc status 2>/dev/null)
    REC_LINE=$(echo "$RNDC_OUT" | grep "recursive clients:")
    TCP_LINE=$(echo "$RNDC_OUT" | grep "tcp clients:")
    
    echo "  - ${REC_LINE}"
    echo "  - ${TCP_LINE}"
    
    CURR_REC=$(echo "$REC_LINE" | awk '{print $3}' | cut -d'/' -f1)
    MAX_REC=$(echo "$REC_LINE" | awk '{print $3}' | cut -d'/' -f3)
    
    if [ -n "$CURR_REC" ] && [ -n "$MAX_REC" ] && [ "$MAX_REC" -gt 0 ]; then
        REC_PCT=$(awk "BEGIN {printf \"%.1f\", ($CURR_REC / $MAX_REC) * 100}")
        if [ $(awk "BEGIN {print ($REC_PCT > 80.0)}") -eq 1 ]; then
            echo "  [치명적 경고] 재귀 클라이언트 큐가 ${REC_PCT}% 포화되었습니다!"
            echo "  -> 원인: 상위 포워더 응답 지연으로 인한 대기열 적체 또는 외부 DNS 증폭 공격 유입."
            echo "  -> 조치: named.conf options 블록에 'recursive-clients 10000;' 상향 및 외부 재귀 질의 차단(allow-recursion) 적용."
        fi
    fi
fi

# 4. 로컬 DNS 질의 및 DNSSEC 검증 실패 테스트
echo -e "\n[4] 로컬 DNS(${TEST_DOMAIN}) 질의 및 DNSSEC/포트 테스트:"
DIG_NORMAL=$(dig @127.0.0.1 "$TEST_DOMAIN" +time=2 +tries=1 2>&1)
STATUS_CODE=$(echo "$DIG_NORMAL" | grep -oE "status: [A-Z]+" | awk '{print $2}')

echo "  - 일반 질의 응답 코드 : ${STATUS_CODE:-"TIMEOUT"}"

if [ "$STATUS_CODE" = "SERVFAIL" ]; then
    DIG_CD=$(dig @127.0.0.1 "$TEST_DOMAIN" +cd +short +time=2 2>/dev/null)
    if [ -n "$DIG_CD" ]; then
        echo "  [원인 특정] +cd(DNSSEC 검증 비활성화) 시 정상 응답됨 (${DIG_CD})!"
        echo "  -> 대상 도메인의 DNSSEC 서명 만료 또는 상위 방화벽의 EDNS0 대용량 UDP 패킷 차단이 원인입니다."
    else
        echo "  [원인 특정] 상위 루트/포워더 DNS 서버와의 통신 단절 또는 방화벽 차단으로 인한 SERVFAIL입니다."
    fi
fi

# 5. TCP 53번 폴백(Fallback) 포트 개방 확인
if ss -tln | grep -q ":53 "; then
    echo "  - 로컬 TCP 53번 리스닝 : [정상]"
else
    echo "  - 로컬 TCP 53번 리스닝 : [경고] TCP 53 포트가 열려있지 않습니다."
fi

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

DNS는 모든 네트워크 통신의 출발점입니다. DNS 서버가 멈추거나 2~3초씩 지연되면 웹 서버, DB 커넥션 풀, 마이크로서비스 API 호출이 연쇄적으로 타임아웃을 일으키며 인프라 전체가 마비된 것처럼 보입니다.

### 1. `SERVFAIL` 오류와 응답 지연의 4대 핵심 원인

1. **기본 `recursive-clients` 한도(1,000개) 초과**:
   * BIND9의 기본 동시 재귀 질의 처리 한도는 `1000`입니다. 외부 인터넷 회선이 일시적으로 느려지거나 특정 도메인 네임서버가 응답하지 않으면, 응답을 기다리는 대기열이 1,000개를 순식간에 채우면서 이후 들어오는 모든 사내 DNS 요청을 `SERVFAIL`로 버립니다.
2. **DNSSEC 서명 만료 및 중간 방화벽의 EDNS0 / TCP 53 차단**:
   * 최신 BIND9은 기본적으로 `dnssec-validation auto;`가 켜져 있습니다.
   * DNSSEC 서명이 포함된 응답은 전통적인 DNS 패킷 크기(512바이트)를 넘어 **1,200 ~ 4,096바이트(EDNS0)**에 달합니다. 구형 방화벽이나 IPS 장비가 512바이트를 초과하는 UDP 53 패킷을 비정상 패킷으로 간주해 드롭시키면, DNS 서버는 TCP 53번 포트로 재시도(Fallback)합니다. 이때 방화벽에 UDP 53만 열어두고 **TCP 53을 막아두었다면** DNSSEC이 적용된 모든 도메인 접속이 `SERVFAIL`로 실패합니다.
3. **로컬 시스템 시간(NTP) 오차로 인한 DNSSEC 검증 실패**:
   * DNSSEC 서명(`RRSIG`)에는 유효 시작 시각과 만료 시각이 들어있습니다. DNS 서버 자체의 시스템 시계가 틀어져 있으면 정상적인 외부 도메인 서명도 "만료됨"으로 오판하여 `SERVFAIL`을 뿜어냅니다.
4. **외부 오픈 리졸버(Open Resolver) 노출에 따른 DNS 증폭 공격(DDoS) 악용**:
   * `allow-recursion` 제한 없이 공인 IP로 53번 포트를 열어두면 외부 공격자들이 DNS 증폭 공격의 반사체로 악용하여 수만 건의 질의를 쏟아부어 서버가 마비됩니다.

### 2. 엔터프라이즈 BIND9 최적화 표준 설정 (`/etc/named.conf`)

```text
options {
    listen-on port 53 { any; };
    directory "/var/named";

    // 1. 사내망 및 신뢰된 IP 대역에만 재귀 질의(Recursion) 허용 (오픈 리졸버 차단)
    allow-query     { localhost; 10.0.0.0/8; 192.168.0.0/16; };
    allow-recursion { localhost; 10.0.0.0/8; 192.168.0.0/16; };

    // 2. 대규모 트래픽 수용을 위한 재귀 클라이언트 및 캐시 상향
    recursive-clients 10000;
    tcp-clients 1000;
    max-cache-size 2G;

    // 3. EDNS0 UDP 패킷 단편화 방지를 위해 페이로드 크기를 1232 바이트로 제한 (DNS Flag Day 2020 표준)
    edns-udp-size 1232;
    max-udp-size 1232;

    // 4. DNSSEC 자동 검증 및 장애 시 만료된 캐시 임시 응답(Serve-Stale) 활성화
    dnssec-validation auto;
    stale-answer-enable yes;
    stale-answer-ttl 30;
    max-stale-ttl 86400;
};
```

* **`edns-udp-size 1232`의 중요성**: IPv6/IPv4 최소 MTU(1280바이트) 내에서 IP 단편화(Fragmentation) 없이 통과할 수 있는 최적 크기인 `1232`로 설정하면 방화벽 패킷 드롭을 완벽히 예방할 수 있습니다.
* **`stale-answer-enable yes`**: 상위 DNS 서버가 다운되더라도 기존에 캐싱되어 있던 레코드를 최대 24시간(`86400초`) 동안 임시로 응답해 주어 서비스 장애를 방어하는 핵심 생존 옵션입니다.

&nbsp;
&nbsp;

## 주의사항

1. **방화벽 ACL에 반드시 UDP 53과 TCP 53을 함께 개방**:
   * DNS는 UDP만 쓴다는 오래된 고정관념 때문에 방화벽 정책에 `UDP 53`만 허용하는 경우가 많습니다. 영역 전송(Zone Transfer)뿐만 아니라 DNSSEC 및 대용량 응답 처리를 위해 **인바운드/아웃바운드 모두 `TCP 53`과 `UDP 53`을 쌍으로 허용**해야 합니다.

2. **권한(Authoritative) DNS와 캐싱(Recursive) DNS 서버의 물리적/논리적 분리**:
   * 외부 인터넷 사용자에게 우리 회사의 도메인(`example.com`) IP를 알려주는 공개 권한 DNS 서버에서는 반드시 `recursion no;`로 설정해야 합니다. 권한 DNS와 내부 직원용 캐싱 DNS를 한 서버에 섞어 쓰면 캐시 포이즈닝 및 DDoS 취약점에 노출됩니다.

3. **Zone 파일 수정 후 시리얼 번호(Serial Number) 증가 필수**:
   * Master DNS의 존 파일을 수정한 뒤 SOA 레코드의 시리얼 번호(예: `2026113001` $\rightarrow$ `2026113002`)를 올리지 않고 `rndc reload`를 실행하면, Slave(Secondary) DNS 서버들이 변경 사항을 전혀 가져가지 않아 Master와 Slave 간 불일치 장애가 발생합니다.