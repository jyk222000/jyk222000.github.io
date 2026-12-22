---
title: "[Linux 6] grep, find, PATH 활용"
date: 2026-10-20 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, grep, find, regex, path]
description: "로그에서 필요한 줄을 찾고, 조건에 맞는 파일을 찾고, 어디서나 실행되는 명령 만들기"
render_with_liquid: false
---

## 연습용 로그

```bash
cat << 'EOF' > server.log
[2026-06-06 10:00:01] [INFO] Server started successfully on port 8080
[2026-06-06 10:05:22] [WARNING] High memory usage detected: 85%
[2026-06-06 10:10:45] [ERROR] Database connection timeout (IP: 192.168.1.50)
[2026-06-06 10:11:00] [INFO] User login success: user_id=admin
[2026-06-06 10:15:30] [ERROR] NullPointerException in payment module
[2026-06-06 10:20:00] [DEBUG] Cache cleared by system
[2026-06-06 10:25:12] [FATAL] Disk full on /var/log partition
EOF
```

## grep: 내용 찾기

로그에서 자주 쓴 조합이다.

```bash
grep -ni "error" server.log              # 줄 번호와 함께, 대소문자 무시
grep -vi "info" server.log               # INFO를 제외한 나머지
grep -C 1 -i "fatal" server.log          # 앞뒤 1줄까지 (장애 직전 상황 확인)
grep -Ei "error|fatal" server.log        # 여러 조건
grep -ci "error" server.log              # 건수
ss -antp | grep -i estab | wc -l         # 연결된 TCP 세션 수
```

`egrep`과 `fgrep`은 이제 `grep -E`, `grep -F`로 쓰는 것이 권장된다.

옵션별로 결과가 어떻게 달라지는지 보자.

```bash
grep -n "ERROR" server.log
# 3:[2026-06-06 10:10:45] [ERROR] Database connection timeout (IP: 192.168.1.50)
# 5:[2026-06-06 10:15:30] [ERROR] NullPointerException in payment module

grep -C 1 "FATAL" server.log
# [2026-06-06 10:20:00] [DEBUG] Cache cleared by system
# [2026-06-06 10:25:12] [FATAL] Disk full on /var/log partition
```

장애 원인은 오류가 난 줄보다 **바로 앞 줄**에 있을 때가 많다. 그래서 앞뒤를 함께 보는 `-C`(앞만은 `-B`, 뒤만은 `-A`)를 자주 쓴다.

`ss -antp | grep estab`은 아무것도 나오지 않는다. 실제 출력은 대문자 `ESTAB`이기 때문이다. 결과가 비었을 때는 정말 없는 것인지, 대소문자가 다른 것인지 `-i`로 한 번 더 확인한다.

### 정규표현식 기본

| 기호 | 의미 | 예 |
| --- | --- | --- |
| `^` / `$` | 줄의 시작 / 끝 | `^root` |
| `.` | 아무 문자 하나 | `a.c` |
| `*` | 앞 문자가 0번 이상 | `10*` |
| `[ ]` | 안의 문자 중 하나 | `[0-9]` |
| `+`, `\|`, `( )` | 1번 이상, 또는, 묶기 (`-E` 필요) | `error\|fatal` |

```bash
grep -E '^[^:]+:[^:]*:[0-9]{4}:' /etc/passwd   # UID가 네 자리인 계정
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' server.log
# 192.168.1.50
```

`-o`는 일치한 부분만 출력한다. 로그에서 IP만 뽑을 때 편하다.

## find: 파일 찾기

```bash
# /etc에서 10KB 크기의 파일을 찾아 복사
find /etc -type f -size 10k -exec cp {} /tmp/findfiles \;

# SUID/SGID가 붙은 파일 점검
find / -type f \( -perm -4000 -o -perm -2000 \) -exec ls -l {} \;
```

`{}` 자리에 찾은 파일이 들어가고 `\;`가 명령의 끝을 나타낸다. 두 번째 명령은 권한 상승에 악용될 수 있는 파일을 찾는 보안 점검이라, 결과를 주기적으로 메일이나 Slack으로 받도록 만들기도 한다.

### 자주 쓴 조건

| 조건 | 예 |
| --- | --- |
| 이름 | `-name "*.log"` |
| 종류 | `-type f` (파일), `-type d` (디렉터리) |
| 크기 | `-size +100M` (100MB 초과) |
| 수정한 날 | `-mtime +15` (15일보다 오래됨) |
| 소유자 | `-user kevin` |
| 권한 | `-perm -4000` |

여러 종류를 한 번에 찾을 때는 괄호로 묶는다. 괄호는 셸에서도 특별한 뜻이 있어 앞에 `\`를 붙인다.

```bash
find /etc \( -type d -o -type f \) -user kevin -exec cp -r {} /tmp/findfiles \;
```

삭제 명령과 함께 쓸 때는 먼저 `-print`로 목록을 확인하고, 맞으면 `-delete`로 바꾼다.

```bash
find /BACKUP -name "*.tar.gz" -mtime +15 -print
find /BACKUP -name "*.tar.gz" -mtime +15 -delete
```

> `-size 10k`는 정확히 10240바이트가 아니라 "1KB 단위로 **올림**했을 때 10인 파일"이다. 그래서 9.2KB 파일도 함께 나온다.
{: .prompt-info }

## 명령어는 왜 아무 데서나 실행될까

`find`는 `/usr/bin/find`에 있는데도 경로 없이 실행된다. 셸이 `$PATH`에 적힌 디렉터리를 차례로 뒤지기 때문이다.

```bash
echo $PATH
which find          # 실제로 실행되는 파일의 경로

# 내 스크립트 폴더를 추가 (~/.bash_profile에 저장하면 영구 적용)
export PATH=$PATH:/root/LABs
```

`PATH=` 뒤에 `$PATH:`를 빠뜨리면 기존 경로가 모두 사라져 `ls`조차 실행되지 않으니 주의한다.

`which`는 실행되는 파일 하나를, `whereis`는 실행 파일과 매뉴얼 위치까지 함께 보여 준다.

### 내 스크립트를 명령어처럼 쓰는 두 가지 방법

1. 스크립트가 있는 폴더를 `PATH`에 추가한다.
2. 이미 `PATH`에 있는 폴더(`/root/bin`)로 스크립트를 옮긴다.

```bash
mkdir -p ~/bin && cp ~/LABs/*.sh ~/bin/
fw_enable.sh        # 이제 ./ 없이 어디서나 실행된다
```

이후 실습에서는 두 번째 방법을 썼다. 관리할 폴더가 하나라 단순하다.

## 응용: 가짜 sqlplus 만들기

Oracle 같은 대형 프로그램은 전용 계정과 폴더를 만들고 `PATH`를 직접 잡아 줘야 한다. 실제로 설치하지 않고 과정만 흉내 내 봤다.

```bash
useradd oracle
mkdir -p /u01/app/oracle/product/19.2.0/db_1/bin
chown -R oracle:oracle /u01
su - oracle
```

```bash
export ORACLE_HOME=/u01/app/oracle/product/19.2.0/db_1
export PATH=$PATH:$ORACLE_HOME/bin
```
{: file="/home/oracle/.bash_profile" }

```bash
source ~/.bash_profile
printf '#!/bin/bash\necho "DB connection."\n' > $ORACLE_HOME/bin/sqlplus
chmod +x $ORACLE_HOME/bin/sqlplus
sqlplus
# DB connection.
```

계정 생성, 소유권, 환경 변수, PATH, 실행 권한이 모두 맞아야 마지막 줄이 나온다. 하나라도 빠지면 `Permission denied`나 `command not found`가 나오니, 오류 메시지를 보고 어느 단계인지 짚어 볼 수 있다.
