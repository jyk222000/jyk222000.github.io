---
title: "[Linux 15] 백업 자동화: tar에서 Slack 알림까지"
date: 2026-10-29 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, backup, tar, gpg, slack]
description: "tar로 묶고, 원격으로 보내고, 암호화하고, 결과를 Slack으로 받기"
render_with_liquid: false
---

## 백업의 목적은 복구

- **복원(restore)**: 백업해 둔 시점으로 되돌리기
- **복구(recovery)**: 복원한 뒤 장애 직전까지의 변경분을 다시 적용하기

데이터베이스는 보통 복원만으로 끝나지 않고 복구까지 해야 한다.

![정상 가동 시간 MTTF와 복구 시간 MTTR, 둘을 합친 MTBF](/assets/img/posts/mtbf.svg){: w="800" h="210" }
_고장을 막는 것만큼 빨리 복구하는 것도 신뢰도를 높인다_

백업은 같은 서버가 아니라 다른 서버, 가능하면 멀리 떨어진 곳에 둬야 재해에도 업무를 이어갈 수 있다(BCP, 업무 연속성 계획).

### 백업 저장소의 종류

| | 디스크 | 테이프 |
| --- | --- | --- |
| 접근 | 원하는 위치로 바로 | 처음부터 순서대로 |
| 속도 | 빠름 | 느림 |
| 용도 | 자주 꺼내는 백업 | 장기 보관 |

클라우드에서는 S3 Glacier가 테이프의 역할을 한다. 아주 싸지만 꺼내는 데 시간이 걸린다. 백업 전략의 기본은 **3-2-1**이다. 사본 3개를, 서로 다른 매체 2종류에, 1개는 다른 장소에 둔다.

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

알아 두면 좋은 점이 몇 가지 있다.

- 묶을 때 나오는 `Removing leading '/' from member names`는 오류가 아니다. 풀 때 원래 위치를 덮어쓰지 않도록 맨 앞의 `/`를 떼어 상대 경로로 저장한다는 안내다. 따라서 `/etc`를 묶은 파일은 **풀고 있는 현재 디렉터리 아래에** `etc`로 풀린다.
- 다른 곳에 풀려면 `-C`를 쓴다. `tar -xzvf etc.tar.gz -C /tmp/restore`
- 압축하지 않은 `.tar`에는 `-r`로 파일을 추가하거나 `-u`로 새로 바뀐 파일만 추가할 수 있다. 압축한 뒤에는 할 수 없다.
- 파일 하나만 꺼내려면 이름을 적는다. `tar -xzvf etc.tar.gz etc/hosts`

## 로그 백업을 server3으로

```bash
tar -czf s1-log-$(date +%F).tar.gz /var/log
scp s1-log-$(date +%F).tar.gz server3:/BACKUP/server1/LOG
ssh root@server3 ls -lh /BACKUP/server1/LOG      # 접속하지 않고 확인만
```

`ssh 서버 명령`은 그 명령만 실행하고 돌아온다. 전송 확인이나 원격 작업을 스크립트로 만들 때 핵심이 되는 방법이다.

원본을 지우기 전에는 크기가 아니라 **체크섬**을 비교한다. 크기가 같아도 내용이 다를 수 있다.

```bash
f=s1-log-$(date +%F).tar.gz
local_sum=$(sha256sum "$f" | awk '{print $1}')
remote_sum=$(ssh server3 sha256sum "/BACKUP/server1/LOG/$f" | awk '{print $1}')
[ "$local_sum" = "$remote_sum" ] && rm -f "$f" || echo "전송 실패: 원본을 지우지 않음"
```

## 입력을 받는 원격 백업 스크립트

```bash
#!/bin/bash
read -rp 'backup admin : ' admin
read -rp 'server       : ' server
read -rp 'target path  : ' target
read -rp 'backup name  : ' name
file="s1-${name}-$(date +%F).tar.gz"

set -o pipefail
if tar -czf - "$target" | ssh "$admin@$server" "cat > /BACKUP/$file"; then
  echo "$name backup completed: $file" | mail -s "$name backup" "$admin"
else
  echo "$name backup FAILED" | mail -s "[FAIL] $name backup" "$admin"
fi
```
{: file="remote-backup.sh" }

파이프로 이어진 명령은 기본적으로 **마지막 명령의 성공 여부**만 본다. `set -o pipefail`이 없으면 앞의 `tar`가 실패해도 성공 메일이 나간다.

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

실행 결과는 이렇게 확인했다.

```bash
tail -f /var/log/cron
# Oct 29 11:22:01 server1 CROND[122397]: (root) CMD (/root/bin/mariadb_backup.sh ...)
ssh server3 ls -l /BACKUP/server1/DB_BACKUP
```

## 암호화해서 보관하기

백업 파일에는 운영 데이터가 전부 들어 있다. 다른 서버로 보내기 전에 GPG로 암호화하는 실습도 했다. 흐름은 **압축 → 암호화 → 전송 → 확인 → 로컬 삭제 → 알림**이다.

```bash
# 암호화 (공개키 방식: 스크립트에 비밀번호를 적지 않아도 된다)
tar -czf - /etc/httpd | gpg --encrypt --recipient backup@example.com > httpd.tar.gz.gpg

# 복호화 (개인키가 있는 곳에서만 가능)
gpg --decrypt httpd.tar.gz.gpg | tar -xzf - -C /tmp/restore
```

개인키를 백업과 같은 서버에 두면 암호화한 의미가 없다. 그렇다고 개인키를 잃어버리면 백업을 영영 열 수 없으니 키도 따로 안전하게 보관한다.

## 복원까지 해 봐야 백업이다

백업이 매일 성공했다는 알림을 받아도, 실제로 풀리지 않으면 소용이 없다. 정기적으로 다른 서버에 풀어 보고 서비스가 뜨는지 확인한다. 그때 걸린 시간이 실제 장애에서 필요한 복구 시간이다.
