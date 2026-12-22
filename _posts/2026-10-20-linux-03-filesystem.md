---
title: "[Linux 3] 파일 시스템: 블록, inode, 링크, 검색"
date: 2026-10-20 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, inode, find, grep, path]
description: "inode로 이해하는 하드 링크와 심볼릭 링크, 그리고 find와 grep 활용"
render_with_liquid: false
---

## 운영 중에 만나는 세 가지 상황

1. **디스크가 가득 참**: 쓰기가 멈추면 결제 같은 핵심 기능이 중단된다. `df`로 어느 파티션인지, `du`로 어느 디렉터리인지 찾고 정리한다.
2. **서버가 느림**: `top`으로 자원을 독점하는 프로세스를 찾는다.
3. **권한 실수로 인한 사고**: `chmod`, `chown`, ACL을 점검한다.

```bash
df -h                     # 파티션별 사용량
du -sh /var/log/*         # 디렉터리별 크기
truncate -s 0 app.log     # 파일은 두고 내용만 비우기
```

프로세스가 열고 있는 로그를 `rm`으로 지우면 공간이 바로 반환되지 않는다. 그래서 실행 중인 서비스의 로그는 `truncate`로 비운다.

## 블록과 inode

디스크를 포맷하면 보통 4KB 크기의 **블록**으로 나뉜다. 파일은 이 블록들에 저장되고, 파일의 권한·소유자·블록 위치 같은 정보는 **inode**에 들어 있다. 파일 이름은 inode가 아니라 디렉터리에 적혀 있다. 즉 디렉터리는 "이름 → inode 번호" 목록이다.

```bash
ls -li
# 3670044 -rw-r--r--. 1 root root 1046 Oct 15 15:55 20261015-sar.txt
#  ↑ inode 번호
```

디스크 성능은 두 지표로 본다.

- **IOPS**: 초당 입출력 횟수. 작은 요청이 많은 결제·주문 시스템에서 중요
- **MB/s**: 초당 처리량. 큰 파일을 읽는 분석 작업에서 중요

## 하드 링크와 심볼릭 링크

![하드 링크는 같은 inode를 공유하고 심볼릭 링크는 경로를 저장하는 구조](/assets/img/posts/inode-links.svg){: w="800" h="330" }
_두 링크의 차이는 inode에 있다_

| | 하드 링크 | 심볼릭 링크 |
| --- | --- | --- |
| 만들기 | `ln 원본 링크` | `ln -s 원본 링크` |
| inode | 원본과 같음 | 별도 |
| 원본을 지우면 | 데이터가 남아 있음 | 끊어진 링크가 됨 |
| 디렉터리 | 불가 | 가능 |

하드 링크는 데이터에 이름을 하나 더 붙이는 것이라, 원본 이름을 지워도 다른 이름으로 접근할 수 있다. 실제 사례도 있다. `adduser`를 따라가 보면 `useradd`의 심볼릭 링크다.

```bash
ls -l /usr/sbin/adduser
# lrwxrwxrwx. 1 root root 7 Feb 23 2026 /usr/sbin/adduser -> useradd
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

## find: 파일 찾기

```bash
# /etc에서 10KB 크기의 파일을 찾아 복사
find /etc -type f -size 10k -exec cp {} /tmp/findfiles \;

# SUID/SGID가 붙은 파일 점검
find / -type f \( -perm -4000 -o -perm -2000 \) -exec ls -l {} \;
```

`{}` 자리에 찾은 파일이 들어가고 `\;`가 명령의 끝을 나타낸다. 두 번째 명령은 권한 상승에 악용될 수 있는 파일을 찾는 보안 점검이라, 결과를 주기적으로 메일이나 Slack으로 받도록 만들기도 한다.

## 명령어는 왜 아무 데서나 실행될까

`find`는 `/usr/bin/find`에 있는데도 경로 없이 실행된다. 셸이 `$PATH`에 적힌 디렉터리를 차례로 뒤지기 때문이다.

```bash
echo $PATH
which find          # 실제로 실행되는 파일의 경로

# 내 스크립트 폴더를 추가 (~/.bash_profile에 저장하면 영구 적용)
export PATH=$PATH:/root/LABs
```

`PATH=` 뒤에 `$PATH:`를 빠뜨리면 기존 경로가 모두 사라져 `ls`조차 실행되지 않으니 주의한다.

## 기억할 습관

- `rm`은 휴지통이 없다. `rm -rf`는 경로를 두 번 확인한다.
- 중요한 파일은 `mv`보다 `cp`로 복사해 확인한 뒤 원본을 지운다.
- 디렉터리를 복사할 때는 `cp -r`, 원격이면 `scp -r`을 쓴다.
