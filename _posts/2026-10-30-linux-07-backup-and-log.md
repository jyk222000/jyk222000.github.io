---
title: "[Linux 7] 백업 자동화와 로그 분석"
date: 2026-10-30 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, backup, tar, log, rsyslog, awk]
description: "tar와 cron, Slack으로 백업을 자동화하고, 로그를 모아 분석하고 대응하기"
render_with_liquid: false
---

## 백업의 목적은 복구

- **복원(restore)**: 백업해 둔 시점으로 되돌리기
- **복구(recovery)**: 복원한 뒤 장애 직전까지의 변경분을 다시 적용하기

데이터베이스는 보통 복원만으로 끝나지 않고 복구까지 해야 한다.

![정상 가동 시간 MTTF와 복구 시간 MTTR, 둘을 합친 MTBF](/assets/img/posts/mtbf.svg){: w="800" h="210" }
_고장을 막는 것만큼 빨리 복구하는 것도 신뢰도를 높인다_

백업은 같은 서버가 아니라 다른 서버, 가능하면 멀리 떨어진 곳에 둬야 재해에도 업무를 이어갈 수 있다(BCP, 업무 연속성 계획).

## tar

`tar`는 묶고 `gzip`·`bzip2`는 압축한다.

| 동작 | gzip (`.tar.gz`) | bzip2 (`.tar.bz2`) |
| --- | --- | --- |
| 만들기 | `tar -czvf` | `tar -cjvf` |
| 내용 보기 | `tar -tzvf` | `tar -tjvf` |
| 풀기 | `tar -xzvf` | `tar -xjvf` |

`/etc`를 묶어 비교하니 묶기만 했을 때 28MB, gzip 5.8MB, bzip2 4.8MB였다. bzip2가 더 작지만 느려서, 자주 열어 볼 일이 없는 보관용에 어울린다.

```bash
# 큰 파일은 나눠서 저장하고, 합치면서 풀기
tar -czf - /var/log | split -b 50m - varlog.tar.gz.
cat varlog.tar.gz.* | tar -xzf -

# 로컬에 파일을 남기지 않고 바로 원격 서버로
tar -czf - /etc | ssh root@server2 "cat > /BACKUP/etc-$(date +%F).tar.gz"
```

## DB 백업 자동화 + Slack 알림

```bash
#!/bin/bash
source /root/.backup.env          # SLACK_WEBHOOK_URL은 별도 파일(권한 600)에 보관
FILE=/tmp/mariadb_$(date +%F).sql.gz

set -o pipefail
if mysqldump --all-databases --single-transaction | gzip > "$FILE" \
   && scp "$FILE" server3:/BACKUP/server1/DB_BACKUP/; then
  MSG="DB 백업 완료: $(basename "$FILE")"
  rm -f "$FILE"
else
  MSG="DB 백업 실패: $(hostname)"
fi

curl -s -X POST -H 'Content-type: application/json' \
  --data "{\"text\":\"$MSG\"}" "$SLACK_WEBHOOK_URL"
```
{: file="/root/bin/mariadb_backup.sh" }

실습에서는 `/var/lib/mysql`을 그대로 `tar`로 묶었다. 하지만 DB가 실행 중일 때 데이터 파일을 복사하면 내용이 어긋날 수 있어, 여기서는 `mysqldump`로 바꿔 적었다. 파일째 복사하려면 DB를 멈추거나 `mariabackup` 같은 전용 도구를 쓴다.

Slack 웹훅 주소는 비밀번호와 같다. 스크립트에 직접 적거나 Git에 올리지 않는다.

백업한 뒤에는 이런 것까지 챙겨야 한다.

- 실제로 복원되는지 정기적으로 검증
- 실패했을 때 알림
- 암호화와 접근 통제
- 보관 기간 정책

## 로그 보기

로그는 `/var/log`에 모이고, `rsyslogd`가 수집하며, `logrotate`가 오래된 것을 정리한다.

| 파일 | 내용 |
| --- | --- |
| `/var/log/messages` | 시스템 전반 |
| `/var/log/secure` | 로그인·인증 |
| `/var/log/cron` | cron 실행 기록 |
| `/var/log/httpd/access_log` | 웹 접근 기록 |

로그가 해결책을 알려 주지는 않는다. **수집 → 정제 → 저장 → 분석**을 거쳐 판단하는 것은 사람의 몫이다. 이상 징후를 봤다면 일시적인지 지속되는지부터 구분한다.

```bash
# 로그인 실패만 실시간으로
tail -f /var/log/secure | grep --line-buffered "Failed"

# IP별 접속 횟수 상위 10개
awk '{print $1}' /var/log/httpd/access_log | sort | uniq -c | sort -nr | head
```

`--line-buffered`가 없으면 `grep`이 출력을 모았다가 한꺼번에 내보내 실시간으로 보이지 않는다.

## 로그인 실패가 많은 IP 차단

실패 횟수를 세어 기준을 넘으면 방화벽에서 막는 스크립트를 만들었다.

```bash
#!/bin/bash
LIMIT=10
ALLOW="192.168.56.1"          # 관리자 PC는 제외

grep "Failed password" /var/log/secure \
 | grep -oE 'from [0-9.]+' | awk '{print $2}' | sort | uniq -c \
 | while read -r count ip; do
     if [ "$count" -ge "$LIMIT" ] && [ "$ip" != "$ALLOW" ]; then
       firewall-cmd --permanent --add-rich-rule="rule family='ipv4' source address='$ip' reject"
     fi
   done
firewall-cmd --reload
```
{: file="block-ip.sh" }

처음에는 예외 목록 없이 돌렸다가 **내 PC가 차단되어** SSH 접속이 끊겼다. 자동 차단에는 관리자용 예외와 해제 방법을 먼저 준비해야 한다. 실무에서는 같은 일을 하는 `fail2ban`을 많이 쓴다.

## 로그를 다른 서버에 모으기

서버가 죽으면 그 안의 로그도 볼 수 없다. 그래서 로그는 발생하는 즉시 다른 서버로 보낸다.

![server1과 server3의 로그를 server2로 모으는 구성](/assets/img/posts/rsyslog-central.svg){: w="800" h="240" }
_rsyslog 중앙 로그 서버_

```text
# 보내는 쪽: @는 UDP, @@는 TCP
*.*  @192.168.56.102:514

# 받는 쪽
module(load="imudp")
input(type="imudp" port="514")
```
{: file="/etc/rsyslog.conf" }

양쪽 모두 `systemctl restart rsyslog`를 하고, 받는 쪽 방화벽에서 514 포트를 연다. server1에서 일부러 로그인에 실패하자 server2의 로그에도 같은 줄이 나타났다. AWS에서는 CloudWatch Logs가 비슷한 역할을 한다.
