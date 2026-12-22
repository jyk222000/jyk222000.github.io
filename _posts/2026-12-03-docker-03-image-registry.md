---
title: "[Docker 3] 이미지 분석, 공유, 백업"
date: 2026-12-03 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, image, dockerhub, registry, save, export]
description: "이미지 안을 들여다보고, 저장소에 올리고, 파일로 백업하기"
render_with_liquid: false
---

## 이미지 안에는 무엇이 있을까

```bash
docker image history httpd:2.4
# CREATED BY                                      SIZE
# CMD ["httpd-foreground"]                        0B
# EXPOSE map[80/tcp:{}]                           0B
# COPY httpd-foreground /usr/local/bin/           20.5kB
# RUN /bin/sh -c set -eux; savedAptMark=...       34.9MB
# ENV HTTPD_VERSION=2.4.71                        0B
# WORKDIR /usr/local/apache2                      4.1kB
# # debian.sh --arch 'amd64' out/ 'trixie' ...    87.7MB
```

아래에서 위로 읽으면 이미지가 만들어진 순서가 보인다. Debian 위에 Apache를 설치하고 실행 스크립트를 복사했다. `RUN`과 `COPY`는 파일을 바꾸므로 크기가 있고, `CMD`와 `EXPOSE`는 설정만 남겨 0B다.

처음 쓰는 이미지라면 실행하기 전에 여기서 **포트와 시작 명령**을 확인한다.

```bash
docker image inspect -f '{{.Os}} {{.Config.ExposedPorts}} {{.Config.Cmd}}' httpd:2.4
# linux map[80/tcp:{}] [httpd-foreground]
docker image inspect -f '{{len .RootFS.Layers}}' httpd:2.4
# 6
```

### 태그와 다이제스트

`httpd:2.4` 같은 태그는 **옮겨 붙일 수 있는 이름표**다. 오늘 받은 `2.4`와 한 달 뒤의 `2.4`는 다른 이미지일 수 있다. `latest`도 "가장 최신"이라는 보장이 아니라 태그를 생략했을 때 붙는 기본 이름일 뿐이다. 항상 같은 이미지가 필요하면 내용으로 계산한 다이제스트(`httpd@sha256:...`)를 쓴다.

## 이미지 공유하기

```bash
docker login -u <도커허브ID>
docker image tag myweb:1.0 <도커허브ID>/myweb:1.0
docker push <도커허브ID>/myweb:1.0
```

`tag`는 복사가 아니라 별명이다. 이름의 앞부분이 곧 올릴 주소가 된다.

```text
httpd:2.4                          Docker Hub (docker.io/library/ 생략)
192.168.0.201:5000/httpd:2.4       사내 저장소
gcr.io/sample/httpd:2.4            Google
```

> `docker login`을 하면 인증 정보가 `~/.docker/config.json`에 base64로 저장된다. base64는 암호화가 아니라 누구나 되돌릴 수 있는 인코딩이다. 비밀번호 대신 **액세스 토큰**을 발급해 쓰고, 필요하면 credential helper를 설정한다.
{: .prompt-warning }

```bash
cat ~/.access_token | docker login -u <도커허브ID> --password-stdin
```

### push와 pull에서 보이는 레이어

```text
# 서버 1에서 올릴 때
40748add9f4f: Mounted from library/nginx      ← nginx 레이어는 이미 저장소에 있어 재사용
fd449eb48740: Pushed                          ← 내가 추가한 레이어만 업로드

# 서버 2에서 받을 때
44136fa355b3: Already exists                  ← 이미 가진 레이어는 건너뜀
```

241MB짜리 이미지를 올려도 실제로 전송되는 것은 내가 추가한 몇 MB뿐이다. 자주 바뀌는 파일을 Dockerfile 아래쪽에 두라고 하는 이유가 여기에 있다.

## 사내 저장소 만들기

모든 서버가 Docker Hub에 접속할 수 있는 것은 아니다. 작은 저장소는 컨테이너 하나로 만들 수 있다.

```bash
docker run -d --name registry -p 5000:5000 --restart=always \
  -v registry_data:/var/lib/registry registry:2

docker image tag myweb:8.0 hostos01:5000/myweb:8.0
docker push hostos01:5000/myweb:8.0
curl http://hostos01:5000/v2/_catalog
# {"repositories":["myweb"]}
```

도커는 기본적으로 HTTPS 저장소만 믿는다. 실습처럼 HTTP로 쓰려면 각 서버의 `/etc/docker/daemon.json`에 등록하고 도커를 재시작해야 한다.

```json
{ "insecure-registries": ["hostos01:5000"] }
```
{: file="/etc/docker/daemon.json" }

이 설정은 암호화 없이 통신한다는 뜻이라 내부 실습에만 쓴다. 운영에서는 인증서와 사용자 권한, 취약점 검사까지 제공하는 **Harbor**를 별도 서버에 구축한다.

## 백업: save와 export의 차이

| | `save` / `load` | `export` / `import` |
| --- | --- | --- |
| 대상 | 이미지 | 컨테이너의 파일 |
| 레이어 | 유지 | 하나로 합쳐짐 |
| CMD, ENV 등 설정 | 유지 | **사라짐** |

`export`한 파일을 다른 서버에서 `import`해 실행하니 `no command specified` 오류가 났다. 실행할 명령 정보가 빠졌기 때문이다. 가져올 때 지정하면 해결된다.

```bash
docker import --change 'CMD ["node", "/app/runapp.js"]' runnode.tar noderun:1.2
```

`docker commit`은 다르다. 원래 이미지의 CMD를 물려받으므로 바로 실행할 수 있다. 다만 무엇을 바꿨는지 기록이 남지 않아서, 재현하려면 [Dockerfile](/posts/docker-09-dockerfile/)로 만드는 것이 좋다.

### save로 옮기기

```bash
docker image save phpserver:1.0 | gzip > phpserver1.tar.gz
scp phpserver1.tar.gz kevin@hostos02:/BACKUP/image-backup/

# 서버 2에서
docker image load < phpserver1.tar.gz
# Loaded image: phpserver:1.0
```

압축 방식을 비교해 보니 tar 143MB, bzip2 142MB, gzip 141MB로 거의 차이가 없었다. 레이어가 **이미 압축된 상태**로 들어 있기 때문이다. `/etc`를 묶었을 때 28MB가 5.8MB로 줄었던 것과 대조적이다. 이미 압축된 파일은 다시 압축해도 줄지 않는다.
