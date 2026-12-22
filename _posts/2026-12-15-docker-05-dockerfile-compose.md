---
title: "[Docker 5] Dockerfile 경량화와 보안, Docker Compose"
date: 2026-12-15 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, dockerfile, multi-stage, trivy, compose]
description: "작고 안전한 이미지를 만드는 방법과 여러 컨테이너를 Compose로 한 번에 띄우기"
render_with_liquid: false
---

## Dockerfile 명령

| 명령 | 역할 |
| --- | --- |
| `FROM` | 베이스 이미지 |
| `RUN` | **빌드할 때** 실행. 패키지 설치 등 |
| `COPY` | 파일 복사. 단순 복사는 항상 이것 |
| `ADD` | 복사 + 로컬 tar 자동 해제, URL 다운로드 |
| `WORKDIR` | 작업 디렉터리 |
| `ENV` / `ARG` | 실행 환경 변수 / 빌드할 때만 쓰는 변수 |
| `USER` | 실행 사용자 |
| `EXPOSE` | 사용하는 포트를 **문서로** 남김 |
| `CMD` | 기본 실행 명령. `docker run` 뒤에 적으면 바뀜 |
| `ENTRYPOINT` | 고정된 실행 명령. 뒤에 적은 값은 인자가 됨 |

처음에는 `EXPOSE`가 포트를 여는 명령인 줄 알았는데 아니다. 포트를 공개하는 것은 `-p`이고, `EXPOSE`가 없어도 `-p`는 동작한다.

`CMD`와 `ENTRYPOINT`는 각각 마지막 하나만 적용된다. 함께 쓰면 `CMD`가 `ENTRYPOINT`의 기본 인자가 된다.

```dockerfile
FROM ubuntu:24.04
RUN apt-get update \
 && apt-get install -y --no-install-recommends nginx \
 && rm -rf /var/lib/apt/lists/*
COPY index.html /var/www/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
{: file="Dockerfile" }

```bash
docker build -t myweb:4.0 .                      # 마지막 점(.)은 빌드 컨텍스트
docker build -t myweb:4.0 -f dockerfile_myweb .  # 파일 이름이 다를 때
docker build --no-cache -t myweb:4.0 .           # 캐시 없이
```

`daemon off;`가 필요한 이유는 PID 1이 끝나면 컨테이너도 끝나기 때문이다. nginx가 백그라운드로 가 버리면 컨테이너는 바로 종료된다.

### 실습에서 막혔던 곳

| 증상 | 원인 |
| --- | --- |
| `exec: nignx: not found` | CMD 오타 |
| 내 페이지 대신 nginx 기본 화면 | Ubuntu 패키지의 문서 경로는 `/var/www/html`. 공식 nginx 이미지는 `/usr/share/nginx/html` |
| `php5 has no installation candidate` | Ubuntu 24.04에는 php5가 없음 |
| `requires 1 argument` | `docker build` 끝의 `.`을 빠뜨림 |

## 이미지를 작게

작은 이미지는 받는 시간이 짧고, 들어 있는 프로그램이 적어 취약점도 줄어든다.

![Ubuntu 345MB, Debian 322MB, Alpine 24.9MB 이미지 크기 비교](/assets/img/posts/image-size.svg){: w="800" h="250" }
_베이스 이미지를 바꾸는 효과가 가장 크다_

1. `alpine`이나 `slim` 베이스를 쓴다. 단, Alpine은 C 라이브러리가 달라(musl) 일부 프로그램이 동작하지 않을 수 있다.
2. 설치와 정리를 **같은 `RUN`**에 쓴다. 다음 `RUN`에서 지워도 이전 레이어에 남아 크기가 줄지 않는다.
3. `.dockerignore`로 `.git`, `node_modules`, `.env`를 제외한다.
4. 멀티 스테이지 빌드를 쓴다.

### 멀티 스테이지 빌드

![빌드용 이미지에서 만든 실행 파일만 최종 이미지로 복사하는 구조](/assets/img/posts/multi-stage.svg){: w="800" h="220" }
_컴파일러는 버리고 결과물만 가져간다_

```dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY gostart.go .
RUN CGO_ENABLED=0 go build -o /gostart gostart.go

FROM scratch
COPY --from=builder /gostart /gostart
EXPOSE 9090
CMD ["/gostart"]
```

Go로 만든 작은 웹 앱의 최종 이미지가 9.81MB였다. 레이어별로 낭비된 공간은 `dive`로 확인할 수 있다.

## 이미지를 안전하게

```dockerfile
RUN useradd -r -u 1001 webuser
USER webuser
EXPOSE 8080
```

root가 아닌 사용자로 실행하면 침해가 생겼을 때 피해를 줄일 수 있다. 일반 사용자는 1024 미만의 포트를 쓰기 어려우므로 8080 같은 포트를 쓴다.

취약점은 **Trivy**로 검사했다.

```bash
trivy image --severity HIGH,CRITICAL myweb:5.0-sec
```

처음에는 glibc 관련 HIGH 취약점이 2건 나왔다. 이미 수정 버전이 나와 있어서 `RUN`에 `apt-get upgrade -y`를 추가하고 다시 빌드하니 0건이 되었다. 새 취약점은 계속 발견되므로 한 번으로 끝내지 않고 CI에서 매번 검사하는 것이 좋다.

이미지에 비밀번호를 넣지 않는 것도 중요하다. `ENV`나 `ARG`로 넣은 값은 `docker history`와 `inspect`로 볼 수 있다.

## Docker Compose

컨테이너가 두세 개만 되어도 `docker run`을 순서대로 치기 번거롭다. Compose는 전체 구성을 YAML 파일 하나에 적는다.

```yaml
services:
  mydb:
    image: mysql:8.0-debian
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - mydb_data:/var/lib/mysql
    networks: [backend-net]
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 10

  myweb:
    image: wordpress:latest
    restart: always
    depends_on:
      mydb:
        condition: service_healthy
    ports: ["8888:80"]
    environment:
      WORDPRESS_DB_HOST: mydb:3306
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
    volumes:
      - myweb_data:/var/www/html
    networks: [frontend-net, backend-net]

networks:
  frontend-net:
  backend-net:

volumes:
  mydb_data:
  myweb_data:
```
{: file="docker-compose.yaml" }

비밀번호는 같은 폴더의 `.env`에 두고 Git에는 올리지 않는다.

```bash
docker compose up -d       # 네트워크, 볼륨, 컨테이너를 한 번에
docker compose ps
docker compose logs -f
docker compose down        # 컨테이너와 네트워크 삭제. 볼륨은 유지 (-v를 붙이면 볼륨도 삭제)
```

서비스 이름이 곧 호스트명이라 `mydb:3306`으로 바로 연결된다.

3-tier 실습에서는 백엔드가 `unable to reconnect to mongodb`를 남기고 한 번 재시작했다. DB가 준비되기 전에 먼저 뜬 것이다. `depends_on`만 쓰면 **시작 순서**만 맞추고 준비될 때까지 기다리지는 않는다. 그래서 위 예시에는 `healthcheck`와 `condition: service_healthy`를 넣었다.

Compose는 서버 한 대에서 쓰는 도구다. 여러 서버에 배포하려면 [Swarm](/posts/docker-06-swarm/)이나 쿠버네티스가 필요하다.
