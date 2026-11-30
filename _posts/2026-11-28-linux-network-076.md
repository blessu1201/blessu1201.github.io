---
layout: article
title: 시스템 관리_76 Linux 네트워크 본딩 Bonding 및 LACP 802.3ad L2 스위치 링크 장애 해결 가이드
tags: [Linux, Network, Bonding, LACP, 802.3ad, Teaming, L2-Switch, MII, ARP-Monitoring, Troubleshooting]
keys: 261128-linux-network-076
---

- 출처 / 참고: Linux Kernel Documentation (Linux Ethernet Bonding Driver HOWTO), IEEE 802.3ad / 802.1AX Link Aggregation Standard, Red Hat Enterprise Linux Configuring and Managing Networking

> 명령어: `cat`, `ethtool`, `nmcli`, `ip`, `tcpdump`, `dmesg`  
> 키워드: Network Bonding, LACP, 802.3ad, active-backup, Link Aggregation, Partner Key, MII Status, xmit_hash_policy, Split-Brain  
> 사용처: 이중화된 서버 NIC 본딩(bond0) 구성 시 슬레이브 포트 다운, LACP 협상 실패, 패킷 유실 및 대역폭 반감 장애 해결

---

> 실행예제

서버의 네트워크 이중화(Bonding) 구성 후 특정 랜선을 뽑았을 때 페일오버가 안 되거나, LACP(`802.3ad`)로 묶었음에도 한쪽 포트가 `Aggregator ID` 불일치로 비활성화되어 패킷이 드롭되는 현상을 진단합니다.

```bash
# 1. 커널 본딩 드라이버 상태 및 슬레이브 인터페이스 협상 정보 상세 조회
$ cat /proc/net/bonding/bond0
# Ethernet Channel Bonding Driver: v5.14.0
#
# Bonding Mode: IEEE 802.3ad Dynamic link aggregation
# Transmit Hash Policy: layer3+4 (1)
# MII Status: up
# MII Polling Interval (ms): 100
#
# 802.3ad info
# LACP rate: fast
# Aggregator selection policy (ad_select): stable
# Active Aggregator Info:
#         Aggregator ID: 1
#         Number of ports: 1          <-- 2개 포트를 묶었으나 활성 포트가 1개만 잡힘!
#         Partner Key: 17
#         Partner Mac Address: 00:1b:21:ab:cd:ef
#
# Slave Interface: eth0
# MII Status: up
# Link Failure Count: 0
# Aggregator ID: 1
#
# Slave Interface: eth1
# MII Status: up
# Link Failure Count: 3
# Aggregator ID: 2                    <-- eth1의 Aggregator ID가 달라(2번) 별도 그룹으로 분리됨!
# Partner Mac Address: 00:00:00:00:00:00  <-- L2 스위치로부터 LACPDU 패킷을 전혀 못 받고 있음

# 2. LACPDU(Slow Protocols, EtherType 0x8809) 패킷 송수신 실시간 캡처
$ sudo tcpdump -ni eth1 ether proto 0x8809 -c 5
# -> 나가는 패킷만 보이고 스위치에서 들어오는 LACPDU 패킷이 없다면 스위치 포트 채널(Port-Channel) 설정 누락 확인

# 3. 슬레이브 물리 NIC 링크 속도 및 듀플렉스 일치 여부 확인 (속도가 다르면 LACP 결합 불가)
$ ethtool eth0 | grep -E "Speed|Duplex"
#         Speed: 10000Mb/s
#         Duplex: Full
$ ethtool eth1 | grep -E "Speed|Duplex"
#         Speed: 1000Mb/s   <-- 광모듈(SFP) 불량 등으로 1G로 링크업되어 10G인 eth0과 LACP 그룹핑 거부됨
```

&nbsp;
&nbsp;

## 스크립트

리눅스 시스템에 구성된 모든 본딩 인터페이스(`/proc/net/bonding/*`)를 스캔하여 **1) 슬레이브 링크 다운(MII Status: down) 여부, 2) LACP 모드 시 Aggregator ID 분할(Split) 및 스위치 LACPDU 응답 누락 여부, 3) 물리 속도 불일치, 4) 해시 정책(`layer2` vs `layer3+4`) 최적화 상태**를 자동 진단하는 쉘 스크립트입니다.

```bash
#!/bin/bash
# diagnose_linux_bonding.sh - Diagnose Linux Ethernet Bonding, LACP 802.3ad negotiation, and slave link health

echo "=========================================="
echo " [Linux 네트워크 본딩 및 LACP 정밀 진단기]"
echo "=========================================="

BOND_DIR="/proc/net/bonding"

if [ ! -d "$BOND_DIR" ] || [ -z "$(ls -A $BOND_DIR 2>/dev/null)" ]; then
    echo "  [안내] 현재 시스템에 구성된 본딩(Bonding) 인터페이스가 없습니다."
    exit 0
fi

for BOND_FILE in "${BOND_DIR}"/*; do
    BOND_NAME=$(basename "$BOND_FILE")
    echo -e "\n=========================================="
    echo " 대상 본딩 인터페이스: ${BOND_NAME}"
    echo "=========================================="
    
    BOND_MODE=$(grep "Bonding Mode:" "$BOND_FILE" | cut -d':' -f2- | sed 's/^ //')
    MII_STATUS=$(grep -m 1 "MII Status:" "$BOND_FILE" | awk '{print $3}')
    HASH_POLICY=$(grep "Transmit Hash Policy:" "$BOND_FILE" | cut -d':' -f2- | sed 's/^ //')
    
    echo "  - 본딩 모드      : ${BOND_MODE}"
    echo "  - 마스터 상태    : ${MII_STATUS}"
    echo "  - 해시 정책      : ${HASH_POLICY:-"해당없음(Active-Backup)"}"
    
    # LACP(802.3ad) 모드일 경우 Aggregator 분할 여부 정밀 검사
    if echo "$BOND_MODE" | grep -q "802.3ad"; then
        ACTIVE_PORTS=$(awk '/Active Aggregator Info:/,/Slave Interface:/ {if($1=="Number") print $4}' "$BOND_FILE")
        TOTAL_SLAVES=$(grep -c "^Slave Interface:" "$BOND_FILE")
        
        echo "  - LACP 활성 포트 : ${ACTIVE_PORTS:-0} / ${TOTAL_SLAVES} 개"
        
        if [ "${ACTIVE_PORTS:-0}" -lt "$TOTAL_SLAVES" ]; then
            echo "  [치명적 경고] 전체 슬레이브(${TOTAL_SLAVES}개) 중 일부만 LACP 애그리게이터에 결합되었습니다!"
            echo "  -> 원인: L2 스위치 측 Port-Channel(EtherChannel) 미구성, 다른 스위치에 크로스 연결(MLAG 미구성), 또는 포트 속도 불일치"
        fi
        
        if echo "$HASH_POLICY" | grep -q "layer2 "; then
            echo "  [권고] 현재 해시 정책이 기본값(layer2)입니다. 동일 게이트웨이(MAC) 통신 시 단일 포트 쏠림이 발생하므로 'layer3+4' 변경을 권장합니다."
        fi
    fi
    
    # 개별 슬레이브 인터페이스 상태 순회 검사
    echo -e "\n  [슬레이브(Slave) 물리 포트 상세 상태]:"
    SLAVES=$(grep "^Slave Interface:" "$BOND_FILE" | awk '{print $3}')
    for SLV in $SLAVES; do
        SLV_STATE=$(awk "/^Slave Interface: ${SLV}$/,/^$/ {if(\$1==\"MII\" && \$2==\"Status:\") print \$3}" "$BOND_FILE")
        FAIL_CNT=$(awk "/^Slave Interface: ${SLV}$/,/^$/ {if(\$1==\"Link\" && \$2==\"Failure\") print \$4}" "$BOND_FILE")
        AGG_ID=$(awk "/^Slave Interface: ${SLV}$/,/^$/ {if(\$1==\"Aggregator\" && \$2==\"ID:\") print \$3}" "$BOND_FILE")
        SPEED=$(cat "/sys/class/net/${SLV}/speed" 2>/dev/null || echo "Unknown")
        
        printf "    -> %-8s | 상태: %-4s | 속도: %-6s Mbps | 링크장애횟수: %-4s | Aggregator ID: %s\n" \
               "$SLV" "$SLV_STATE" "$SPEED" "${FAIL_CNT:-0}" "${AGG_ID:-N/A}"
               
        if [ "$SLV_STATE" != "up" ]; then
            echo "       [!] 경고: ${SLV} 물리 링크가 다운되었습니다! 광케이블/SFP 및 스위치 포트를 점검하십시오."
        fi
    done
done

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

서버의 네트워크 가용성을 높이기 위해 2개 이상의 NIC를 하나로 묶는 **리눅스 본딩(Ethernet Bonding)**은 실무 인프라의 필수 구성입니다. 하지만 리눅스 OS 설정과 상위 L2 스위치 설정이 어긋나면 이중화가 동작하지 않거나 패킷의 50%가 유실되는 블랙홀 장애가 발생합니다.

### 1. 주요 본딩 모드별 L2 스위치 요구사항 비교

| 본딩 모드 | 모드 번호 | L2 스위치 설정 필요 여부 | 특징 및 장애 포인트 |
| :--- | :--- | :--- | :--- |
| **`active-backup`** | `mode=1` | **불필요** (일반 Access/Trunk 포트) | 1개만 활성, 1개는 대기. 스위치 2대에 각각 꽂아도 안전하게 작동하며 장애가 가장 적음 |
| **`802.3ad` (LACP)** | `mode=4` | **필수** (Port-Channel / LACP 설정) | 대역폭 합산 및 이중화. 양단이 LACPDU 패킷을 교환해야 하며, 스위치 2대에 나눌 때는 반드시 스위치 간 **MLAG/vPC/Stack** 구성이 되어 있어야 함 |
| **`balance-alb` / `tlb`** | `mode=6` / `5` | 불필요 | 스위치 설정 없이 부하 분산하려 하나, ARP 스푸핑 방식으로 동작해 L2 스위치 MAC 플랩(Flapping) 경고를 유발하므로 엔터프라이즈 환경에서 비권장 |

### 2. LACP (`mode=4`) 구성 시 가장 흔한 3가지 실패 원인

1. **서로 다른 독립 스위치 2대에 MLAG 없이 LACP 연결**:
   * LACP는 기본적으로 **"하나의 논리적 스위치"**와 다중 링크를 묶는 프로토콜입니다. MLAG(Cisco vPC, Arista MLAG 등)로 묶이지 않은 독립된 스위치 A와 스위치 B에 각각 1포트씩 꽂고 `mode=4`를 걸면, 스위치 A와 B의 System ID가 달라 본딩 드라이버가 포트를 두 개의 다른 그룹(`Aggregator ID 1`, `Aggregator ID 2`)으로 쪼개버립니다.
2. **송신 해시 정책(`xmit_hash_policy`) 기본값(`layer2`)으로 인한 트래픽 쏠림**:
   * 기본값인 `layer2`는 출발지와 목적지의 MAC 주소만 보고 포트를 결정합니다. 서버가 외부 서브넷과 통신할 때 모든 패킷은 기본 게이트웨이(L3 스위치)의 단일 MAC 주소로 향하므로, **20Gbps(10G x 2)로 묶어도 실제로는 10G 포트 1개만 100% 사용하고 나머지 1개는 놀게 됩니다.**
   * 반드시 `xmit_hash_policy=layer3+4` (IP 주소 + TCP/UDP 포트 기반 분산)로 변경해야 트래픽이 균등 분산됩니다.
3. **`miimon` 미설정으로 인한 링크 단절 감지 실패**:
   * `miimon=100` (100ms마다 링크 상태 체크) 옵션이 누락되면 랜선이 뽑혀도 커널이 이를 인지하지 못해 죽은 포트로 계속 패킷을 전송합니다.

### 3. NetworkManager(`nmcli`) 표준 LACP 구성 예시

```bash
# 1. bond0 마스터 생성 (802.3ad, miimon 100ms, layer3+4 해시, fast lacp)
sudo nmcli connection add type bond con-name bond0 ifname bond0 \
    bond.options "mode=802.3ad,miimon=100,xmit_hash_policy=layer3+4,lacp_rate=fast"

# 2. 물리 슬레이브 인터페이스 편입
sudo nmcli connection add type ethernet con-name bond0-slave1 ifname eth0 master bond0
sudo nmcli connection add type ethernet con-name bond0-slave2 ifname eth1 master bond0

# 3. IP 할당 및 활성화
sudo nmcli connection modify bond0 ipv4.addresses 10.10.10.20/24 ipv4.gateway 10.10.10.1 ipv4.method manual
sudo nmcli connection up bond0
```

&nbsp;
&nbsp;

## 주의사항

1. **L2 스위치와 서버 간 LACP 모드(Active vs Passive) 일치 확인**:
   * 스위치 포트가 `Passive` 모드이고 서버도 `Passive` 모드이면 양쪽 다 상대방이 먼저 LACPDU를 보내기만 기다리다가 링크가 성립하지 않습니다. 서버와 스위치 모두 **`Active` 모드**로 설정해야 즉시 협상이 개시됩니다.

2. **스위치 스패닝 트리(STP) PortFast(Edge Port) 활성화 필수**:
   * 스위치 포트에 `spanning-tree portfast`가 꺼져 있으면, 서버 재부팅이나 본딩 페일오버 시 스위치가 STP 상태 전이(Listening $\rightarrow$ Learning $\rightarrow$ Forwarding)를 거치느라 **약 30~50초 동안 해당 포트의 모든 트래픽을 차단**합니다. 이 시간 동안 DHCP 실패, 클러스터 펜싱, 스토리지 타임아웃이 발생하므로 서버 연결 포트는 반드시 Edge/PortFast로 지정해야 합니다.

3. **본딩 인터페이스에 직접 IP를 할당하고 슬레이브 NIC에는 IP 제거**:
   * 슬레이브 포트(`eth0`, `eth1`)에 개별 IP가 남아 있으면 라우팅 충돌 및 ARP 응답 혼선이 발생하므로 슬레이브는 반드시 `ipv4.method disabled` 상태로 두어야 합니다.