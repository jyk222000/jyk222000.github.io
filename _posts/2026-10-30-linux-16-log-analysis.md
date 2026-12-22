---
title: "[Linux 16] 로그 분석과 중앙 로그 서버"
date: 2026-10-30 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, log, awk, rsyslog, security]
description: "awk로 로그를 집계하고, 공격 IP를 차단하고, 로그를 한곳에 모으기"
render_with_liquid: false
---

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

### awk로 시간대 좁히기

특정 시간에 접속이 몰렸다면 그 구간만 잘라 IP별로 센다.

```bash
awk '$4 >= "[27/Oct/2026:10:52:00" && $4 <= "[27/Oct/2026:10:54:59"' \
  /var/log/httpd/access_log | awk '{print $1}' | sort | uniq -c | sort -nr
#      13 192.168.56.1
```

명령이 길어 보이지만 한 단계씩 나누면 단순하다.

| 단계 | 하는 일 |
| --- | --- |
| `awk '$4 >= ...'` | 4번째 칸(시각)이 범위 안인 줄만 |
| `awk '{print $1}'` | 1번째 칸(IP)만 |
| `sort` | 같은 IP끼리 모으기 |
| `uniq -c` | 연속된 같은 줄 세기 |
| `sort -nr` | 많은 순으로 |

`uniq`는 **붙어 있는** 중복만 세므로 앞의 `sort`를 빼면 결과가 틀린다. 또 시각을 글자로 비교하는 방식이라 **같은 날 안에서만** 정확하다. 날짜가 바뀌면 `31/Oct`가 `01/Nov`보다 크다고 판단한다.

## 로그인 성공·실패 집계

```bash
#!/bin/bash
LOG=/var/log/secure
count() { grep "$1" "$LOG" | grep -oE 'from [0-9.]+' | awk '{print $2}' | sort | uniq -c | sort -nr; }

echo "-- Success --"; count "Accepted"
echo "-- Failure --"; count "Failed password"
```
{: file="authN_report.sh" }

```text
-- Success --
      8 192.168.56.1
-- Failure --
     11 192.168.56.1
      1 192.168.56.103
```

한 필드의 위치에 의존하지 않고 `from` 뒤의 IP를 찾도록 했다. 없는 계정으로 시도하면 로그에 `invalid user`가 끼어들어 칸의 위치가 밀리기 때문이다.

실시간으로 보고 싶으면 `watch -n 1 authN_report.sh`를 쓴다.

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

### 잘못 차단했을 때 풀기

```bash
firewall-cmd --list-rich-rules
firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="192.168.56.1" reject'
firewall-cmd --reload
```

SSH가 막혔으니 VirtualBox 콘솔 창에서 직접 로그인해 풀어야 했다. 클라우드 서버라면 웹 콘솔 같은 다른 접속 경로를 미리 확인해 두는 것이 이와 같다.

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

### UDP와 TCP 중 무엇으로 보낼까

| | UDP (`@`) | TCP (`@@`) |
| --- | --- | --- |
| 연결 | 없음 | 있음 |
| 유실 | 생길 수 있음 | 다시 보냄 |
| 부담 | 작음 | 조금 큼 |

감사 로그처럼 하나라도 빠지면 안 되는 것은 TCP로 보낸다.

### 로그를 따로 모으면 보안에도 좋다

침입자는 흔적을 지우려고 로그부터 손댄다. 로그인 기록 파일은 바이너리라 편집기로 고치기는 어렵지만, 전용 도구로 자기 줄만 지울 수 있다. 로그가 이미 다른 서버로 넘어가 있으면 원본을 지워도 기록이 남는다.

## 더 큰 규모에서는

서버가 수십 대가 되면 파일로 모아 `grep`하기 어렵다. 이때는 수집기, 저장소, 화면을 조합한다. 예전에는 Logstash를 쓰는 **ELK**가 많았고, 컨테이너 환경에서는 가벼운 Fluentd나 Fluent Bit를 쓰는 **EFK** 조합이 널리 쓰인다. 구조는 rsyslog로 해 본 것과 같다. 각 서버가 보내고, 한곳에서 모아 찾는다.
