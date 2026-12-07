---
layout: article
title: 시스템 관리_84 방화벽 GeoIP 국가별 IP 차단 오류 및 CDN 리버스 프록시 IP 왜곡 해결 가이드
tags: [Linux, Network, Security, Firewall, GeoIP, MaxMind, CDN, Cloudflare, X-Forwarded-For, Troubleshooting]
keys: 261206-linux-network-084
---

- 출처 / 참고: MaxMind GeoIP2 Documentation (GeoLite2 Database Updates), Cloudflare Docs (Restoring original visitor IPs), Fortinet Knowledge Base (Technical Tip: GeoIP database update and troubleshooting)

> 명령어: `geoiplookup`, `mmdblookup`, `curl`, `nginx`, `iptables`, `cron`  
> 키워드: GeoIP, MaxMind, GeoLite2, Country Block, False Block, CDN, Cloudflare, True-Client-IP, CF-Connecting-IP, IP Database Outdated  
> 사용처: 해외 공격 차단을 위해 방화벽/웹서버에 GeoIP 국가 차단을 적용한 후 국내 정상 통신사(KT/SKT/LGU+) 사용자가 해외 IP로 오인되어 차단되거나 CDN(Cloudflare/Akamai) 노드 IP가 차단되어 전체 사이트가 마비되는 장애 해결

---

> 실행예제

해외 공격을 막기 위해 방화벽이나 웹 서버(Nginx)에 **"대한민국(KR) 외 해외 IP 전면 차단"** 정책을 걸었는데, 국내 정상 모바일/인터넷 사용자 일부가 차단되거나 Cloudflare/AWS CloudFront 같은 CDN을 붙인 직후 전 세계 모든 사용자의 접속이 `403 Forbidden`으로 막히는 현상을 진단합니다.

```bash
# 1. 차단된 사용자 IP가 로컬 MaxMind GeoIP 데이터베이스에서 어느 국가로 분류되는지 조회
$ mmdblookup --file /usr/share/GeoIP/GeoLite2-Country.mmdb --ip 211.234.120.50 country iso_code
#   "US" <utf8_string>
# -> 실제로는 국내 클라우드/통신사 대역으로 이관된 IP이나, 구형 GeoIP DB가 갱신되지 않아 여전히 'US(미국)'로 잘못 분류됨!

# 2. GeoIP 데이터베이스 파일의 마지막 수정 일자(노후화 여부) 확인
$ ls -lh /usr/share/GeoIP/GeoLite2-Country.mmdb
# -rw-r--r-- 1 root root 6.1M Jan 12  2024 /usr/share/GeoIP/GeoLite2-Country.mmdb
# -> 2년 이상 업데이트되지 않은 구형 DB를 사용 중이어서 신규 할당된 국내 IP 대역이 모두 해외로 오탐됨

# 3. CDN(Cloudflare 등) 경유 시 웹 서버가 인식하는 출발지 IP 확인
$ tail -n 5 /var/log/nginx/access.log
# 172.70.114.22 - - [06/Dec/2026:10:15:01 +0900] "GET / HTTP/1.1" 403 153 "-" "Mozilla/5.0..."
# -> 접속자 IP가 한국 사용자 IP가 아니라 미국 본사 소속의 Cloudflare 엣지 서버 IP(172.70.114.22, US)로 찍혀 GeoIP 차단에 걸림!

# 4. 방화벽(FortiGate 예시)의 GeoIP 데이터베이스 버전 및 특정 IP 국가 매핑 조회
# diagnose firewall ipgeo ip2country 211.234.120.50
# get system autoupdate versions | grep -A 5 "GeoIP"
```

&nbsp;
&nbsp;

## 스크립트

리눅스 웹/방화벽 게이트웨이 서버에서 **1) 로컬 GeoIP 데이터베이스(`.mmdb`)의 노후화 일수(30일 초과 여부)를 점검하고, 2) 주요 국내 통신사/클라우드 대역 및 CDN 대역의 오탐 차단 여부를 검증하며, 3) Nginx 환경에서 CDN 원본 IP 복원(`real_ip_header`) 및 안전한 GeoIP2 차단 설정**을 감사하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# audit_geoip_blocking.sh - Audit GeoIP database freshness, CDN IP distortion, and false country blocks

MMDB_PATH=${1:-"/usr/share/GeoIP/GeoLite2-Country.mmdb"}
NGINX_CONF_DIR="/etc/nginx"

echo "=========================================="
echo " [GeoIP 국가별 차단 및 CDN IP 왜곡 감사기]"
echo "=========================================="

# 1. MaxMind GeoIP 데이터베이스 파일 존재 및 최신성(30일 이내 갱신) 검사
echo -e "\n[1] 로컬 GeoIP 데이터베이스 신선도 점검:"
if [ -f "$MMDB_PATH" ]; then
    LAST_MOD_EPOCH=$(stat -c %Y "$MMDB_PATH")
    NOW_EPOCH=$(date +%s)
    AGE_DAYS=$(( (NOW_EPOCH - LAST_MOD_EPOCH) / 86400 ))
    LAST_MOD_DATE=$(date -d "@$LAST_MOD_EPOCH" "+%Y-%m-%d %H:%M:%S")
    
    echo "  - DB 파일 경로 : ${MMDB_PATH}"
    echo "  - 마지막 갱신일: ${LAST_MOD_DATE} (${AGE_DAYS}일 경과)"
    
    if [ "$AGE_DAYS" -gt 30 ]; then
        echo "  [치명적 경고] GeoIP DB가 30일 이상 업데이트되지 않았습니다!"
        echo "  -> 글로벌 IP 대역 이관(APNIC/KRNIC <-> ARIN)이 반영되지 않아 국내 정상 IP가 해외로 오인 차단됩니다."
        echo "  -> 조치: MaxMind 'geoipupdate' 데몬 또는 주간 Cron 스케줄러로 자동 갱신을 구성하십시오."
    else
        echo "  [정상] 데이터베이스가 30일 이내 최신 상태로 유지되고 있습니다."
    fi
else
    echo "  [안내] 지정된 경로에 로컬 .mmdb 파일이 없습니다: ${MMDB_PATH}"
fi

# 2. 샘플 IP 국가 분류 테스트 (mmdblookup 설치 시)
if [ -f "$MMDB_PATH" ] && command -v mmdblookup &>/dev/null; then
    echo -e "\n[2] 주요 대역 국가 코드 매핑 샘플 검증:"
    for TEST_IP in "168.126.63.1" "8.8.8.8" "104.16.132.229"; do
        COUNTRY_CODE=$(mmdblookup --file "$MMDB_PATH" --ip "$TEST_IP" country iso_code 2>/dev/null | grep -oE '"[A-Z]{2}"' | tr -d '"')
        printf "  - 테스트 IP: %-16s -> 판별 국가 코드: %s\n" "$TEST_IP" "${COUNTRY_CODE:-"미확인"}"
    done
fi

# 3. Nginx 리버스 프록시/CDN 원본 클라이언트 IP 복원 설정 점검
if [ -d "$NGINX_CONF_DIR" ]; then
    echo -e "\n[3] 웹 서버(Nginx) CDN 원본 IP 복원(ngx_http_realip_module) 설정 점검:"
    if grep -rnq "real_ip_header" "$NGINX_CONF_DIR"; then
        echo "  [정상] real_ip_header 설정이 적용되어 있습니다:"
        grep -rnE "set_real_ip_from|real_ip_header" "$NGINX_CONF_DIR" | head -n 6 | sed 's/^/    /'
    else
        echo "  [주의] real_ip_header 설정이 발견되지 않았습니다!"
        echo "  -> Cloudflare, Akamai, AWS CloudFront 등 CDN을 앞단에 배치한 상태에서 GeoIP 차단을 켜면 CDN 엣지 IP(미국 등)가 차단되어 국내 사용자까지 전부 접속 불능에 빠집니다."
    fi
fi

echo -e "\n=========================================="
echo " [감사 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

해외 봇넷의 무차별 스캐닝이나 디도스(DDoS) 공격을 줄이기 위해 방화벽이나 웹 서버에서 **특정 국가(예: KR) 외 접근 차단(GeoIP Blocking)**을 걸어두는 것은 매우 효과적인 방어 수단입니다. 하지만 운영 중 두 가지 대표적인 함정 때문에 정상 국내 고객의 접속이 막히는 사고가 자주 발생합니다.

### 1. 국내 정상 사용자가 해외 IP로 오인 차단되는 2대 이유

1. **글로벌 IPv4 대역 이관과 GeoIP 데이터베이스 노후화**:
   * IPv4 주소 고갈로 인해 글로벌 기업이나 국내 클라우드/통신사가 미국(ARIN)이나 유럽(RIPE)에서 보유하던 IP 블록을 사들여 한국(KRNIC)으로 이관해 할당하는 사례가 빈번합니다.
   * 방화벽(FortiGate 등)의 자동 업데이트 라이선스가 만료되었거나, 리눅스 서버의 MaxMind GeoLite2 `.mmdb` 파일을 수개월간 갱신하지 않으면 이 신규 IP들을 여전히 미국(US)이나 유럽 IP로 분류하여 차단합니다.
2. **CDN 및 글로벌 클라우드 프록시(Cloudflare / Akamai / CloudFront) IP 왜곡**:
   * 서비스 앞단에 Cloudflare나 AWS CloudFront를 연결하면, 국내 서울 사용자가 접속하더라도 실제 TCP 연결을 맺고 원본(Origin) 서버로 들어오는 출발지 IP는 **CDN 회사의 미국 본사 소유 IP 대역(예: `104.16.x.x`, `172.64.x.x`)**으로 찍힙니다.
   * 이때 원본 방화벽이나 Nginx에서 CDN 엣지 IP를 해외 IP로 보고 차단해 버리면 **전 세계 모든 사용자의 웹 접속이 즉각 403으로 마비**됩니다.

### 2. 올바른 GeoIP + CDN 아키텍처 구성 방법

#### 1) L4 방화벽 레벨이 아닌 CDN / L7 웹 서버 레벨에서 GeoIP 평가
* CDN을 사용하는 구조라면 원본 방화벽은 오직 **CDN 공식 IP 대역만 화이트리스트로 허용**하고, 실제 국가별 차단(Geo-Blocking)은 CDN의 WAF 규칙이나 실제 클라이언트 IP 헤더를 복원한 뒤의 Nginx에서 수행해야 합니다.

#### 2) Nginx에서 CDN 원본 IP 복원 후 GeoIP2 차단 적용 예시

```nginx
# /etc/nginx/nginx.conf (http 블록)
# 1. Cloudflare 공식 IPv4 대역을 신뢰 프록시로 등록 (주기적 갱신 필요)
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 103.21.244.0/22;
set_real_ip_from 104.16.0.0/13;
set_real_ip_from 172.64.0.0/13;

# CDN이 전달한 실제 방문자 IP 헤더 사용
real_ip_header CF-Connecting-IP;

# 2. 복원된 실제 클라이언트 IP($remote_addr)를 기준으로 국가 코드 판별
geoip2 /usr/share/GeoIP/GeoLite2-Country.mmdb {
    auto_reload 60m;
    $geoip2_data_country_code country iso_code;
}

map $geoip2_data_country_code $allowed_country {
    default no;
    KR yes;
}

server {
    listen 443 ssl;
    server_name example.com;

    # 한국(KR) 외 국가 차단
    if ($allowed_country = no) {
        return 403;
    }
}
```

&nbsp;
&nbsp;

## 주의사항

1. **구형 레거시 `GeoIP.dat` (GeoIP1) 포맷 사용 중단**:
   * MaxMind는 구형 바이너리 포맷인 `GeoIP.dat` 지원을 이미 완전히 종료했습니다. 반드시 최신 **`GeoLite2-Country.mmdb` (GeoIP2)** 포맷과 `libmaxminddb` 모듈을 사용해야 정확한 국가 매핑이 유지됩니다.

2. **해외 API 웹훅(Webhook) 및 결제/인증 서버 예외 처리 필수**:
   * 국내 서비스라도 GitHub Webhook, Apple/Google 푸시 알림(APNs/FCM), Slack 알림, 해외 카드 결제 PG 연동 서버는 대부분 미국(US)이나 일본(JP) 클라우드 IP에서 인바운드로 콜백을 보냅니다. 국가 차단을 걸기 전에 반드시 이들 외부 연동 파트너사의 IP 대역이나 특정 콜백 URI(`/api/webhook/*`)는 예외 허용(Whitelist) 처리해야 합니다.

3. **검색 엔진 크롤러(Googlebot / Bingbot) 차단 시 SEO 급락 주의**:
   * Googlebot의 크롤링 서버는 대부분 미국(US) IP를 사용합니다. 웹사이트 전체에 무조건 `KR` 외 차단을 걸면 구글 검색 색인에서 사이트가 모두 삭제되는 SEO 타격을 입으므로, 공개 웹 페이지는 User-Agent 및 역방향 DNS 검증을 거친 공식 검색 봇을 허용하거나 관리자 페이지(`/admin`) 및 로그인 API에만 국가 차단을 거는 것이 권장됩니다.