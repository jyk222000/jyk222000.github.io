---
title: "[Docker 2] 이미지와 컨테이너 명령어, 문제 해결"
date: 2026-12-04 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, dockerhub, logs, commit, export]
description: "컨테이너 생명주기와 주요 명령, 종료 코드로 원인 찾기, 이미지 공유와 백업"
render_with_liquid: false
---

## 컨테이너 생명주기

![이미지에서 Created, Running, Paused, Exited 상태로 바뀌는 흐름](/assets/img/posts/container-lifecycle.svg){: w="800" h="250" }
_run은 create와 start를 한 번에 한다_

- `stop`: SIGTERM을 보내고 10초 안에 끝나지 않으면 SIGKILL
- `kill`: 바로 SIGKILL
- `pause`: 신호를 보내지 않고 얼려 둔다. 메모리가 유지되어 `unpause`하면 이어서 실행

## 자주 쓴 run 옵션

```bash
docker run -d --name myweb -p 8001:80 --restart unless-stopped nginx:1.31.10
```

| 옵션 | 의미 |
| --- | --- |
| `-d` | 백그라운드 실행 |
| `-it` | 터미널로 대화하듯 사용 |
| `-p 8001:80` | 호스트 8001 → 컨테이너 80 |
| `-P` | 호스트 포트 자동 할당 (32768부터) |
| `-e`, `--env-file` | 환경 변수, 많으면 파일로 |
| `--rm` | 종료하면 자동 삭제 |
| `--restart` | 재시작 정책 |

## 들여다보기

```bash
docker ps -a                          # 종료된 것까지
docker logs -f --tail 100 myweb       # PID 1의 표준 출력
docker exec -it myweb bash            # 안에서 명령 실행 (alpine은 sh)
docker inspect --format '{{.State.Status}}' myweb
docker stats                          # CPU·메모리 사용량
docker diff myweb                     # 바뀐 파일 (A 추가, C 변경, D 삭제)
```

`exec`와 `attach`는 다르다. `exec`는 새 프로세스를 만들지만 `attach`는 PID 1에 직접 붙는다. `attach` 상태에서 `Ctrl+C`를 누르면 컨테이너가 꺼질 수 있어 작업에는 `exec`를 쓴다. 컨테이너를 끄지 않고 빠져나오려면 `Ctrl+P`, `Ctrl+Q`를 누른다.

## 컨테이너가 바로 죽는다면

**종료 코드 → 로그** 순서로 본다.

| 코드 | 의미 |
| --- | --- |
| 0 | 할 일을 마치고 정상 종료 |
| 1 | 애플리케이션 오류 |
| 127 | 실행할 명령을 찾지 못함 |
| 137 | SIGKILL (128+9). `kill` 또는 메모리 초과 |
| 143 | SIGTERM (128+15)으로 종료 |

MySQL을 비밀번호 없이 실행했더니 `Exited (1)`로 바로 꺼졌다.

```bash
docker logs mydb
# [ERROR] [Entrypoint]: Database is uninitialized and password option is not specified
#     You need to specify one of the following as an environment variable:
#     - MYSQL_ROOT_PASSWORD ...
```

로그에 답이 그대로 나와 있었다. `-e MYSQL_ROOT_PASSWORD=...`를 주니 정상으로 떴다.

### 왜 docker run을 죽여도 컨테이너는 살아 있을까

컨테이너에 접속한 채로 호스트에서 `docker run` 프로세스를 `kill -9` 했더니 접속만 끊기고 컨테이너는 계속 `Up`이었다. `docker run`은 명령을 전달하는 **클라이언트**일 뿐이고, 실제 컨테이너는 containerd 쪽에서 관리되는 별개의 프로세스이기 때문이다. 컨테이너를 끄려면 `docker stop`이나 `docker kill`을 써야 한다.

## 실행 중인 컨테이너의 파일 고치기

```bash
docker cp runapp.js noderun:/app/runapp.js
docker restart noderun
```

파일만 바꾸면 로그 문구가 그대로였다. 이미 메모리에 올라간 Node.js 프로세스는 옛 코드를 실행하고 있어서 재시작해야 반영된다. 이 방법은 임시 확인용이다. 컨테이너를 새로 만들면 수정이 사라지므로 결국 이미지를 다시 만들어야 한다.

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

`docker commit`은 다르다. 원래 이미지의 CMD를 물려받으므로 바로 실행할 수 있다. 다만 무엇을 바꿨는지 기록이 남지 않아서, 재현하려면 [Dockerfile](/posts/docker-05-dockerfile-compose/)로 만드는 것이 좋다.

## 정리하기

```bash
docker container prune          # 종료된 컨테이너 모두 삭제
docker image prune              # 이름 없는 이미지 삭제
docker rm $(docker ps -aq --filter status=exited)   # 같은 일을 직접 할 때
```

이미지를 지우려면 그 이미지를 쓰는 컨테이너를 먼저 지워야 한다. 중지만 해서는 안 된다.
