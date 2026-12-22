---
title: "[Docker 10] Docker Compose로 여러 컨테이너 묶기"
date: 2026-12-15 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, compose, wordpress, healthcheck, 3-tier]
description: "docker run을 YAML로 옮기고 2-tier, 3-tier 서비스를 한 번에 띄우기"
render_with_liquid: false
---

## docker run을 YAML로 옮기기

```bash
docker run -d --name mysql-volume --restart always -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD='<비밀번호>' -e MYSQL_DATABASE=dockertest \
  -v mydb_data:/var/lib/mysql mariadb:10.11
```

이 명령을 그대로 옮기면 이렇게 된다.

```yaml
services:
  mydb:
    image: mariadb:10.11
    container_name: mysql-volume
    restart: always
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: dockertest
    volumes:
      - mydb_data:/var/lib/mysql

volumes:
  mydb_data:
```
{: file="docker-compose.yaml" }

| `docker run` | Compose |
| --- | --- |
| `--name` | `container_name` |
| `-p` | `ports` |
| `-e` | `environment` |
| `-v` | `volumes` |
| `--net` | `networks` |

포트는 따옴표로 감싸는 습관을 들인다. YAML은 `22:22` 같은 값을 60진수 숫자로 해석하는 경우가 있다. 들여쓰기는 종속 관계를 뜻하므로 탭이 아니라 **공백**으로 맞춘다.

### 자주 본 오류

| 메시지 | 원인 |
| --- | --- |
| `additional properties 'servies' not allowed` | `services` 오타 |
| `refers to undefined network fronend-net` | 서비스에 적은 네트워크 이름과 아래 정의가 다름 |

실행하기 전에 `docker compose config`를 하면 문법을 검사하고 환경 변수까지 채운 최종 결과를 보여 준다.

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

Compose는 서버 한 대에서 쓰는 도구다. 여러 서버에 배포하려면 [Swarm](/posts/docker-11-swarm-basics/)이나 쿠버네티스가 필요하다.

### up을 하면 만들어지는 것

```text
[+] up 6/6
 ✔ Network 2tier_backend-net   Created
 ✔ Volume 2tier_mydb_data      Created
 ✔ Network 2tier_frontend-net  Created
 ✔ Volume 2tier_myweb_data     Created
 ✔ Container mysql_app         Created
 ✔ Container wordpress_app     Created
```

이름 앞에 폴더 이름(`2tier_`)이 붙는다. 프로젝트마다 네트워크와 볼륨이 분리되어, 다른 폴더에서 같은 서비스 이름을 써도 섞이지 않는다. 폴더 이름을 바꾸면 **새 볼륨이 만들어져 데이터가 사라진 것처럼** 보일 수 있으니 주의한다. 맨 위에 `name: myproject`를 적어 고정하면 안전하다.

## 3-tier 방명록

![사용자가 frontend에 접속하고 backend를 거쳐 MongoDB에 저장되는 3-tier 구성과 네트워크](/assets/img/posts/compose-3tier.svg){: w="800" h="260" }
_DB는 호스트에 포트를 열지 않는다_

```yaml
services:
  mongodb:
    image: mongo:8
    volumes: ["mongo_data:/data/db"]
    networks: [back-net]
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping').ok"]
      interval: 5s
      timeout: 5s
      retries: 10

  backend:
    build: ./backend
    environment:
      GUESTBOOK_DB_ADDR: mongodb:27017
    depends_on:
      mongodb: { condition: service_healthy }
    networks: [front-net, back-net]
    restart: unless-stopped

  frontend:
    build: ./frontend
    ports: ["3000:8000"]
    environment:
      GUESTBOOK_API_ADDR: backend:8000
    depends_on: [backend]
    networks: [front-net]

networks:
  front-net:
  back-net:

volumes:
  mongo_data:
```
{: file="docker-compose.yaml" }

`restart`와 `healthcheck`는 역할이 다르다. `healthcheck`는 **처음 뜰 때** 순서를 맞추고, `restart`는 **운영 중에** 죽었을 때 다시 살린다. DB는 중간에 재시작될 수도 있으므로, 애플리케이션 자체에도 다시 연결하는 코드가 있어야 한다.

## 자주 쓴 명령

```bash
docker compose up -d --build         # 이미지를 다시 만들고 실행
docker compose up -d --scale backend=3   # 같은 서비스를 3개로
docker compose exec mydb bash        # 서비스 이름으로 접속
docker compose logs -f --tail 50 backend
docker compose stop                  # 멈추기만
docker compose down                  # 컨테이너와 네트워크 삭제
```

`--scale`을 쓰려면 `container_name`과 고정된 호스트 포트를 빼야 한다. 같은 이름과 포트를 여러 개가 쓸 수 없기 때문이다.

> `docker compose down -v`는 볼륨까지 지운다. DB 데이터가 모두 사라지므로 습관적으로 `-v`를 붙이지 않는다.
{: .prompt-danger }
