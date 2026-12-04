---
layout: article
title: 시스템 관리_81 Linux SSH 무차별 대입 공격 방어 Fail2ban 오탐 차단 및 관리자 락아웃 해결 가이드
tags: [Linux, Security, SSH, Fail2ban, Brute-Force, iptables, nftables, Whitelist, Lockout, Troubleshooting]
keys: 261203-linux-network-081
---

- 출처 / 참고: Fail2ban Official Documentation (jail.conf(5), fail2ban-client(1)), Red Hat Enterprise Linux Security Hardening Guide (Securing SSH)

> 명령어: `fail2ban-client`, `iptables`, `nft`, `journalctl`, `grep`, `systemctl`  
> 키워드: Fail2ban, SSH Brute-Force, f2b-sshd, ignoreip, bantime, findtime, maxretry, Admin Lockout, unbanip  
> 사용처: 사내 배스천(Bastion) 호스트나 모니터링 서버의 정상적인 SSH 접속/배포 스크립트가 Fail2ban에 의해 오탐 차단(Ban)되어 관리자가 잠기는(Lockout) 장애 복구

---

> 실행예제

외부 공격 방어를 위해 구축한 `Fail2ban`이 사내 사무실 공인 IP(NAT 게이트웨이)나 CI/CD 배포 서버 IP를 공격자로 오인해 차단(`Ban`)함으로써 운영팀 전체가 서버에 접속할 수 없을 때, 차단 목록 조회 및 긴급 해제 절차를 진단합니다.

```bash
# 1. Fail2ban 서비스 상태 및 활성화된 감옥(Jail) 목록 확인
$ sudo fail2ban-client status
# Status
# |- Number of jail:      2
# `- Jail list:   sshd, nginx-http-auth

# 2. sshd 감옥(Jail)에서 현재 차단(Banned)된 IP 리스트 상세 조회
$ sudo fail2ban-client status sshd
# Status for the jail: sshd
# |- Filter
# |  |- Currently failed: 2
# |  |- Total failed:     1482
# |  `- File list:        /var/log/secure
# `- Actions
#    |- Currently banned: 3
#    |- Total banned:     45
#    `- Banned IP list:   203.0.113.10 198.51.100.22 192.0.2.55
# -> 사내 사무실 대표 공인 IP(203.0.113.10)가 Banned IP list에 들어가 있음 확인!

# 3. 커널 방화벽(iptables / nftables)에서 Fail2ban이 주입한 실제 차단 규칙 확인
$ sudo iptables -L f2b-sshd -n -v --line-numbers
# Chain f2b-sshd (1 references)
# num   pkts bytes target     prot opt in     out     source               destination
# 1      412 24720 REJECT     all  --  *      *       203.0.113.10         0.0.0.0/0            reject-with icmp-port-unreachable
# 2     1850  111K RETURN     all  --  *      *       0.0.0.0/0            0.0.0.0/0

# 4. 특정 IP 긴급 차단 해제(Unban) 실행
$ sudo fail2ban-client set sshd unbanip 203.0.113.10
# 1
```

&nbsp;
&nbsp;

## 스크립트

리눅스 서버의 `Fail2ban` 상태를 점검하여 **1) 현재 모든 Jail에 의해 차단된 IP 현황을 일괄 출력하고, 2) `jail.local` 설정에 사내 관리망/루프백/배스천 화이트리스트(`ignoreip`)가 누락되었는지 검증하며, 3) 방화벽 백엔드(`banaction`)와 실제 커널 방화벽(`firewalld`/`nftables`/`iptables`) 간의 불일치로 차단이 안 먹히는 오류를 진단**하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# audit_fail2ban_security.sh - Audit Fail2ban jails, banned IPs, whitelist (ignoreip), and firewall backend sync

JAIL_LOCAL="/etc/fail2ban/jail.local"

echo "=========================================="
echo " [Fail2ban 침입 차단 현황 및 오탐 방지 감사기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] Fail2ban 및 방화벽 제어를 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

if ! command -v fail2ban-client &>/dev/null; then
    echo "  [안내] fail2ban 패키지가 설치되어 있지 않습니다."
    exit 0
fi

# 1. 서비스 구동 상태 확인
if ! systemctl is-active --quiet fail2ban; then
    echo "  [경고] fail2ban 서비스가 중지되어 있습니다!"
    exit 1
fi

# 2. 활성화된 모든 Jail 순회 및 Banned IP 출력
echo -e "\n[1] 활성화된 Fail2ban Jail 및 현재 차단 IP 현황:"
JAILS=$(fail2ban-client status | grep "Jail list:" | sed -e 's/.*Jail list://' -e 's/,/ /g')

for J in $JAILS; do
    J_STATUS=$(fail2ban-client status "$J" 2>/dev/null)
    CURR_BAN=$(echo "$J_STATUS" | grep "Currently banned:" | awk '{print $NF}')
    BAN_LIST=$(echo "$J_STATUS" | grep "Banned IP list:" | cut -d':' -f2- | sed 's/^ //')
    
    printf "  - Jail [%-15s] : 현재 차단 %s개 | 목록: %s\n" "$J" "${CURR_BAN:-0}" "${BAN_LIST:-"없음"}"
done

# 3. 화이트리스트(ignoreip) 설정 검증 (관리자 락아웃 방지 핵심)
echo -e "\n[2] 화이트리스트(ignoreip) 설정 무결성 점검:"
if [ -f "$JAIL_LOCAL" ]; then
    IGNORE_LINE=$(grep -E "^\s*ignoreip\s*=" "$JAIL_LOCAL" | head -n 1)
    if [ -n "$IGNORE_LINE" ]; then
        echo "  - 설정된 화이트리스트: ${IGNORE_LINE}"
        if ! echo "$IGNORE_LINE" | grep -q "127.0.0.1"; then
            echo "  [주의] 루프백(127.0.0.1/8)이 ignoreip에서 빠져 있어 로컬 프로세스가 차단될 위험이 있습니다!"
        fi
    else
        echo "  [치명적 경고] ${JAIL_LOCAL} 파일에 'ignoreip' 화이트리스트가 설정되어 있지 않습니다!"
        echo "  -> 사내 공인 IP(NAT)나 Ansible/CI-CD 배포 서버 IP를 반드시 등록하여 관리자 락아웃을 예방하십시오."
    fi
else
    echo "  [경고] ${JAIL_LOCAL} 사용자 설정 파일이 없습니다. 기본값(jail.conf)만 사용 중입니다."
fi

# 4. 방화벽 백엔드(banaction)와 시스템 방화벽 정합성 확인
echo -e "\n[3] 방화벽 액션 백엔드(banaction) 정합성 점검:"
BAN_ACTION=$(fail2ban-client get sshd banaction 2>/dev/null)
echo "  - sshd Jail 적용 banaction : ${BAN_ACTION:-"확인불가"}"

if systemctl is-active --quiet firewalld && ! echo "$BAN_ACTION" | grep -q "firewallcmd"; then
    echo "  [불일치 경고] 시스템은 firewalld를 사용 중이나 Fail2ban banaction이 firewallcmd가 아닙니다!"
    echo "  -> 차단 로그만 남고 실제 패킷 드롭이 작동하지 않거나 규칙이 충돌할 수 있습니다."
fi

echo -e "\n=========================================="
echo " [감사 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

`Fail2ban`은 `/var/log/secure` 또는 `/var/log/auth.log`를 실시간으로 감시하여 일정 시간(`findtime`) 내에 지정 횟수(`maxretry`) 이상 인증에 실패한 IP를 커널 방화벽에 동적 등록하여 차단(`bantime`)하는 필수 보안 도구입니다.

### 1. 사내 관리망 전체가 잠기는(Lockout) 전형적인 장애 시나리오

1. **사내 NAT 단일 공인 IP 공유 환경**:
   * 사무실 직원 100명이 모두 하나의 공인 IP(`203.0.113.10`)로 NAT되어 외부 IDC 서버에 접속하는 구조에서, 개발자 1명이 잘못된 SSH 키나 만료된 패스워드로 5번 연속 접속을 시도하면 **사무실 전체 IP가 차단되어 나머지 99명의 운영자까지 동시에 접속이 끊깁니다.**
2. **Ansible / Jenkins 배포 스크립트 병렬 접속**:
   * 배포 도구가 수십 대의 서버에 동시 SSH 세션을 열 때 일시적인 키 인증 실패나 타임아웃 재시도가 겹치면 Fail2ban이 배포 서버를 공격자로 오인해 차단합니다.

### 2. 안전한 표준 설정 구성 (`/etc/fail2ban/jail.local`)

기본 설정 파일인 `jail.conf`는 패키지 업데이트 시 덮어씌워지므로 절대로 직접 수정하지 말고, 반드시 **`/etc/fail2ban/jail.local`** 파일을 생성하여 오버라이드해야 합니다.

```ini
# /etc/fail2ban/jail.local
[DEFAULT]
# 1. 절대 차단하지 않을 신뢰 IP 대역 (루프백, 사내 사설망, 사무실 공인 IP, 배스천 IP)
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/8 192.168.0.0/16 203.0.113.10

# 2. 10분(600초) 동안 5회 실패 시 1시간(3600초) 차단
findtime = 600
maxretry = 5
bantime  = 3600

# 3. OS 방화벽에 맞는 액션 지정 (RHEL/Rocky는 firewallcmd-rich-rules 또는 nftables)
banaction = firewallcmd-rich-rules

[sshd]
enabled  = true
port     = ssh
filter   = sshd
logpath  = %(sshd_log)s
backend  = systemd
```

* **점진적 차단(Incremental Ban) 활용**:
  * 상습적인 봇(Bot) 공격자를 영구적으로 격리하려면 `bantime.increment = true` 및 `bantime.factor = 2` 옵션을 켜서 재범 시 1시간 → 2시간 → 4시간 → 최대 1주일로 차단 기간이 기하급수적으로 늘어나게 구성할 수 있습니다.

&nbsp;
&nbsp;

## 주의사항

1. **근본적인 SSH 보안은 Fail2ban 이전에 키 기반 인증과 포트 변경/VPN 격리**:
   * Fail2ban은 로그를 사후 분석해 차단하므로 첫 5번의 공격 패킷은 서버에 도달합니다. 운영 서버는 반드시 `/etc/ssh/sshd_config`에서 `PasswordAuthentication no`로 패스워드 로그인을 원천 차단하고, 배스천(Bastion) 호스트나 VPN을 통해서만 SSH 접근이 가능하도록 네트워크 ACL을 구성해야 합니다.

2. **RHEL 8/9 및 Ubuntu 22.04+ 환경에서 `backend = systemd` 지정 필수**:
   * 최신 리눅스 배포판은 전통적인 텍스트 파일(`/var/log/secure`) 대신 `systemd-journald` 바이너리 로그만 기록하는 경우가 많습니다. `jail.local`에 `backend = systemd`를 명시하지 않으면 Fail2ban이 로그 파일을 찾지 못해 서비스 시작 자체가 실패합니다.

3. **락아웃 발생 시 비상 복구 경로(Out-of-Band Console) 확보**:
   * 만약 `ignoreip` 미설정으로 관리자 본인의 IP가 차단되었다면, 퍼블릭 클라우드 웹 콘솔(Serial Console), VMware vSphere VM 콘솔, 또는 물리 서버의 IPMI/iLO/iDRAC 원격 콘솔로 진입하여 `fail2ban-client set sshd unbanip <내IP>`를 실행해 복구해야 합니다.