---
title: "[Linux 10] cron으로 업무 자동화하기"
date: 2026-10-22 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, cron, chrony, automation]
description: "crontab 작성법, 자주 하는 실수, 시간 동기화까지"
render_with_liquid: false
---

## at과 cron

- `at`: 정해진 시각에 **한 번** 실행
- `cron`: 정해진 주기로 **반복** 실행

백업, 로그 정리, 크롤링처럼 매일 하는 일은 cron에 맡긴다. `crontab -e`로 등록하면 `crond` 데몬이 매분 확인해 실행하고, 기록은 `/var/log/cron`에 남는다.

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

## cron에서 자주 하는 실수

**1. 절대 경로를 쓰지 않는다.** cron은 로그인 셸과 달리 `~/.bash_profile`을 읽지 않아 `PATH`가 아주 짧다. 터미널에서는 되는데 cron에서만 안 된다면 대부분 이 문제다.

**2. 출력을 버린다.** `> /dev/null 2>&1`은 성공 메시지와 오류를 모두 버린다. 조용하지만 실패해도 알 수 없다. 로그 파일에 남기는 편이 낫다.

```text
5 11 * * * /root/bin/backup.sh >> /var/log/backup.log 2>&1
```

`2>&1`은 오류(2번)를 표준 출력(1번)이 가는 곳으로 함께 보내라는 뜻이라, 반드시 `>>` 뒤에 적는다.

**3. `%`를 그대로 쓴다.** crontab에서 `%`는 줄바꿈으로 처리된다. `date +%F`를 직접 쓰려면 `date +\%F`로 적거나 스크립트 안으로 옮긴다.

**4. 앞 작업이 끝나기 전에 또 실행된다.** 실행이 길어질 수 있는 작업은 `flock`으로 겹치지 않게 막는다.

```text
*/5 * * * * flock -n /tmp/collect.lock /root/bin/collect.sh
```

**5. 일과 요일을 함께 지정한다.** `0 12 1 * 1`은 "1일이면서 월요일"이 아니라 "1일**이거나** 월요일"이다.

## 오래된 백업 정리

백업은 쌓이기만 하면 결국 디스크를 채운다. 수업 때 만든 스크립트에는 "15일 지난 백업을 정리했습니다"라는 메시지만 있고 실제로 지우는 명령이 없었다. 다음 줄을 넣어야 메시지대로 동작한다.

```bash
find /BACKUP/httpd_total -mindepth 1 -maxdepth 1 -type d -mtime +15 -exec rm -rf {} +
```

`-mindepth 1`이 없으면 `/BACKUP/httpd_total` 폴더 자체가 지워질 수 있다.

## 시간 동기화

여러 서버를 하나처럼 묶은 **클러스터**에서는 시계가 맞아야 한다. 시각이 다르면 인증이 실패하거나 데이터의 앞뒤가 뒤바뀐다. 일부러 날짜를 틀어 놓고 되돌려 봤다.

```bash
date -s 2023-09-03          # 일부러 3년 전으로
date
# Sun Sep  3 12:00:04 AM KST 2023

chronyc sources -v          # 어느 시간 서버와 맞추는지
chronyc -a makestep         # 즉시 맞추기
# 200 OK
date
# Thu Oct 22 12:03:31 PM KST 2026
timedatectl status          # 시간대와 동기화 상태
```

평소에 `chronyd`는 시계를 조금씩 빠르거나 느리게 해서 맞춘다. 갑자기 건너뛰면 같은 시각이 두 번 생기거나 cron 작업이 빠질 수 있어서다. 차이가 아주 클 때만 `makestep`으로 한 번에 맞춘다.
