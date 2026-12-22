---
title: "[Docker 4] 자원 제한과 볼륨"
date: 2026-12-10 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, cgroup, memory, volume, backup]
description: "CPU·메모리·디스크 제한을 부하로 확인하고, 볼륨으로 데이터를 지키는 방법"
render_with_liquid: false
---

## 왜 자원을 제한해야 할까

제한이 없으면 컨테이너 하나가 호스트의 자원을 모두 쓸 수 있다. 메모리 누수나 과도한 요청이 옆 서비스까지 멈추게 만든다. 적정값은 감으로 정하지 않고 부하 테스트와 모니터링으로 찾는다.

### CPU

| 옵션 | 의미 |
| --- | --- |
| `--cpus=0.5` | **상한**. 코어 0.5개까지만 |
| `--cpu-shares=512` | **경쟁할 때의 비중**. 기본값 1024 |
| `--cpuset-cpus=0,3` | 사용할 코어 지정 |

`--cpu-shares`는 헷갈리기 쉽다. 512를 줬다고 절반만 쓰는 것이 아니다. CPU가 남으면 100%도 쓰고, 1024짜리와 같은 코어를 두고 경쟁할 때만 1:2로 나뉜다.

```bash
docker run -d --name batch-job --cpu-shares=256 --cpus=1.0 alpine sh -c 'while :; do :; done'
docker stats --no-stream batch-job     # 약 100%

docker update --cpus=0.25 batch-job    # 실행 중에도 변경 가능
docker stats --no-stream batch-job     # 약 24%
```

### 메모리

```bash
docker run -d --memory=512m --memory-swap=1g nginx      # RAM 512MB + swap 512MB
docker run -d --memory=512m --memory-swap=512m nginx    # swap 사용 안 함
```

`--memory-swap`은 swap 크기가 아니라 **RAM과 swap을 합한 값**이다. 생략하면 메모리의 2배가 된다. `stress`로 확인한 결과는 이렇다.

| 요청한 메모리 | 200MB, swap 없음 | 200MB, swap 자동(총 400MB) |
| --- | --- | --- |
| 150MB | 성공 | 성공 |
| 190MB | 성공 | — |
| 250MB | **OOM으로 종료** | 성공 |
| 300MB | — | 성공 |
| 400MB | — | **OOM으로 종료** |

한도를 넘으면 커널이 SIGKILL(9)로 종료한다. 컨테이너가 137로 죽었다면 메모리를 의심한다.

### 디스크 속도

```bash
docker run -it --rm --device-write-bps /dev/sda:1mb ubuntu:14.04 \
  dd if=/dev/zero of=test.out bs=1M count=10 oflag=direct
# 10485760 bytes copied, 10.0 s, 1.0 MB/s     (제한이 없을 때는 200MB/s 이상)
```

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

매일 백업하려면 이 명령을 스크립트로 만들어 cron에 등록하고, 비밀번호 없이 전송되도록 SSH 키를 준비한다. 과정은 [Linux 7편](/posts/linux-07-backup-and-log/)과 같다.
