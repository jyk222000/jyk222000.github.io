---
title: "[Docker 11] Docker Swarm 시작하기: 클러스터와 서비스"
date: 2026-12-15 20:00:00 +0900
categories: [Container, Orchestration]
tags: [docker, swarm, raft, overlay, routing-mesh]
description: "서버 세 대를 묶어 서비스를 배포하고, 요청이 전달되는 원리 이해하기"
render_with_liquid: false
---

Swarm은 도커에 내장된 오케스트레이션 기능이다. 쿠버네티스로 넘어가기 전에 핵심 개념을 익히기 좋았다.

## 선언형이란

지금까지는 "컨테이너를 실행해라"라고 **명령**했다. Swarm에서는 "nginx가 3개 떠 있어야 한다"라고 **원하는 상태**를 적는다. 매니저는 현재 상태와 계속 비교하면서 다르면 맞춘다. 컨테이너가 죽거나 서버가 꺼져도 사람이 명령하지 않아도 3개로 되돌아온다.

## 구성

![매니저가 task를 자신과 워커 두 대에 나눠 배치하는 그림](/assets/img/posts/swarm-cluster.svg){: w="800" h="300" }
_원하는 상태를 선언하면 매니저가 배치한다_

| 용어 | 의미 |
| --- | --- |
| Node | 클러스터를 이루는 서버. Manager와 Worker |
| Service | 이미지, 개수, 포트 등 **원하는 상태**의 정의 |
| Task | 서비스가 실행하는 컨테이너 하나 |
| Stack | 여러 서비스를 YAML 하나로 묶은 것 |

쿠버네티스의 컨트롤 플레인은 보통 일반 앱을 실행하지 않지만, Swarm 매니저는 기본적으로 컨테이너도 실행한다.

```bash
# 매니저
docker swarm init --advertise-addr 192.168.56.200

# 워커: init이 출력한 명령을 그대로 실행
docker swarm join --token <토큰> 192.168.56.200:2377

docker node ls
```

join 토큰이 있으면 누구나 클러스터에 들어올 수 있다. 노출됐다면 `docker swarm join-token --rotate worker`로 바꾼다.

| 포트 | 용도 |
| --- | --- |
| 2377/tcp | 클러스터 관리 |
| 7946/tcp·udp | 노드 간 통신 |
| 4789/udp | overlay 네트워크 (VXLAN) |

### 매니저는 왜 홀수로 둘까

매니저들은 **Raft** 알고리즘으로 같은 상태를 유지한다. 리더가 기록하고 과반수가 동의해야 확정된다. 3대면 1대, 5대면 2대까지 고장을 견딘다. 4대는 3대와 똑같이 1대만 견디므로 늘리는 의미가 없다. 실습처럼 매니저가 한 대뿐이면, 그 한 대가 죽었을 때 관리가 멈춘다.

### 준비한 것

1. 서버 세 대의 `/etc/hosts`에 서로의 이름을 등록한다.
2. 서버를 복제했다면 호스트명과 IP가 서로 다른지 확인한다.
3. 위 표의 포트를 방화벽에서 연다.
4. 서버들의 시각을 맞춘다. 노드끼리 인증서로 통신하는데, 시각이 크게 다르면 인증서가 유효하지 않다고 판단한다.

```bash
docker node ls
# HOSTNAME         STATUS   AVAILABILITY   MANAGER STATUS
# swarm-manager    Ready    Active         Leader
# swarm-worker01   Ready    Active
# swarm-worker02   Ready    Active

docker info -f 'Managers: {{.Swarm.Managers}} / Nodes: {{.Swarm.Nodes}}'
# Managers: 1 / Nodes: 3
```

### 명령을 내리면 안에서 일어나는 일

![docker service create가 API, orchestrator, allocator, scheduler를 거쳐 워커에서 컨테이너로 실행되는 순서](/assets/img/posts/swarm-service-flow.svg){: w="800" h="230" }
_각 단계의 상태는 Raft 저장소에 기록된다_

1. **API**가 요청을 받아 서비스를 기록한다.
2. **Orchestrator**가 원하는 개수만큼 task를 만든다.
3. **Allocator**가 task에 IP를 배정한다.
4. **Scheduler**가 어느 노드에서 실행할지 정한다.
5. **Dispatcher**가 워커에 전달하고, 워커가 컨테이너를 실행한다.

## 서비스 배포와 확장

```bash
docker service create --name myweb --replicas 2 -p 8001:80 nginx:1.31.10
docker service ls                  # REPLICAS 2/2
docker service ps myweb            # 어느 노드에 있는지
docker service scale myweb=6       # 3대에 2개씩 고르게 배치
docker service logs -f myweb       # 모든 노드의 로그를 매니저에서
```

`docker ps`는 접속한 노드의 컨테이너만 보여 준다. 클러스터 전체는 `docker service ps`로 본다.

노드마다 하나씩 필요한 모니터링 에이전트는 `--mode global`로 배포한다. 노드가 늘면 자동으로 따라 늘어난다.

### replicated와 global

| 모드 | 배치 | 용도 |
| --- | --- | --- |
| `replicated` (기본) | 정한 개수만큼 | 웹, API |
| `global` | 노드마다 하나 | 로그 수집, 모니터링 |

### 로그를 한곳에서

```bash
docker service create --name hello ubuntu:24.04 \
  sh -c 'while true; do echo "welcome to swarm"; sleep 3; done'
docker service ps hello       # swarm-worker02에서 실행 중
docker service logs -f hello
# hello.1.294r2qajf2ha@swarm-worker02 | welcome to swarm
```

워커에 접속하지 않아도 매니저에서 로그가 보인다. 어느 노드의 몇 번째 task인지도 함께 나온다.

### 정말 스스로 복구할까

```bash
docker rm -f $(docker ps -q --filter name=myweb)    # 이 노드의 컨테이너를 강제로 삭제
docker service ps myweb                             # 새 task가 만들어져 다시 채워진다
```

서버를 점검할 때는 `docker node update --availability drain swarm-worker01`로 그 노드의 task를 다른 곳으로 옮긴 뒤 작업하고, 끝나면 `active`로 되돌린다. 되돌려도 이미 옮겨 간 task가 저절로 돌아오지는 않는다.

## 어느 노드로 접속해도 된다: 라우팅 메시

![task가 없는 노드로 들어온 요청을 다른 노드의 task로 전달하는 그림](/assets/img/posts/routing-mesh.svg){: w="800" h="300" }
_포트를 공개하면 모든 노드가 그 포트를 연다_

컨테이너가 없는 노드로 접속해도 응답이 왔다. 요청을 받은 노드의 커널 로드밸런서(**IPVS**)가 `ingress` overlay 네트워크를 통해 다른 노드의 컨테이너로 넘겨주기 때문이다.

| 네트워크 | 역할 |
| --- | --- |
| `ingress` | 외부 요청을 받아 컨테이너로 분산 (모든 노드에 걸침) |
| `docker_gwbridge` | 컨테이너가 외부로 나가는 통로 (노드마다 하나) |

서비스마다 **VIP**라는 가상 IP가 하나씩 생긴다. 컨테이너가 죽고 새로 만들어져도 VIP는 그대로라 다른 서비스가 영향을 받지 않는다.

각 노드가 어디로 보낼지 아는 것은 서비스 정보가 노드끼리 공유되기 때문이다. 쿠버네티스는 별도의 etcd에 상태를 저장하지만, Swarm은 매니저에 내장된 Raft 저장소를 쓴다.

### 컨테이너 안에서 본 네트워크

overlay에 연결된 컨테이너는 NIC가 여러 개다.

- `10.0.0.x`: `ingress`. 외부 요청이 들어오는 길
- `10.0.1.x` 등: 내가 만든 overlay. 서비스끼리 통신
- `172.18.0.x`: `docker_gwbridge`. 외부로 나가는 길

서로 다른 서버에 있는 컨테이너가 같은 네트워크에 있는 것처럼 통신하는 것은 **VXLAN** 덕분이다. 원래 패킷을 UDP 패킷 안에 넣어 상대 서버로 보내고, 도착하면 꺼낸다. 그래서 4789/udp가 막혀 있으면 노드를 넘는 통신만 실패한다. 같은 노드에서는 잘되는데 다른 노드로만 안 된다면 이 포트를 확인한다.
