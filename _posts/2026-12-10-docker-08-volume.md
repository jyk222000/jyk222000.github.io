---
title: "[Docker 8] 볼륨: 컨테이너가 사라져도 데이터는 남긴다"
date: 2026-12-10 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, volume, bind-mount, backup, sidecar]
description: "bind mount와 named volume, DB 데이터 보존 실험, 백업과 로그 수집"
render_with_liquid: false
---

## 왜 볼륨이 필요할까

컨테이너의 쓰기 레이어는 컨테이너와 수명이 같다. 지우면 함께 사라진다. 그런데 업데이트를 하려면 컨테이너를 지우고 새로 만들어야 한다. 그래서 **사라져도 되는 것과 남아야 하는 것을 분리**해야 한다. DB 데이터, 업로드한 파일, 로그가 남아야 하는 것들이다.

쓰기 레이어는 원본을 복사한 뒤 고치는 방식(copy-on-write)이라 큰 파일을 자주 수정하면 느리다. 볼륨은 이 과정을 거치지 않아 성능에도 유리하다.

## 볼륨

컨테이너를 지우면 안의 데이터도 사라진다. 남겨야 할 데이터는 밖에 둔다.

![bind mount, named volume, tmpfs가 호스트의 어디에 저장되는지 비교한 그림](/assets/img/posts/volume-types.svg){: w="800" h="290" }
_세 가지 저장 방식_

| | bind mount | named volume |
| --- | --- | --- |
| 사용법 | `-v /절대/경로:/data` | `-v 이름:/data` |
| 관리 | 내가 | 도커가 |
| 어울리는 곳 | 설정 파일, 개발 중인 소스 | DB 데이터 |

```bash
# 설정이나 소스는 bind mount. 수정하면 바로 반영된다. 읽기만 하면 :ro
docker run -d -p 8001:80 -v /home/kevin/myweb:/usr/share/nginx/html:ro nginx

# DB는 named volume
docker volume create mydb_data
docker run -d --name mydb -e MYSQL_ROOT_PASSWORD='<비밀번호>' \
  -v mydb_data:/var/lib/mysql mysql:8.0-debian
```

### 정말 데이터가 남을까

테이블을 만들고 컨테이너를 지운 뒤 같은 볼륨으로 다시 띄웠다.

| 다시 띄운 이미지 | 결과 |
| --- | --- |
| mysql:5.7 (같은 버전) | 유지 |
| mysql:8.0 | 유지. 데이터 파일이 자동으로 업그레이드됨 |
| mariadb:10.2 | 컨테이너가 바로 종료됨 |

볼륨은 데이터를 지켜 줄 뿐 호환성까지 보장하지는 않는다. 8.0으로 올린 데이터는 5.7로 되돌릴 수도 없으니, 버전을 올리기 전에는 백업이 먼저다.

### 볼륨 용량 제한하기

bind mount는 호스트의 디스크를 그대로 써서, 로그가 쌓이면 호스트 전체가 가득 찰 수 있다. 정해진 크기의 이미지 파일을 만들어 마운트하면 상한이 생긴다.

```bash
dd if=/dev/zero of=disk.img bs=1M count=512
mkfs.ext4 disk.img
sudo mount -o loop disk.img /home/kevin/myvolume
docker run -it -v /home/kevin/myvolume:/webapp ubuntu:24.04 df -h /webapp   # 488M
```

### bind mount 직접 해 보기

```bash
mkdir -p hello1 hello2 && echo test1 > hello1/test1.txt
docker run -it --name v1 \
  -v "$PWD/hello1":/hello1:ro \
  -v "$PWD/hello2":/hello2 ubuntu:24.04 bash

# 컨테이너 안에서
echo hi >> /hello2/test2.txt      # 성공. 호스트의 hello2에도 바로 생긴다
echo hi >> /hello1/test1.txt
# bash: /hello1/test1.txt: Read-only file system
mount | grep hello
# /dev/sda1 on /hello1 type ext4 (ro,relatime)
# /dev/sda1 on /hello2 type ext4 (rw,relatime)
```

`ro`는 컨테이너 쪽에만 적용된다. 호스트에서는 평소처럼 고칠 수 있다. 설정 파일처럼 컨테이너가 바꿀 이유가 없는 것은 모두 `ro`로 연결한다.

파일 하나만 연결할 수도 있다. 이때 `vi`로 고치면 반영되지 않을 때가 있다. 편집기가 새 파일을 만들어 바꿔치기하면 inode가 달라지는데, 마운트는 **예전 inode**를 가리키고 있기 때문이다. 폴더째 연결하면 이 문제를 피할 수 있다.

### 권한 문제

```bash
ls -ld volume_test
# drwxr-xr-x 5 dnsmasq root 4096 volume_test
ls volume_test/dockertest
# Permission denied
```

MySQL 컨테이너가 만든 폴더의 주인이 엉뚱하게 `dnsmasq`로 보인다. 컨테이너 안의 `mysql` 사용자 번호(999 등)가 호스트에서는 다른 계정의 번호이기 때문이다. Linux는 이름이 아니라 **번호**로 사용자를 구분한다. named volume을 쓰면 이런 문제를 신경 쓸 일이 줄어든다.

## 로그를 밖으로: 사이드카 패턴

로그 디렉터리를 공유하면 서버에 들어가지 않고도 로그를 볼 수 있다. 로그 수집만 담당하는 컨테이너를 옆에 붙이는 방식을 **사이드카**라고 한다.

```bash
docker run -d --name nginx_main -p 8001:80 \
  -v /home/kevin/nginx_logs:/var/log/nginx nginx:1.31.10

docker run -d --name log_sidecar \
  -v /home/kevin/nginx_logs:/var/log/nginx:ro ubuntu:24.04 \
  tail -F /var/log/nginx/access.log /var/log/nginx/error.log

docker logs -f log_sidecar
```

실습에서는 파일 이름을 `error/log`로 잘못 적었는데도 컨테이너는 `Up`이었다. `tail`이 나머지 한 파일은 잘 읽고 있었기 때문이다. 컨테이너가 떠 있다는 것과 **할 일을 하고 있다는 것**은 다르다.

이렇게 하면 개발자에게 서버 접속 권한을 주지 않고도 로그를 보여 줄 수 있다.

## 볼륨 백업과 복원

임시 컨테이너에 볼륨과 백업 폴더를 함께 붙여 `tar`로 묶는다.

```bash
# 백업
docker run --rm -v mydb_data:/data:ro -v "$PWD":/backup ubuntu:24.04 \
  tar -czf /backup/mydb.tar.gz -C /data .

# 복원
docker run --rm -v mydb_data:/data -v "$PWD":/backup ubuntu:24.04 \
  tar -xzf /backup/mydb.tar.gz -C /data
```

실행 중인 DB라면 컨테이너를 멈추고 하거나 `mysqldump`를 쓴다.

실습하다 만난 함정이 하나 있다.

```bash
docker run --rm -v mydata:/data ubuntu:24.04 rm -rf /data/*            # 지워지지 않는다
docker run --rm -v mydata:/data ubuntu:24.04 bash -c 'rm -rf /data/*'  # 지워진다
```

`*`는 셸이 풀어 준다. 첫 번째는 **호스트의 셸**이 자기 쪽 `/data/*`를 찾다가 없으니 글자 그대로 넘겨 버린다. 호스트에 정말 `/data`가 있다면 엉뚱한 이름이 넘어갈 수도 있다.

매일 백업하려면 이 명령을 스크립트로 만들어 cron에 등록하고, 비밀번호 없이 전송되도록 SSH 키를 준비한다. 과정은 [Linux 15편](/posts/linux-15-backup/)과 같다.

### bind mount 백업 자동화

매일 자정에 DB 폴더를 압축해 다른 서버로 보내는 스크립트다.

```bash
#!/bin/bash
set -euo pipefail
SRC_DIR=/home/kevin
SRC_NAME=volume_test
DEST=kevin@hostos02:/home/kevin/backup/
FILE=/tmp/${SRC_NAME}_$(date +%Y%m%d_%H%M%S).tar.gz

docker stop mysql-volume > /dev/null                # 쓰는 중에 복사하지 않도록
trap 'docker start mysql-volume > /dev/null' EXIT   # 실패해도 반드시 다시 켠다

tar -czf "$FILE" -C "$SRC_DIR" "$SRC_NAME"
scp -i /home/kevin/.ssh/id_ed25519 "$FILE" "$DEST"
rm -f "$FILE"
echo "$(date '+%F %T') 백업 성공: $(basename "$FILE")"
```
{: file="/home/kevin/backup.sh" }

```text
0 0 * * * /home/kevin/backup.sh >> /var/log/volume_backup.log 2>&1
```

일반 사용자로 실행하면 앞의 권한 문제 때문에 `Permission denied`가 난다. 그래서 `sudo crontab -e`로 root의 cron에 등록했다. root로 실행되므로 SSH 키의 경로를 직접 지정한 것도 필요한 부분이다. 수업에서는 DB를 켠 채로 묶었지만, 쓰는 중에 복사하면 파일이 어긋날 수 있어 멈췄다 켜도록 바꿨다. 멈출 수 없는 서비스라면 `mysqldump --single-transaction`을 쓴다.
