---
title: "[Docker 3] 네트워크: docker0부터 로드밸런서까지"
date: 2026-12-08 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, network, bridge, nginx, haproxy, load-balancing]
description: "포트 요청이 컨테이너에 닿는 과정, 사용자 정의 네트워크, nginx·HAProxy 부하 분산, 3-tier 분리"
render_with_liquid: false
---

## 요청은 어떻게 컨테이너까지 갈까

`docker run -d -p 8001:80 nginx`로 띄운 컨테이너에 브라우저로 접속하면 이런 길을 지난다.

![브라우저 요청이 물리 NIC, iptables DNAT, docker0, veth를 거쳐 컨테이너에 도착하는 흐름](/assets/img/posts/docker-port-flow.svg){: w="800" h="300" }
_호스트 포트에서 컨테이너까지_

1. 요청이 호스트의 물리 NIC에 도착한다.
2. `iptables`가 목적지를 컨테이너 주소로 바꾼다(**DNAT**).
3. `docker0` 브리지가 해당 컨테이너의 veth로 넘긴다.
4. veth를 지나 컨테이너의 `eth0`에 도착한다.

규칙은 직접 확인할 수 있다. 도커가 알아서 추가하고 지운다.

```bash
sudo iptables -t nat -L -n
# DNAT        tcp  dpt:8001  to:172.17.0.2:80        ← 들어올 때
# MASQUERADE  all  172.17.0.0/16  0.0.0.0/0          ← 나갈 때
```

`docker-proxy` 프로세스도 8001번을 잡고 있는데, 호스트 자신이 `localhost`로 접속할 때처럼 iptables만으로 처리되지 않는 경우를 돕는다.

### veth가 필요한 이유

컨테이너의 네트워크 namespace는 외부와 끊긴 방이다. 처음에는 `lo`만 있다. **veth**는 양 끝을 서로 다른 namespace에 둘 수 있는 가상 랜선이라, 한쪽은 컨테이너의 `eth0`이 되고 다른 쪽은 `docker0`에 꽂힌다.

어느 veth가 어느 컨테이너의 것인지는 번호로 짝을 맞춘다.

```bash
docker exec myos cat /sys/class/net/eth0/iflink      # 144
cat /sys/class/net/veth7c8341d/ifindex               # 144 → 짝
```

## 사용자 정의 네트워크

기본 `docker0`에서는 컨테이너 이름으로 통신할 수 없다. 직접 네트워크를 만들면 도커의 내장 DNS(`127.0.0.11`)가 이름을 IP로 바꿔 준다.

```bash
docker network create mynet
docker run -itd --name c1 --net mynet nginx:alpine
docker run -itd --name c2 --net mynet nginx:alpine
docker exec c1 ping -c 1 c2      # 이름으로 통신된다
```

컨테이너는 다시 만들 때마다 IP가 바뀔 수 있으므로 IP 대신 **이름**을 써야 한다. 크롤러 실습에서 `Temporary failure in name resolution` 오류가 났을 때도, 코드에 적힌 DB 이름과 실제 컨테이너 이름이 달랐던 것이 원인이었다.

대역과 고정 IP도 지정할 수 있다.

```bash
docker network create --subnet 172.30.1.0/24 --gateway 172.30.1.1 vswitch-net
docker run -itd --name net2 --net vswitch-net --ip 172.30.1.100 ubuntu:24.04
```

실습에서 `172.200.1.0/24`도 썼는데, 사설 대역은 `172.16.0.0`–`172.31.255.255`까지다. 실제 인터넷 주소와 겹치지 않게 10.x, 172.16–31.x, 192.168.x(RFC 1918) 안에서 고른다.

## 네트워크 분리: 3-tier

웹이 DB에 직접 접근할 이유는 없다. 네트워크를 나누면 구조로 막을 수 있다.

![web은 front-net, db는 back-net에 두고 was만 두 네트워크에 연결한 구성](/assets/img/posts/three-tier-network.svg){: w="800" h="240" }
_WAS만 양쪽에 연결한다_

```bash
docker network create front-net
docker network create back-net
docker run -itd --name web-tier --net front-net ubuntu:14.04
docker run -itd --name was-tier --net back-net  ubuntu:14.04
docker run -itd --name db-tier  --net back-net  ubuntu:14.04
docker network connect front-net was-tier      # 두 번째 NIC(eth1) 추가

docker exec web-tier ping -c 1 was-tier        # 성공
docker exec web-tier ping -c 1 db-tier         # unknown host
```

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

## 문제가 생기면 보는 순서

| 위치 | 명령 |
| --- | --- |
| 호스트 NIC | `ip addr` |
| 포트 규칙 | `sudo iptables -t nat -L -n`, `docker port` |
| 브리지 | `docker network inspect` |
| 컨테이너 안 | `docker exec … ip addr`, `route` |
