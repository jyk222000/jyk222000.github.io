---
title: "[Docker 2] 컨테이너 명령어와 문제 해결"
date: 2026-12-02 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, lifecycle, logs, exec, exit-code]
description: "생명주기와 주요 명령, 종료 코드와 로그로 원인을 찾는 방법"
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

### 이름과 호스트명은 다르다

```bash
docker run -d --name phpserver -h phpserver -p 8004:80 phpserver:1.0
curl localhost:8004
# Container Name : phpserver
```

`--name`은 도커가 부르는 이름이고 `-h`는 컨테이너 안에서 보는 호스트명이다. `-h`를 생략하면 컨테이너 ID가 호스트명이 되어 `Container Name : 104634dc34e8`처럼 나온다. 이름을 정하지 않으면 `naughty_noether` 같은 이름이 무작위로 붙는데, 나중에 로그를 볼 때 찾기 어려우니 항상 정해 주는 편이 좋다.

### 포트를 헷갈리지 않기

`-p 8006:8000`으로 띄운 앱에 `curl localhost:8000`을 했더니 연결되지 않았다. **앞이 호스트, 뒤가 컨테이너**다. 밖에서는 8006으로 접속해야 한다. 앱이 `Server is running on port 8000`이라고 출력하는 것은 컨테이너 안에서의 포트일 뿐이다.

```bash
docker port mynode2
# 8000/tcp -> 0.0.0.0:8006
```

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

### 필요한 값만 꺼내기

`inspect`는 수백 줄을 출력한다. `--format`으로 원하는 값만 뽑는다.

```bash
docker inspect -f '{{.State.Status}} (exit {{.State.ExitCode}})' myweb
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' myweb
docker inspect -f '{{.HostConfig.Binds}}' ubuntu_volume1
```

같은 `inspect`라도 이미지와 컨테이너의 내용은 다르다. 이미지는 정적이라 네트워크 정보가 없고, 컨테이너에는 실행하면서 받은 IP와 마운트 정보가 있다.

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

### 자주 만난 오류 메시지

| 메시지 | 원인과 해결 |
| --- | --- |
| `The container name "/x" is already in use` | 멈춘 컨테이너가 이름을 쥐고 있다. `docker rm x` |
| `port is already allocated` | 다른 컨테이너가 호스트 포트를 쓰는 중. 앞 번호를 바꾼다 |
| `invalid reference format` | 옵션 하나를 빠뜨려 경로가 이미지 이름으로 해석됨. 주로 `-v` 누락 |
| `exec: nignx: not found` | 실행할 명령의 오타 |
| `invalid container name` | 이름에 `:`를 쓸 수 없다. `myweb:8.0`이 아니라 `myweb8` |

`port is already allocated`로 실패한 컨테이너도 `Created` 상태로 **남아 있다.** 다시 실행하면 이번에는 이름이 겹친다는 오류가 나오므로 먼저 지워야 한다.

## 실행 중인 컨테이너의 파일 고치기

```bash
docker cp runapp.js noderun:/app/runapp.js
docker restart noderun
```

파일만 바꾸면 로그 문구가 그대로였다. 이미 메모리에 올라간 Node.js 프로세스는 옛 코드를 실행하고 있어서 재시작해야 반영된다. 이 방법은 임시 확인용이다. 컨테이너를 새로 만들면 수정이 사라지므로 결국 이미지를 다시 만들어야 한다.

## 정리하기

```bash
docker container prune          # 종료된 컨테이너 모두 삭제
docker image prune              # 이름 없는 이미지 삭제
docker rm $(docker ps -aq --filter status=exited)   # 같은 일을 직접 할 때
```

이미지를 지우려면 그 이미지를 쓰는 컨테이너를 먼저 지워야 한다. 중지만 해서는 안 된다.

## 화면으로 보는 도구

명령어가 익숙해진 뒤에는 화면으로 보는 도구도 써 봤다.

**Portainer**는 컨테이너, 이미지, 볼륨을 웹에서 관리한다.

```bash
docker volume create portainer_data
docker run -d --name portainer -p 9000:9000 --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data portainer/portainer-ce
docker logs portainer        # 처음 설정할 때 필요한 토큰이 여기에 나온다
```

**cAdvisor**는 컨테이너별 CPU, 메모리, 네트워크 사용량을 그래프로 보여 준다. 나중에 Prometheus가 이 수치를 가져가게 만들 수 있다.

> `/var/run/docker.sock`은 도커 엔진에 명령을 보내는 통로다. 이것을 연결한 컨테이너는 호스트의 모든 컨테이너를 만들고 지울 수 있으니 사실상 root 권한이다. 믿을 수 있는 이미지에만 연결하고 화면은 외부에 공개하지 않는다.
{: .prompt-warning }
