---
layout: article
title: 시스템 관리_80 Keepalived VRRP 이중화 스플릿 브레인 Split-Brain 원인 분석 및 VIP 충돌 해결 가이드
tags: [Linux, Network, High-Availability, Keepalived, VRRP, Split-Brain, VIP, Multicast, Unicast, Troubleshooting]
keys: 261202-linux-network-080
---

- 출처 / 참고: IETF RFC 5798 (Virtual Router Redundancy Protocol Version 3), Keepalived Official Documentation (keepalived.conf(5), VRRP troubleshooting)

> 명령어: `ip`, `tcpdump`, `systemctl`, `journalctl`, `arping`, `iptables`  
> 키워드: Keepalived, VRRP, Split-Brain, Dual Master, VIP Conflict, IP Protocol 112, Multicast 224.0.0.18, Unicast Peer, nopreempt  
> 사용처: Active-Standby 이중화 서버에서 두 노드가 동시에 MASTER 상태가 되어 동일한 VIP(가상 IP)를 양쪽 다 선점함으로써 패킷 유실과 서비스 단절을 일으키는 스플릿 브레인 장애 해결

---

> 실행예제

Keepalived로 구성된 Active-Standby 이중화 게이트웨이나 로드밸런서에서 네트워크 순단 또는 방화벽 차단으로 인해 양쪽 노드 모두에 VIP가 동시에 할당되는 **스플릿 브레인(Dual-Master)** 현상이 발생했을 때, 양 노드의 IP 할당 상태와 VRRP 광고 패킷(IP Protocol 112) 수신 여부를 진단합니다.

```bash
# 1. 양쪽 노드(Master / Backup)에서 동일한 VIP가 동시에 바인딩되어 있는지 확인
# [Node 1 실행]
$ ip -4 addr show eth0 | grep "10.10.10.100"
#     inet 10.10.10.100/32 scope global eth0   <-- Node 1이 VIP 보유 중

# [Node 2 실행]
$ ip -4 addr show eth0 | grep "10.10.10.100"
#     inet 10.10.10.100/32 scope global eth0   <-- Node 2도 동시에 VIP를 보유 중! (스플릿 브레인 확정)

# 2. Keepalived 서비스 로그에서 BACKUP -> MASTER 강제 승격 사유 확인
$ sudo journalctl -u keepalived -n 30 --no-pager | grep -iE "VRRP_Instance|MASTER|BACKUP|advert"
# Dec 02 11:05:12 lb02 Keepalived_vrrp[2140]: (VI_1) Receive advertisement timeout
# Dec 02 11:05:12 lb02 Keepalived_vrrp[2140]: (VI_1) Entering MASTER STATE
# -> Node 2가 Node 1로부터 오는 VRRP 광고(Advertisement) 패킷을 3회 연속 못 받아 마스터로 승격됨

# 3. VRRP 패킷(IP Protocol 112, 멀티캐스트 224.0.0.18) 송수신 실시간 캡처
$ sudo tcpdump -ni eth0 proto 112 -c 10
# 11:10:01.101 IP 10.10.10.11 > 224.0.0.18: VRRPv2, Advertisement, vrid 51, prio 100, authtype simple, intvl 1s, length 20
# 11:10:01.405 IP 10.10.10.12 > 224.0.0.18: VRRPv2, Advertisement, vrid 51, prio 90, authtype simple, intvl 1s, length 20
# -> 서로 다른 두 노드가 동시에 광고 패킷을 뿌리고 있거나, 한쪽에서 수신(Incoming) 패킷이 전혀 안 보인다면 방화벽/스위치 멀티캐스트 차단 확인

# 4. 로컬 방화벽(firewalld / iptables)에서 IP Protocol 112 (vrrp) 허용 여부 점검
$ sudo iptables -L INPUT -n -v | grep -E "112|224.0.0.18|vrrp"
# (출력 없음 -> 기본 DROP/REJECT 방화벽 정책에 의해 상대방 VRRP 패킷이 차단되고 있음)
```

&nbsp;
&nbsp;

## 스크립트

Keepalived가 구동 중인 리눅스 노드에서 **1) 로컬 방화벽의 VRRP(Protocol 112) 및 멀티캐스트(224.0.0.18) 허용 여부, 2) 동일 서브넷 내 다른 장비가 내 VIP를 동시에 점유하고 있는지(`arping` 기반 스플릿 브레인 탐지), 3) `keepalived.conf` 내 유니캐스트(`unicast_peer`) 및 비선점(`nopreempt`) 안전 옵션 적용 상태**를 자동 검증하는 진단 쉘 스크립트입니다.

```bash
#!/bin/bash
# diagnose_keepalived_split_brain.sh - Diagnose Keepalived VRRP Split-Brain, Protocol 112 blocks, and VIP conflicts

CONF_FILE="/etc/keepalived/keepalived.conf"

echo "=========================================="
echo " [Keepalived VRRP 스플릿 브레인 정밀 진단기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 방화벽 규칙 및 arping 실행을 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

# 1. Keepalived 서비스 구동 상태 확인
echo -e "\n[1] Keepalived 서비스 데몬 상태:"
if systemctl is-active --quiet keepalived; then
    echo "  [정상] keepalived 데몬 구동 중"
else
    echo "  [치명적] keepalived 서비스가 중지되어 있습니다!"
    exit 1
fi

# 2. 로컬 방화벽에서 VRRP (Protocol 112) 차단 여부 검사
echo -e "\n[2] 로컬 방화벽 VRRP(IP Protocol 112) 허용 점검:"
IPT_DROP=$(iptables -L INPUT -n 2>/dev/null | grep -E "^(DROP|REJECT)\s+all")
IPT_VRRP=$(iptables -L INPUT -n 2>/dev/null | grep -E "112|224\.0\.0\.18")

if [ -n "$IPT_DROP" ] && [ -z "$IPT_VRRP" ]; then
    echo "  [치명적 경고] INPUT 체인에 전체 차단 규칙이 있으나 VRRP(Protocol 112) 허용 규칙이 없습니다!"
    echo "  -> 현상: 상대 노드가 보낸 VRRP 패킷을 로컬 방화벽이 버려서 양쪽 모두 MASTER가 되는 스플릿 브레인이 발생합니다."
    echo "  -> 즉시 조치: iptables -I INPUT -p vrrp -j ACCEPT (또는 firewall-cmd --add-protocol=vrrp --permanent)"
else
    echo "  [정상] VRRP 통신이 로컬 방화벽에 의해 차단되지 않고 있습니다."
fi

# 3. 설정 파일 분석 및 현재 노드의 VIP 보유 여부 / 충돌(Dual-Master) 확인
if [ -f "$CONF_FILE" ]; then
    echo -e "\n[3] 설정 파일(${CONF_FILE}) 및 VIP 점유 상태 분석:"
    
    VRRP_IFACE=$(awk '/virtual_ipaddress/,/}/ {print}' "$CONF_FILE" | grep -oE "dev [a-zA-Z0-9\._-]+" | awk '{print $2}' | head -n 1)
    [ -z "$VRRP_IFACE" ] && VRRP_IFACE=$(grep -E "^\s*interface\s+" "$CONF_FILE" | awk '{print $2}' | head -n 1)
    
    VIP_LIST=$(awk '/virtual_ipaddress/,/}/ {if($1 ~ /^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/) print $1}' "$CONF_FILE" | cut -d'/' -f1)
    
    for VIP in $VIP_LIST; do
        if ip -4 addr show "$VRRP_IFACE" 2>/dev/null | grep -q "$VIP"; then
            echo "  - VIP [${VIP}] (${VRRP_IFACE}) : 현재 이 노드가 [MASTER]로 점유 중"
            
            # arping으로 동일 대역 내 다른 노드가 이 VIP에 동시에 응답하는지 검사
            if command -v arping &>/dev/null; then
                CONFLICT_CHECK=$(arping -D -I "$VRRP_IFACE" -c 2 -w 2 "$VIP" 2>&1)
                if echo "$CONFLICT_CHECK" | grep -q "Unicast reply"; then
                    echo "    [!] 치명적 경고: 네트워크 상의 다른 노드도 동시에 VIP(${VIP})를 점유하고 있습니다! (Split-Brain 발생 중)"
                else
                    echo "    [정상] 네트워크 내 VIP 단독 점유 무결성 확인됨."
                fi
            fi
        else
            echo "  - VIP [${VIP}] (${VRRP_IFACE}) : 현재 [BACKUP] 대기 상태 (미점유)"
        fi
    done
    
    # 4. 유니캐스트 및 nopreempt 권장 설정 확인
    echo -e "\n[4] 스플릿 브레인 예방 권장 옵션 점검:"
    if grep -q "unicast_peer" "$CONF_FILE"; then
        echo "  - 통신 방식 : Unicast(유니캐스트) 설정됨 (클라우드 및 멀티캐스트 차단 스위치에 안전)"
    else
        echo "  - 통신 방식 : Multicast(224.0.0.18) 기본값 사용 중 (스위치 IGMP Snooping 환경에서는 unicast_peer 전환 권장)"
    fi
    
    if grep -q "nopreempt" "$CONF_FILE"; then
        echo "  - 선점 모드 : nopreempt 활성화됨 (장애 복구 후 불필요한 VIP 재절체 방지)"
    else
        echo "  - 선점 모드 : preempt(기본값) 사용 중 (장애 노드 복귀 시 VIP가 다시 넘어오면서 세션이 한 번 더 끊길 수 있음)"
    fi
fi

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

리눅스 환경에서 고가용성(HA) 가상 IP(VIP)를 구현할 때 가장 많이 쓰이는 **Keepalived(VRRP 프로토콜)**의 최대 적은 바로 양쪽 노드가 서로 상대방이 죽었다고 착각하여 둘 다 VIP를 들고 일어나는 **스플릿 브레인(Split-Brain / Dual-Master)** 현상입니다.

### 1. 스플릿 브레인이 발생하는 4대 핵심 원인

1. **로컬 방화벽(`firewalld` / `iptables`)의 VRRP(Protocol 112) 차단**:
   * VRRP는 TCP나 UDP가 아니라 **IP 프로토콜 번호 112번**을 사용합니다.
   * 서버 보안 강화를 위해 방화벽을 켜면서 SSH(22), HTTP(80/443)만 허용하고 `protocol 112`를 열어주지 않으면, Backup 노드는 Master가 살아있음에도 광고 패킷을 수신하지 못해 즉시 스스로를 Master로 승격시킵니다.
2. **L2 스위치 IGMP Snooping 및 클라우드(AWS/NCP)의 멀티캐스트 차단**:
   * Keepalived는 기본적으로 멀티캐스트 주소인 **`224.0.0.18`**로 VRRP 광고를 뿌립니다.
   * 퍼블릭 클라우드 VPC 환경이나 엄격한 IGMP Snooping이 걸린 L2 스위치에서는 멀티캐스트 패킷을 필터링하여 드롭시키므로, 반드시 `unicast_src_ip`와 `unicast_peer`를 명시한 **유니캐스트(Unicast) 모드**로 전환해야 합니다.
3. **CPU 100% 포화로 인한 VRRP 스케줄링 지연**:
   * Master 노드의 CPU가 100% 포화되어 `keepalived` 프로세스가 1초마다 VRRP 패킷을 쏘지 못하면(3초 이상 지연), Backup 노드가 VIP를 뺏어갑니다.
4. **헬스체크 스크립트(`vrrp_script`)의 비대칭 동작**:
   * Master 노드의 서비스 데몬이 죽었는데 우선순위 차감(`weight -20`) 설정이 잘못되어 우선순위가 Backup보다 여전히 높게 유지되면, 절체가 안 되거나 플랩이 발생합니다.

### 2. 스플릿 브레인 원천 차단 표준 구성 (`/etc/keepalived/keepalived.conf`)

```text
global_defs {
    router_id LB_NODE_01
    # 스크립트 보안 경고 방지
    enable_script_security
    script_user root
}

vrrp_script chk_haproxy {
    script "/usr/bin/killall -0 haproxy"
    interval 2
    weight -20
    fall 2
    rise 2
}

vrrp_instance VI_1 {
    state BACKUP          # 양쪽 모두 BACKUP으로 두고 nopreempt를 쓰는 것이 재절체 방지에 유리함
    interface eth0
    virtual_router_id 51
    priority 100          # Node 1은 100, Node 2는 90 설정
    advert_int 1
    nopreempt             # 장애 복구 후 기존 마스터가 돌아와도 VIP를 다시 뺏어오지 않음

    # 멀티캐스트 차단 환경에서도 100% 동작하는 유니캐스트 통신 강제
    unicast_src_ip 10.10.10.11
    unicast_peer {
        10.10.10.12
    }

    virtual_ipaddress {
        10.10.10.100/24 dev eth0
    }

    track_script {
        chk_haproxy
    }
}
```

&nbsp;
&nbsp;

## 주의사항

1. **동일 서브넷 내 다른 Keepalived 클러스터와 `virtual_router_id` 중복 금지**:
   * 같은 L2 VLAN 안에 여러 쌍의 Keepalived 클러스터를 구축할 때, `virtual_router_id` 숫자(1~255)를 모두 기본값인 `51`로 똑같이 복제해 쓰면 서로 다른 서비스 클러스터끼리 VRRP 패킷이 충돌하여 VIP가 엉뚱한 장비로 넘어가는 대형 사고가 터집니다. 클러스터마다 고유한 VRID 번호를 부여해야 합니다.

2. **`nopreempt` 옵션 사용 시 양쪽 노드 모두 `state BACKUP`으로 설정 필수**:
   * Keepalived 문법상 `nopreempt` 옵션은 `state MASTER`로 선언된 인스턴스에서는 무시됩니다. 장애 복구 후 불필요한 2차 서비스 단절(VIP 재탈환)을 막으려면 양쪽 노드 모두 `state BACKUP`으로 선언하고 `priority` 차이(100 vs 90)와 `nopreempt`를 함께 지정해야 합니다.

3. **방화벽 규칙에 VRRP 및 GARP 허용 필수**:
   * `firewalld` 사용 시:
     ```bash
     sudo firewall-cmd --permanent --add-protocol=vrrp
     sudo firewall-cmd --reload
     ```
   * 또한 VIP가 넘어간 직후 주변 스위치 MAC 테이블 갱신을 위해 Keepalived가 발송하는 Gratuitous ARP가 차단되지 않도록 L2 스위치 DAI 예외 처리도 함께 확인해야 합니다.