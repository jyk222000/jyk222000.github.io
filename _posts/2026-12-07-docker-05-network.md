---
title: "[Docker 5] 도커 네트워크: docker0, veth, 이름으로 통신하기"
date: 2026-12-07 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, network, bridge, veth, iptables, dns]
description: "포트 요청이 컨테이너에 닿는 과정과 사용자 정의 네트워크, 3-tier 분리"
render_with_liquid: false
---

## 기본으로 있는 네트워크

```bash
docker network ls
# NAME      DRIVER    SCOPE
# bridge    bridge    local
# host      host      local
# none      null      local
```

| 드라이버 | 특징 |
| --- | --- |
| `bridge` | 기본값. 호스트 안의 가상 스위치에 연결 |
| `host` | 호스트의 네트워크를 그대로 사용. 격리와 포트 매핑이 없음 |
| `none` | 네트워크 없음. `lo`만 존재 |
| `overlay` | 여러 호스트에 걸친 네트워크. Swarm에서 사용 |

`docker0`은 **가상 스위치이면서 게이트웨이**다. 같은 네트워크의 컨테이너끼리는 MAC 주소로 넘겨주고(2계층), 밖으로 나가는 패킷은 호스트가 IP를 보고 보낸다(3계층).

```bash
ip addr show docker0          # inet 172.17.0.1/16
ip route | grep docker0       # 172.17.0.0/16 dev docker0
bridge link                   # 브리지에 꽂힌 veth 목록
```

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

### host 네트워크로 비교하기

`--net=host`로 띄우면 80번 포트를 `docker-proxy`가 아니라 nginx가 직접 잡고 있다.

```bash
docker run -d --name web-host --net=host nginx:1.31.10
sudo ss -ntlp | grep ':80 '
# LISTEN 0.0.0.0:80  users:(("nginx",pid=2258215,...))
```

주소 변환이 없어 조금 더 빠르지만, 같은 포트를 쓰는 컨테이너를 두 개 띄울 수 없고 격리도 사라진다. 특별한 이유가 없으면 쓰지 않는다.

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

### 이름을 찾는 순서

컨테이너 안에서 `ping c2`를 하면 이런 일이 일어난다.

1. 컨테이너의 `/etc/resolv.conf`에 적힌 `127.0.0.11`로 묻는다.
2. 도커의 내장 DNS가 **같은 네트워크**에 있는 컨테이너 이름 중에서 찾는다.
3. 없으면 호스트가 쓰는 외부 DNS에 물어본다.

같은 네트워크에 있어야만 찾을 수 있다는 점이 중요하다. 이름을 모르겠다는 오류가 나면 두 컨테이너가 같은 네트워크에 있는지부터 본다.

이름과 주소를 직접 넣어 줄 수도 있다.

```bash
docker run -it --rm --add-host=hostos01:192.168.56.101 --dns=8.8.8.8 ubuntu:24.04 bash
cat /etc/hosts          # 192.168.56.101  hostos01
cat /etc/resolv.conf    # nameserver 8.8.8.8
```

### 실행 중인 컨테이너를 다른 네트워크에 연결하기

```bash
docker network connect myweb-net add-net
docker exec add-net ip addr
# 2: eth0@if65  inet 172.17.0.6/16
# 3: eth1@if67  inet 172.21.0.2/16      ← NIC가 하나 늘었다

docker network rm myweb-net
# Error: network myweb-net has active endpoints
docker network disconnect myweb-net add-net
docker network rm myweb-net
```

컨테이너가 연결된 네트워크는 지울 수 없다. 먼저 연결을 끊어야 한다.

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

각 컨테이너의 라우팅 표를 보면 구조가 그대로 드러난다.

```text
web-tier   172.21.0.0/16  eth0                          ← front-net만
was-tier   172.21.0.0/16  eth1 , 172.22.0.0/16  eth0    ← 양쪽 모두
db-tier    172.22.0.0/16  eth0                          ← back-net만
```

`web-tier`에서는 `db-tier`라는 **이름조차 찾을 수 없다.** 웹 서버가 뚫려도 DB로 바로 갈 길이 없는 것이다. AWS에서 웹은 퍼블릭 서브넷에, DB는 프라이빗 서브넷에 두는 것과 같은 생각이다.

## 문제가 생기면 보는 순서

| 위치 | 명령 |
| --- | --- |
| 호스트 NIC | `ip addr` |
| 포트 규칙 | `sudo iptables -t nat -L -n`, `docker port` |
| 브리지 | `docker network inspect` |
| 컨테이너 안 | `docker exec … ip addr`, `route` |
