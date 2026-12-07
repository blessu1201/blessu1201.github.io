---
layout: article
title: 시스템 관리_85 Linux TCP 소켓 파일 디스크립터 고갈 Too many open files 원인 분석 및 해결 가이드
tags: [Linux, Network, System, File-Descriptor, ulimit, fs.file-max, nr_open, systemd, LimitNOFILE, Troubleshooting]
keys: 261207-linux-network-085
---

- 출처 / 참고: Linux man-pages (limits.conf(5), systemd.exec(5), proc(5)), Red Hat Enterprise Linux Performance Tuning Guide (File Descriptors and Socket Limits)

> 명령어: `ulimit`, `lsof`, `ss`, `cat`, `sysctl`, `systemctl`  
> 키워드: Too many open files, File Descriptor, ulimit -n, fs.file-max, fs.nr_open, LimitNOFILE, Socket Leak, CLOSE_WAIT  
> 사용처: 트래픽 급증 시 Nginx, HAProxy, Java WAS 또는 DB 프로세스가 'Too many open files (EMFILE)' 에러를 뿜으며 신규 네트워크 소켓 연결 수락을 거부하는 장애 해결

---

> 실행예제

대규모 동시 접속을 처리하는 웹 서버(Nginx), 프록시, 또는 백엔드 API 서버에서 갑자기 신규 연결이 실패하고 로그에 `accept4() failed (24: Too many open files)` 또는 `java.net.SocketException: Too many open files`가 찍힐 때, 커널 전역 한도와 개별 프로세스 실시간 한도를 점검합니다.

```bash
# 1. 커널 전체(System-wide) 할당된 파일 디스크립터 현황 및 최대 한도 확인
$ cat /proc/sys/fs/file-nr
# 14820   0   9223372036854775807
# (첫 번째 값: 현재 할당된 FD 수 / 두 번째 값: 미사용 FD / 세 번째 값: 커널 최대치 fs.file-max)

# 2. 장애가 발생한 특정 프로세스(예: PID 4510 Nginx/Java)의 실제 런타임 ulimit 한도 확인
# 주의: 셸에서 치는 'ulimit -n'과 systemd로 실행된 데몬의 실제 한도는 다를 수 있으므로 /proc/<PID>/limits 를 봐야 함!
$ cat /proc/4510/limits | grep "Max open files"
# Max open files            1024                 4096                 files
# -> /etc/security/limits.conf 는 늘렸으나 systemd 유닛에 LimitNOFILE 이 빠져 있어서 여전히 1024개로 묶여 있음!

# 3. 해당 프로세스가 현재 실제로 열고 있는 파일 디스크립터 총 개수 확인
$ ls -1 /proc/4510/fd | wc -l
# 1022
# -> 상한선(1024)에 도달하여 신규 소켓 1개도 더 열지 못하는 상태 확정

# 4. 어떤 유형의 소켓/파일이 FD를 독점하고 있는지 분석 (CLOSE_WAIT 누수 여부)
$ ss -tanp | grep "pid=4510" | awk '{print $1}' | sort | uniq -c
#    985 CLOSE-WAIT
#     35 ESTAB
# -> 애플리케이션 코드가 상대방 종료(FIN) 후 close()를 호출하지 않아 CLOSE_WAIT 소켓이 985개 누수됨 확인
```

&nbsp;
&nbsp;

## 스크립트

리눅스 서버에서 가동 중인 주요 네트워크 데몬(Nginx, HAProxy, Java, MySQL 등)의 실제 런타임 `Max open files` 한도와 현재 사용 중인 FD 개수를 전수 비교하여 **80% 이상 고갈 임박 프로세스를 조기 경보**하고, 커널(`fs.file-max`, `fs.nr_open`) 및 `systemd` 서비스의 `LimitNOFILE` 한도를 안전하게 확장해 주는 진단 쉘 스크립트입니다.

```bash
#!/bin/bash
# audit_file_descriptors.sh - Audit process runtime FD limits, detect CLOSE_WAIT socket leaks, and tune limits

WARN_THRESHOLD_PCT=80

echo "=========================================="
echo " [Linux 파일 디스크립터(FD) 및 소켓 고갈 진단기]"
echo "=========================================="

if [ "$EUID" -ne 0 ]; then
    echo "  [오류] 전체 프로세스 /proc/<PID>/fd 스캔을 위해 루트(root) 권한이 필요합니다."
    exit 1
fi

# 1. 커널 전역 파일 디스크립터 한도 점검
FILE_NR=$(cat /proc/sys/fs/file-nr)
ALLOC_FD=$(echo "$FILE_NR" | awk '{print $1}')
MAX_FD=$(echo "$FILE_NR" | awk '{print $3}')
NR_OPEN=$(cat /proc/sys/fs/nr_open)

echo -e "\n[1] 커널 전역 파일 핸들 상태:"
echo "  - 현재 시스템 전체 할당 FD : ${ALLOC_FD} 개"
echo "  - 커널 전역 한도 (file-max): ${MAX_FD}"
echo "  - 프로세스당 커널 절대 상한 (nr_open): ${NR_OPEN}"

# 2. 프로세스별 런타임 FD 점유율 Top 10 스캔 (실제 /proc/<PID>/limits 기준)
echo -e "\n[2] 프로세스별 런타임 FD 사용량 및 상한선 점검 (Top 10):"
printf "  %-8s %-18s %-10s %-10s %-8s\n" "PID" "COMMAND" "CURR_FD" "SOFT_LIMIT" "USAGE(%)"
echo "  ----------------------------------------------------------------"

for PID_DIR in /proc/[0-9]*; do
    PID=$(basename "$PID_DIR")
    [ ! -d "${PID_DIR}/fd" ] && continue
    
    CURR_CNT=$(ls -1 "${PID_DIR}/fd" 2>/dev/null | wc -l)
    SOFT_LIM=$(awk '/Max open files/ {print $4}' "${PID_DIR}/limits" 2>/dev/null)
    COMM=$(cat "${PID_DIR}/comm" 2>/dev/null || echo "unknown")
    
    if [ -n "$SOFT_LIM" ] && [ "$SOFT_LIM" -gt 0 ]; then
        PCT=$(awk "BEGIN {printf \"%.1f\", ($CURR_CNT / $SOFT_LIM) * 100}")
        echo "${CURR_CNT} ${PID} ${COMM} ${SOFT_LIM} ${PCT}"
    fi
done | sort -nr | head -n 10 | while read -r C_CNT P_ID C_NAME S_LIM U_PCT; do
    printf "  %-8s %-18s %-10s %-10s %s%%\n" "$P_ID" "$C_NAME" "$C_CNT" "$S_LIM" "$U_PCT"
    
    if [ $(awk "BEGIN {print ($U_PCT >= $WARN_THRESHOLD_PCT)}") -eq 1 ]; then
        echo "    [!] 치명적 경고: PID ${P_ID}(${C_NAME})가 런타임 한도(${S_LIM})의 ${U_PCT}%를 소진했습니다!"
        echo "    -> systemd 서비스라면 '/etc/systemd/system/${C_NAME}.service.d/limits.conf'에 LimitNOFILE=65535 를 추가하십시오."
    fi
done

# 3. CLOSE_WAIT 소켓 누수(애플리케이션 버그) 집중 프로세스 탐지
echo -e "\n[3] CLOSE_WAIT 소켓 누수(Socket Leak) 의심 프로세스 점검:"
CW_PROCS=$(ss -tanp state close-wait 2>/dev/null | grep -oE 'users:\(\("[^"]+",pid=[0-9]+' | sort | uniq -c | sort -nr | head -n 5)

if [ -n "$CW_PROCS" ]; then
    echo "$CW_PROCS" | sed 's/^/  /'
    echo "  [해설] CLOSE_WAIT가 지속적으로 쌓이면 OS 설정이 아니라 애플리케이션 코드가 소켓 close()를 누락한 버그입니다."
else
    echo "  [정상] 비정상적으로 누적된 CLOSE_WAIT 소켓이 없습니다."
fi

echo -e "\n=========================================="
echo " [진단 완료]"
echo "=========================================="
```

&nbsp;
&nbsp;

## 해설

리눅스 철학에서 **"모든 것은 파일이다(Everything is a file)"**라는 원칙에 따라, 일반 텍스트 파일뿐만 아니라 **모든 TCP/UDP 네트워크 소켓, 파이프, epoll 인스턴스도 각각 1개의 파일 디스크립터(FD)를 소비**합니다. 따라서 동시 접속자가 1만 명인 웹 서버는 최소 2만 개 이상(클라이언트 연결 1만 개 + 백엔드 WAS/DB 연결 1만 개)의 FD를 동시에 열어야 합니다.

### 1. 왜 `/etc/security/limits.conf`를 수정했는데도 적용이 안 되는가?

실무에서 가장 많이 겪는 함정입니다. 과거 SysVinit 시절에는 `/etc/security/limits.conf`에 `nofile 65535`만 적으면 모든 데몬에 적용되었지만, **RHEL 7/8/9 및 Ubuntu 18.04+ 이상의 `systemd` 환경에서는 `limits.conf`를 완전히 무시**합니다.

* **원인**: `limits.conf`는 오직 PAM 인증을 거쳐 로그인하는 **대화형 사용자 세션(SSH 로그인 등)**에만 적용됩니다. 부팅 시 PID 1번(`systemd`)이 직접 띄우는 백그라운드 데몬(Nginx, Tomcat, MySQL, Redis)은 오직 **`systemd` 서비스 유닛의 `LimitNOFILE` 지시어**만을 따르며, 미지정 시 기본값인 `1024`로 제한됩니다.

### 2. FD 고갈을 막기 위한 3계층 한도(Limit) 완벽 설정법

리눅스 시스템의 파일 디스크립터 한도는 3단계 계층 구조를 가지므로 아래에서 위로 모두 열어주어야 합니다.

```
[3단계] 개별 서비스 데몬 한도  --> systemd Drop-in 파일 (LimitNOFILE=65535)
   ▲
[2단계] 단일 프로세스 절대 상한 --> /etc/sysctl.conf (fs.nr_open = 1048576)
   ▲
[1단계] 커널 전체 시스템 한도    --> /etc/sysctl.conf (fs.file-max = 2097152)
```

#### 1단계 & 2단계: 커널 전역 한도 상향 (`/etc/sysctl.d/99-fd-limits.conf`)
```ini
fs.file-max = 2097152
fs.nr_open = 1048576
```
* 적용: `sudo sysctl --system`

#### 3단계: `systemd` 데몬 전용 한도 상향 (원본 유닛 파일 보호를 위해 Drop-in 사용)
```bash
# 예: nginx 서비스의 FD 한도를 65,535로 확장
sudo mkdir -p /etc/systemd/system/nginx.service.d
cat << 'EOF' | sudo tee /etc/systemd/system/nginx.service.d/limits.conf
[Service]
LimitNOFILE=65535
EOF

sudo systemctl daemon-reload
sudo systemctl restart nginx
```
* 적용 후 반드시 `cat /proc/$(pgrep -o nginx)/limits | grep "Max open files"` 명령으로 런타임 수치 변경 여부를 최종 확인해야 합니다.

### 3. `TIME_WAIT` vs `CLOSE_WAIT` 소켓 누수 구분

* **`TIME_WAIT` 다수**: 내가 먼저 연결을 정상 종료(`FIN`)한 뒤 남은 패킷을 기다리는 정상 상태입니다. FD를 점유하지 않으며 포트 번호만 잠시 점유합니다.
* **`CLOSE_WAIT` 다수**: 상대방(외부 API/DB)이 연결을 끊자고 `FIN`을 보냈는데, **내 서버의 애플리케이션 코드가 소켓 `close()` 메서드를 호출하지 않고 방치한 상태**입니다. `CLOSE_WAIT`는 프로세스가 죽기 전까지 **파일 디스크립터(FD)를 영구 점유**하므로, 이 수치가 계속 우상향한다면 OS 튜닝이 아니라 개발팀에 HTTP/DB 커넥션 풀 누수(Resource Leak) 수정을 요청해야 합니다.

&nbsp;
&nbsp;

## 주의사항

1. **`LimitNOFILE=infinity` 설정 시 구형 애플리케이션 오동작 주의**:
   * 일부 오래된 C/Java 애플리케이션이나 런타임은 시작 시 `0`번부터 `RLIMIT_NOFILE` 최대치까지 루프를 돌며 기존 열려있는 FD를 일괄 닫는(`close()`) 초기화 로직을 가지고 있습니다. 이때 `LimitNOFILE=infinity` (10억 개 이상)로 설정하면 프로세스 기동 시 수십억 번의 루프를 도느라 서버 CPU가 100% 치솟으며 기동이 몇 분씩 멈추는 버그가 발생합니다. 반드시 `65535` 또는 `131072` 같은 구체적인 유한 숫자를 지정해야 합니다.

2. **Nginx의 `worker_rlimit_nofile` 별도 지시어 동기화**:
   * Nginx는 `systemd`의 `LimitNOFILE` 외에도 자체 설정 파일(`/etc/nginx/nginx.conf`) 최상단에 `worker_rlimit_nofile 65535;` 및 `events { worker_connections 16384; }`를 함께 맞춰주어야 실제 워커 프로세스가 한도를 100% 활용할 수 있습니다.

3. **프로세스 재시작 없이 런타임 한도 즉시 변경 (`prlimit`)**:
   * 운영 중인 중요 서비스(DB나 WAS)를 당장 재시작할 수 없는 긴급 상황에서는 `prlimit` 명령어로 실행 중인 PID의 한도를 무중단으로 즉시 높일 수 있습니다.
   * 긴급 적용 명령: `sudo prlimit --pid <PID> --nofile=65535:65535`