---
title: "[Linux 4] 권한, 프로세스, 스케줄링"
date: 2026-10-22 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, permission, process, swap, cron]
description: "chmod와 특수 권한, 프로세스와 시그널, swap, crontab으로 업무 자동화하기"
render_with_liquid: false
---

## 인증과 인가

- **인증(AuthN)**: 누구인지 확인한다. 로그인.
- **인가(AuthZ)**: 무엇을 할 수 있는지 정한다. 권한.

권한은 업무에 필요한 만큼만 준다. 이것이 **최소 권한 원칙(PoLP)**이다.

## chmod

| 대상 | 권한 | 이유 |
| --- | --- | --- |
| 관리자 전용 스크립트 | `700` | 나만 읽고 쓰고 실행 |
| 웹 디렉터리 | `755` | 누구나 들어올 수 있어야 함 |
| 웹 문서 | `644` | 누구나 읽고, 수정은 소유자만 |

디렉터리의 `x`는 실행이 아니라 **들어갈 수 있는 권한**이다. 그래서 파일과 디렉터리는 권한을 따로 줘야 하고, `find`를 쓰면 한 번에 나눠 처리할 수 있다.

```bash
find /opt/webroot -type d -exec chmod 755 {} \;
find /opt/webroot -type f -exec chmod 644 {} \;
```

새 파일의 기본 권한은 `umask`가 정한다. 값이 022면 파일은 666에서 022를 뺀 644, 디렉터리는 755가 된다. 정확히는 뺄셈이 아니라 해당 비트를 끄는 방식이라, 077이어도 음수가 되지 않고 600이 된다.

## 특수 권한: passwd 명령의 비밀

일반 사용자가 비밀번호를 바꾸면 `/etc/shadow`가 수정된다. 그런데 이 파일의 권한은 `----------`이다. 어떻게 가능할까?

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x. 1 root root 91424 Feb 23 2026 /usr/bin/passwd
```

소유자 실행 자리에 `x` 대신 `s`(**SUID**)가 있다. SUID가 붙은 파일은 누가 실행하든 **파일 소유자의 권한으로** 동작한다. `passwd`의 소유자는 root이므로 실행되는 동안 root 권한을 갖고, root는 권한 표시와 상관없이 `shadow`를 수정할 수 있다.

| 특수 권한 | 숫자 | 효과 |
| --- | --- | --- |
| SUID | 4000 | 실행하는 동안 소유자 권한 |
| SGID | 2000 | 디렉터리에 주면 새 파일이 그 그룹을 물려받음 |
| Sticky bit | 1000 | 공용 폴더(`/tmp`)에서 자기 파일만 삭제 가능 |

SUID는 편리하지만 잘못 붙으면 권한 상승 통로가 된다. [3편](/posts/linux-03-filesystem/)의 `find` 명령으로 주기적으로 점검하는 이유다.

### 특정 사용자에게만 권한을 주려면: ACL

`chmod`는 소유자·그룹·기타 세 갈래로만 나눌 수 있다. 한 명에게만 따로 권한을 주려면 ACL을 쓴다.

```bash
setfacl -m u:kevin:rx /reports
getfacl /reports
```

## 프로세스와 스레드

**프로세스**는 메모리에 올라가 실행 중인 프로그램이고, 모든 프로세스는 PID 1인 `systemd`에서 갈라져 나온다. 실행 정보는 `/proc/<PID>`에서 볼 수 있으며 종료되면 사라진다.

![프로세스는 메모리를 따로 갖고, 스레드는 한 프로세스의 메모리를 공유하는 그림](/assets/img/posts/process-thread.svg){: w="800" h="300" }
_프로세스는 각자, 스레드는 함께_

| | 프로세스 | 스레드 |
| --- | --- | --- |
| 메모리 | 독립 | 같은 프로세스 안에서 공유 |
| 생성·전환 비용 | 큼 | 작음 |
| 하나가 죽으면 | 다른 프로세스는 무사 | 프로세스 전체에 영향 가능 |

초당 수만 건을 요청마다 프로세스로 처리하면 메모리가 감당하지 못한다. 그래서 대규모 서비스는 멀티 스레드나 비동기 방식을 쓴다.

CPU가 실행할 작업을 정하는 것을 **스케줄링**, 하던 작업의 상태를 저장하고 다음 작업으로 바꾸는 것을 **컨텍스트 스위칭**이라고 한다.

## 시그널: kill은 죽이는 명령이 아니다

`kill`은 프로세스에 신호를 보내는 명령이다.

| 번호 | 이름 | 의미 |
| --- | --- | --- |
| 15 | SIGTERM | 정리하고 종료해 달라는 요청 (기본값) |
| 9 | SIGKILL | 커널이 즉시 강제 종료. 정리할 기회가 없음 |
| 1 | SIGHUP | 터미널 끊김. 데몬에서는 주로 설정 다시 읽기 |

15를 먼저 보내고, 반응이 없을 때만 9를 쓴다. 9는 데이터가 손상될 수 있다.

Apache의 자식 프로세스 하나를 `kill -9`로 죽여 보니 부모가 새 자식을 만들어 개수를 채웠다. 쿠버네티스에서 말하는 셀프 힐링과 닮은 동작이다.

`restart`는 멈췄다 다시 켜는 것이라 잠깐 끊기고, `reload`는 설정만 다시 읽어 끊기지 않는다.

## swap

![메모리와 swap 영역 사이의 swap out, swap in 흐름](/assets/img/posts/swap-in-out.svg){: w="800" h="220" }
_so와 si는 메모리 기준으로 나가고 들어오는 방향_

`vmstat 1`에서 `si`, `so`가 계속 0이 아니라면 메모리가 부족하다는 뜻이다. 디스크는 메모리보다 훨씬 느려서 서버 전체가 느려진다.

## cron으로 자동화하기

![crontab의 분, 시, 일, 월, 요일, 명령 필드](/assets/img/posts/cron-fields.svg){: w="800" h="220" }
_다섯 칸은 분, 시, 일, 월, 요일 순서_

```text
01 13 * * 6          매주 토요일 13:01
00 12 1 1-10/2 *     1–10월 중 홀수 달 1일 12:00
00 12 * * 1,3,5      월·수·금 12:00
*/5 5-7 3-5 * *      3–5일, 5–7시대에 5분마다
```

Apache 설정과 로그를 매일 백업 서버로 옮기는 작업은 이렇게 만들었다.

```bash
#!/bin/bash
set -e
STAMP=$(date +%Y%m%d_%H%M%S)
DIR=/BACKUP/httpd_total/$STAMP

mkdir -p "$DIR"
tar -czf "$DIR/conf_$STAMP.tar.gz" /etc/httpd
tar -czf "$DIR/logs_$STAMP.tar.gz" /var/log/httpd
scp -r "$DIR" server3:/BACKUP/server1/HTTPD/
```
{: file="/root/bin/httpd_full_backup.sh" }

```text
34 11 * * * /root/bin/httpd_full_backup.sh >> /var/log/httpd_backup.log 2>&1
```
{: file="crontab -e" }

실습에서는 백업, 전송, 삭제를 1분 간격의 cron 세 줄로 나눴는데, 앞 작업이 1분을 넘기면 순서가 꼬인다. 위처럼 스크립트 하나에서 차례로 실행하는 편이 안전하다. 실행 여부는 `/var/log/cron`에서 확인한다.

서버 여러 대가 같은 시각에 일하려면 시계가 맞아야 한다. `chronyc tracking`으로 동기화 상태를 보고, 크게 어긋났으면 `chronyc makestep`으로 맞춘다.
