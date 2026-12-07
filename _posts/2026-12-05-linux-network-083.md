---
layout: article
title: 시스템 관리_83 Linux Squid 아웃바운드 프록시 인증 실패와 SSL Bump HTTPS 차단 해결 가이드
tags: [Linux, Network, Security, Proxy, Squid, HTTP-CONNECT, SSL-Bump, TLS-Inspection, Outbound-Proxy, Troubleshooting]
keys: 261205-linux-network-083
---

- 출처 / 참고: Squid Cache Official Documentation (Squid SSL-Bump / SslPeekAndSplice, ACL & Authentication Troubleshooting), IETF RFC 7231 (HTTP/1.1 Semantics and Content - CONNECT Method)

> 명령어: `curl`, `squid`, `tail`, `grep`, `openssl`, `ss`  
> 키워드: Outbound Proxy, Squid, HTTP CONNECT, 407 Proxy Authentication Required, 403 Forbidden, SSL Bump, SslPeekAndSplice, http_proxy, https_proxy  
> 사용처: 폐쇄망/사설망 서버가 보안 정책상 아웃바운드 프록시(Squid 등)를 경유해 외부 API나 패키지 저장소(yum/apt)에 접근할 때 발생하는 인증 거부 및 TLS 핸드셰이크 실패 해결

---

> 실행예제

외부 인터넷 직접 통신이 차단된 사설망 서버에서 아웃바운드 프록시(`http://10.10.50.10:3128`)를 통해 외부 HTTPS API나 리눅스 패키지 저장소에 접속할 때 `407 Proxy Authentication Required`, `403 Forbidden`, 또는 `SSL peer certificate or SSH remote key was not OK` 오류가 발생하는 원인을 진단합니다.

```bash
# 1. 프록시 환경 변수(대소문자 포함) 적용 상태 및 curl 상세 핸드셰이크(-v) 점검
$ env | grep -i proxy
# http_proxy=http://10.10.50.10:3128
# HTTPS_PROXY=http://10.10.50.10:3128
# no_proxy=localhost,127.0.0.1,10.0.0.0/8

$ curl -v -I https://registry-1.docker.io/v2/
# * Uses proxy env variable HTTPS_PROXY == 'http://10.10.50.10:3128'
# *   Trying 10.10.50.10:3128...
# * Connected to 10.10.50.10 (10.10.50.10) port 3128 (#0)
# * allocate connect buffer!
# * Establish HTTP proxy tunnel to registry-1.docker.io:443
# > CONNECT registry-1.docker.io:443 HTTP/1.1
# < HTTP/1.1 403 Forbidden
# < X-Squid-Error: ERR_ACCESS_DENIED 0
# -> 프록시 서버의 ACL(도메인 화이트리스트 또는 허용 포트 목록)에서 CONNECT 요청을 거부함 확인

# 2. Squid 프록시 서버 관점: access.log에서 차단 사유 코드(TCP_DENIED / NONE_NONE) 확인
$ sudo tail -n 20 /var/log/squid/access.log | grep -E "DENIED|403|407|503"
# 1764901210.412 1 10.10.10.25 TCP_DENIED/403 3892 CONNECT registry-1.docker.io:443 - HIER_NONE/- text/html
# 1764901245.102 0 10.10.10.30 TCP_DENIED/407 4120 GET http://mirror.centos.org/ HIER_NONE/- text/html
# -> 403은 ACL 정책 차단, 407은 프록시 사용자 계정/패스워드 누락 또는 인증 스킴 불일치

# 3. SSL Bump(HTTPS 복호화 감청) 환경에서 사설 프록시 CA 인증서 미등록 오류 확인
$ curl -v https://api.github.com 2>&1 | grep -iE "SSL certificate|issuer|subject"
# * SSL certificate problem: self-signed certificate in certificate chain
# -> 보안 프록시가 HTTPS 트래픽을 중간 복호화(SSL Inspection)하면서 자체 사설 CA로 재서명한 인증서를 내려주었으나, 클라이언트 OS에 해당 루트 CA가 등록되지 않음
```

&nbsp;
&nbsp;

## 스크립트

리눅스 클라이언트 서버에서 아웃바운드 프록시 설정의 일관성(`http_proxy` 대소문자 통일, `no_proxy` 사설 대역 누락 점검), 프록시 서버 3128 포트 연결성, HTTP `CONNECT` 터널링 통과 여부, 그리고 SSL Inspection 사설 CA 신뢰 여부를 일괄 진단하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# diagnose_outbound_proxy.sh - Diagnose Linux outbound proxy connectivity, ACL blocks, and SSL-Bump certificate issues

TEST_TARGET_URL=${1:-"https://www.google.com"}

echo "=========================================="
echo " [아웃바운드 프록시 및 SSL Inspection 진단기]"
echo " 테스트 대상 URL: ${TEST_TARGET_URL}"
echo "=========================================="

# 1. 프록시 환경 변수 대소문자 불일치 및 설정 점검
echo -e "\n[1] 시스템 프록시 환경 변수 점검:"
HTTP_P_LOW=${http_proxy:-""}
HTTP_P_UP=${HTTP_PROXY:-""}
HTTPS_P_LOW=${https_proxy:-""}
HTTPS_P_UP=${HTTPS_PROXY:-""}
NO_P=${no_proxy:-${NO_PROXY:-""}}

echo "  - http_proxy / HTTP_PROXY   : ${HTTP_P_LOW:-"미설정"} / ${HTTP_P_UP:-"미설정"}"
echo "  - https_proxy / HTTPS_PROXY : ${HTTPS_P_LOW:-"미설정"} / ${HTTPS_P_UP:-"미설정"}"
echo "  - no_proxy                  : ${NO_P:-"미설정"}"

if [ -n "$HTTP_P_LOW" ] && [ -z "$HTTP_P_UP" ]; then
    echo "  [주의] 소문자(http_proxy)만 설정되어 있습니다. 일부 Java/Go/Python 애플리케이션은 대문자(HTTP_PROXY)만 인식하므로 양쪽 모두 등록해야 합니다."
fi

if [ -n "$HTTP_P_LOW" ] && ! echo "$NO_P" | grep -q "169.254.169.254"; then
    echo "  [경고] no_proxy에 클라우드 메타데이터 IP(169.254.169.254) 및 사설망 대역이 빠져 있습니다!"
    echo "  -> 내부 API 및 메타데이터 호출이 외부 프록시로 빠져나가 타임아웃이 발생할 수 있습니다."
fi

# 2. 프록시 서버 호스트/포트 파싱 및 TCP 연결 테스트
ACTIVE_PROXY=${HTTPS_P_LOW:-${HTTPS_P_UP:-${HTTP_P_LOW:-$HTTP_P_UP}}}

if [ -z "$ACTIVE_PROXY" ]; then
    echo -e "\n[안내] 현재 셸에 설정된 프록시 환경 변수가 없습니다. 직접 통신 모드로 점검합니다."
else
    PROXY_HOST_PORT=$(echo "$ACTIVE_PROXY" | sed -E 's|^https?://([^@]+@)?||' | cut -d'/' -f1)
    PROXY_IP=$(echo "$PROXY_HOST_PORT" | cut -d':' -f1)
    PROXY_PORT=$(echo "$PROXY_HOST_PORT" | cut -d':' -f2)
    [ "$PROXY_IP" = "$PROXY_PORT" ] && PROXY_PORT=3128

    echo -e "\n[2] 프록시 게이트웨이(${PROXY_IP}:${PROXY_PORT}) TCP 연결성 테스트:"
    if timeout 3 bash -c "</dev/tcp/${PROXY_IP}/${PROXY_PORT}" 2>/dev/null; then
        echo "  [정상] 프록시 서버 포트 연결 성공"
    else
        echo "  [치명적 오류] 프록시 서버(${PROXY_IP}:${PROXY_PORT})에 연결할 수 없습니다! 내부 방화벽 ACL을 확인하십시오."
        exit 1
    fi
fi

# 3. 실제 HTTPS 대상 호출 및 응답 코드 / SSL 검증 테스트
echo -e "\n[3] 외부 HTTPS 대상(${TEST_TARGET_URL}) 프록시 경유 통신 테스트:"
CURL_OUT=$(curl -s -o /dev/null -w "HTTP_CODE:%{http_code}|SSL_VERIFY:%{ssl_verify_result}" --connect-timeout 5 "$TEST_TARGET_URL" 2>&1)
CURL_RET=$?

HTTP_CODE=$(echo "$CURL_OUT" | grep -oE "HTTP_CODE:[0-9]+" | cut -d':' -f2)
SSL_VER=$(echo "$CURL_OUT" | grep -oE "SSL_VERIFY:[0-9]+" | cut -d':' -f2)

echo "  - 응답 HTTP 상태 코드 : ${HTTP_CODE:-"연결실패"} (curl 종료코드: ${CURL_RET})"
echo "  - SSL 인증서 검증 코드: ${SSL_VER:-"N/A"} (0 이면 정상)"

if [ "$HTTP_CODE" = "407" ]; then
    echo "  [원인 특정] 407 Proxy Authentication Required -> 프록시 인증 ID/PW가 누락되었거나 특수문자 URL 인코딩이 필요합니다."
elif [ "$HTTP_CODE" = "403" ]; then
    echo "  [원인 특정] 403 Forbidden -> 프록시 서버(Squid)의 허용 도메인 화이트리스트(dstdomain)에 해당 사이트가 차단되어 있습니다."
elif [ "$CURL_RET" -eq 60 ] || [ "${SSL_VER:-0}" -ne 0 ]; then
    echo "  [원인 특정] SSL 인증서 검증 실패(Exit 60) -> 프록시 장비가 SSL Bump(HTTPS 복호화)를 수행 중입니다."
    echo "  -> 조치: 프록시 장비의 루트 CA 인증서(.crt)를 추출하여 /etc/pki/ca-trust/source/anchors/ 등록 후 'update-ca-trust'를 실행하십시오."
elif [ "$HTTP_CODE" = "200" ] || [ "$HTTP_CODE" = "301" ] || [ "$HTTP_CODE" = "302" ]; then
    echo "  [정상] 아웃바운드 프록시를 통한 외부 HTTPS 통신이 완벽히 동작합니다."
fi

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

보안이 엄격한 엔터프라이즈 IDC나 금융권 폐쇄망에서는 내부 서버가 외부 인터넷으로 직접 나가는 아웃바운드(Outbound) 패킷을 방화벽에서 원천 차단하고, 모든 외부 통신이 **중앙 아웃바운드 프록시(Squid, BlueCoat, Zscaler 등)**를 거치도록 통제합니다.

### 1. 아웃바운드 프록시 환경에서 가장 빈번한 3대 장애 원인

1. **HTTP `CONNECT` 터널링 및 허용 포트(Safe_ports) 차단 (`403 Forbidden`)**:
   * 클라이언트가 프록시를 통해 HTTPS 사이트(`https://...`)에 접속할 때는 일반 `GET`이 아니라 **`CONNECT target.com:443 HTTP/1.1`** 메서드로 암호화 터널 개설을 요청합니다.
   * Squid 기본 설정은 `SSL_ports`에 `443`만 허용하므로, 외부 API가 `8443`이나 `9443` 같은 비표준 HTTPS 포트를 사용하면 프록시가 즉시 `TCP_DENIED/403`으로 차단합니다.
2. **SSL Bump (HTTPS 복호화 감청)에 따른 사설 루트 CA 신뢰 실패**:
   * 악성코드 유입이나 데이터 유출(DLP)을 감시하기 위해 보안 프록시가 HTTPS 암호화 세션을 중간에서 복호화(SSL Inspection / SSL Bump)하는 환경에서는, 프록시 장비가 내부 서버에게 **자체 사설 CA로 즉석 발급한 가짜 서버 인증서**를 건네줍니다.
   * 이때 리눅스 서버의 OS 신뢰 저장소와 Java `cacerts`에 프록시의 루트 CA 인증서를 미리 심어두지 않으면 모든 API 호출이 `PKIX path building failed` 또는 `curl: (60) SSL certificate problem`으로 실패합니다.
3. **`no_proxy` 미설정 및 CIDR 표기법 미지원 버그**:
   * 프록시 환경 변수를 전역으로 설정할 때 `no_proxy`에 내부 사설 IP 대역을 빼먹으면 내부 DB나 마이크로서비스 호출마저 외부 프록시로 날아가 장애가 발생합니다.
   * 특히 구형 `curl`, Python `urllib`, Java 애플리케이션은 `no_proxy=10.0.0.0/8` 같은 **CIDR 비트마스크 표기법을 해석하지 못하고 무시**하므로, 반드시 도메인 접미사(`.internal.local`)나 개별 IP 형태로 지정해야 안전합니다.

### 2. Squid 프록시 서버 표준 ACL 및 포트 허용 설정 (`/etc/squid/squid.conf`)

```text
# 1. 허용할 내부 서버 출발지 대역 정의
acl internal_servers src 10.10.0.0/16 192.168.10.0/24

# 2. 허용할 외부 목적지 도메인 화이트리스트
acl allowed_domains dstdomain .redhat.com .ubuntu.com .docker.io .github.com .amazonaws.com

# 3. HTTPS 터널링 허용 포트 확장 (443 외 8443 추가)
acl SSL_ports port 443 8443
acl Safe_ports port 80 443 8443
acl CONNECT method CONNECT

# 4. 비허용 포트 및 CONNECT 차단 후 화이트리스트 허용
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access allow internal_servers allowed_domains
http_access deny all
```

&nbsp;
&nbsp;

## 주의사항

1. **프록시 URL 패스워드에 특수문자(`@`, `:`, `/`, `#`) 포함 시 URL 인코딩 필수**:
   * `export http_proxy="http://user:p@ssword@10.10.50.10:3128"`처럼 패스워드에 `@`나 `:`가 그대로 들어가면 파서가 호스트 주소를 잘못 잘라내어 접속 실패 및 `407` 오류가 발생합니다. 반드시 `@`는 `%40`, `:`는 `%3A`로 퍼센트 인코딩(URL Encoding)하여 입력해야 합니다.

2. **`yum` / `dnf` 및 `apt` 패키지 관리자는 셸 환경 변수와 별도로 자체 프록시 설정 필요**:
   * `sudo dnf update` 실행 시 `sudo`는 보안상 일반 사용자의 `http_proxy` 환경 변수를 초기화해 버립니다. OS 패키지 업데이트가 프록시를 타게 하려면 `/etc/dnf/dnf.conf`에 `proxy=http://10.10.50.10:3128`을 직접 명시하거나 `/etc/apt/apt.conf.d/95proxies` 파일에 별도 등록해야 합니다.

3. **Java JVM 애플리케이션은 OS `http_proxy` 환경 변수를 읽지 않음**:
   * Java 프로세스는 리눅스 셸의 `http_proxy` 변수를 완전히 무시합니다. Spring Boot나 Tomcat 애플리케이션이 아웃바운드 프록시를 경유하려면 반드시 JVM 기동 옵션에 `-Dhttp.proxyHost=10.10.50.10 -Dhttp.proxyPort=3128 -Dhttps.proxyHost=10.10.50.10 -Dhttps.proxyPort=3128 -Dhttp.nonProxyHosts="localhost|127.0.0.1|10.*"`를 명시해야 합니다.