---
title: "[Docker 6] 부하 분산: 도커 DNS, nginx, HAProxy"
date: 2026-12-08 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, nginx, haproxy, load-balancing, api-gateway]
description: "같은 앱을 여러 개 띄우고 요청을 나눠 보내는 네 가지 실습"
render_with_liquid: false
---

## 왜 나눠 보내야 할까

컨테이너 하나로 감당하기 어려워지면 같은 것을 여러 개 띄운다. 그러면 사용자는 어느 것에 접속해야 할까? 앞에서 주소 하나로 요청을 받아 뒤로 나눠 주는 역할이 **로드밸런서**다. 하나가 죽어도 나머지가 응답하므로 가용성도 높아진다.

| | L4 | L7 |
| --- | --- | --- |
| 보는 것 | IP와 포트 | URL, 헤더, 쿠키까지 |
| 속도 | 빠름 | 상대적으로 느림 |
| 할 수 있는 일 | 연결 단위 분산 | `/api`와 `/images`를 다른 서버로 보내기 |
| AWS | NLB | ALB |

## 부하 분산

### 1. 도커 DNS만으로

여러 컨테이너에 같은 별칭을 주면 DNS가 여러 IP를 돌려준다.

```bash
for i in 1 2 3; do
  docker run -itd --name node$i --net mynet --net-alias tg-net nginx:alpine
done
```

간단하지만 상태 확인이나 세밀한 분배는 할 수 없다.

### 2. nginx 리버스 프록시

```nginx
events {}
http {
  upstream backend {
    # 기본은 라운드 로빈. least_conn; 이나 ip_hash; 로 변경
    server api1:5001;
    server api2:5002;
    server api3:5003;
  }
  server {
    listen 80;
    location / {
      proxy_pass http://backend;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
    }
  }
}
```
{: file="nginx.conf" }

VM에 설치한 nginx의 설정을 컨테이너로 옮겼더니 접속이 되지 않았다. 설정에 있던 `127.0.0.1`이 문제였다. **컨테이너 안의 localhost는 호스트가 아니라 컨테이너 자신**이다. 실습에서는 `172.17.0.1`(docker0)로 바꿔 해결했고, 같은 사용자 정의 네트워크에 두고 이름으로 부르는 방법이 더 깔끔하다.

| 알고리즘 | 특징 |
| --- | --- |
| round robin | 차례대로 |
| least_conn | 연결이 적은 서버로. 처리 시간이 들쭉날쭉할 때 |
| ip_hash | 같은 사용자는 같은 서버로 (세션 유지) |

### 3. HAProxy

```text
defaults
  mode http
  timeout connect 5s
  timeout client  50s
  timeout server  50s

frontend http-in
  bind *:80
  default_backend echo

backend echo
  balance roundrobin
  server web1 echo-web1:8080 check
  server web2 echo-web2:8080 check
```
{: file="haproxy.cfg" }

`check`를 붙이면 응답하지 않는 서버를 자동으로 제외한다. L4(IP·포트)와 L7(HTTP) 모두 지원하고 통계 화면도 있다. 설정을 고친 뒤 접속이 안 돼 확인해 보니 HAProxy 컨테이너가 `Exited (1)`이었다. 재시작하기 전에 `haproxy -c -f haproxy.cfg`로 문법을 검사하면 막을 수 있다.

로드밸런서가 한 대뿐이면 그것이 죽을 때 전체가 멈춘다. `keepalived`로 두 대를 묶어 가상 IP를 넘겨받게 하면 이 문제를 줄일 수 있다.

도커 DNS 방식에서 실제로 여러 IP가 돌아오는지는 `dig`로 확인했다.

```bash
dig +short tg-net
# 172.18.0.4
# 172.18.0.2
# 172.18.0.3

docker run -itd --name node4 --net mynet --net-alias tg-net nginx:alpine
dig +short tg-net          # 이제 네 개가 나온다
```

새 컨테이너를 추가하면 바로 목록에 들어온다. 다만 클라이언트가 결과를 저장해 두고 계속 같은 IP로 보낼 수도 있어서 고르게 나뉜다는 보장은 없다.

## 실습: PHP 서버 세 대와 nginx

![nginx가 80번 포트로 받은 요청을 10001, 10002, 10003번 PHP 서버로 번갈아 보내는 구성](/assets/img/posts/nginx-lb-lab.svg){: w="800" h="300" }
_새로고침할 때마다 다른 서버가 응답한다_

응답한 서버를 알 수 있도록 호스트명과 포트를 출력하는 PHP 이미지를 만들고 세 개를 띄웠다.

```bash
docker network create --subnet 172.31.1.0/24 --gateway 172.31.1.1 apache-net

for i in 1 2 3; do
  docker run -d --name alb-php0$i --net apache-net \
    -p 1000$i:80 -e SERVER_PORT=1000$i phpserver:2.0
done

curl -s localhost:10001 | grep Container
# Container hostName & Port#: 50aca9d0b552 - 10001
```

```nginx
events {}
http {
  upstream backend-alb {
    server alb-php01:80;
    server alb-php02:80;
    server alb-php03:80;
  }
  server {
    listen 80;
    location / { proxy_pass http://backend-alb; }
  }
}
```
{: file="nginx.conf" }

```bash
docker run -d --name alb-nginx --net apache-net -p 80:80 \
  -v "$PWD/nginx.conf":/etc/nginx/nginx.conf:ro nginx:1.31.10
for i in {1..6}; do curl -s localhost | grep -o '1000[0-9]'; done
```

`10001`, `10002`, `10003`이 번갈아 나온다. `iptraf-ng`로 트래픽을 봐도 세 포트가 차례로 바뀌는 것이 보였다.

- 수업에서는 PHP 서버를 기본 네트워크에 두고 `172.17.0.1:10001`처럼 호스트를 거쳐 연결했다. 위처럼 **모두 같은 네트워크에 두면** 이름으로 바로 연결되고, 백엔드 포트를 밖에 열 필요도 없다.
- 설정을 고친 뒤에는 `docker exec alb-nginx nginx -t`로 검사하고 `docker exec alb-nginx nginx -s reload`로 적용한다. 재시작하지 않아 연결이 끊기지 않는다.

알고리즘을 바꿔 보면 `least_conn`은 라운드 로빈과 결과가 같았다. 요청이 하나씩만 들어와서 연결 수가 늘 0이었기 때문이다. 처리가 오래 걸리는 요청이 섞여야 차이가 나타난다.

## 실습: Compose로 API 게이트웨이

Flask API 세 개와 nginx를 한 번에 띄웠다.

```yaml
services:
  gateway:
    image: nginx:1.31.10
    ports: ["80:80"]
    volumes: ["./nginx/nginx.conf:/etc/nginx/nginx.conf:ro"]
    depends_on: [api1, api2, api3]
  api1:
    build: ./app1
  api2:
    build: ./app2
  api3:
    build: ./app3
```
{: file="docker-compose.yaml" }

```bash
docker compose up -d --build
curl localhost     # {"message":"Hello from API 1!"}
curl localhost     # {"message":"Hello from API 2!"}
curl localhost     # {"message":"Hello from API 3!"}
curl localhost     # {"message":"Hello from API 1!"}
```

클라이언트는 뒤에 API가 몇 개인지, 주소가 무엇인지 모른다. 이렇게 **입구를 하나로 모으면** 인증, 요청 수 제한, 로깅을 한곳에서 처리할 수 있다. 이것이 API 게이트웨이의 역할이다. 로그인한 사용자를 확인할 때는 서명된 토큰인 **JWT**를 주로 쓴다. 내용은 누구나 읽을 수 있으므로(암호화가 아니라 서명이다) 비밀번호 같은 값을 넣으면 안 된다.

## HAProxy 더 보기

설정에 통계 화면을 추가하면 서버별 상태를 볼 수 있다.

```text
frontend stats
  mode http
  bind *:8404
  stats enable
  stats uri /
  stats refresh 10s
```

```bash
docker run -d --name haproxy-core --net proxy-net -p 8008:80 -p 8404:8404 \
  -v "$PWD":/usr/local/etc/haproxy:ro haproxytech/haproxy-alpine:2.4
```

### 주소에 따라 나누기

```text
frontend http-in
  bind *:80
  acl is_item  path_beg /item
  acl is_order path_beg /order
  use_backend item_servers  if is_item
  use_backend order_servers if is_order
  default_backend web_servers
```

기능별로 서버를 나눌 때 쓴다. 상품 조회가 몰리면 `item_servers`만 늘리면 된다.
