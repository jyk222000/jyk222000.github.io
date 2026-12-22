---
title: "[Docker 6] Docker Swarm으로 여러 서버에 배포하기"
date: 2026-12-16 20:00:00 +0900
categories: [Container, Orchestration]
tags: [docker, swarm, raft, rolling-update, secret]
description: "Swarm 클러스터 구성, 라우팅 메시, 무중단 업데이트와 롤백, 모니터링 배포"
render_with_liquid: false
---

Swarm은 도커에 내장된 오케스트레이션 기능이다. 쿠버네티스로 넘어가기 전에 핵심 개념을 익히기 좋았다.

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

## 무중단 업데이트와 롤백

```bash
docker service create --name web-app --replicas 3 -p 8082:80 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  --health-cmd "wget -q -O - http://localhost/ || exit 1" \
  --health-interval 10s \
  nginx:1.27-alpine

docker service update --image nginx:alpine web-app    # 하나씩 교체
docker service rollback web-app                       # 이전 버전으로
```

한 번에 하나씩, 10초 간격으로 바꾸면서 새 컨테이너가 상태 검사를 통과하는지 본다. 실패하면 자동으로 되돌린다. `docker service ps`를 보면 이전 task가 `Shutdown`으로 남아 이력을 확인할 수 있다. 롤백은 **직전 버전**으로만 돌아간다. 더 이전으로 가려면 이미지 태그를 지정해 다시 업데이트한다.

## Stack과 Secret

```yaml
services:
  web:
    image: nginx:alpine
    networks: [app-net]
    ports:
      - "8083:80"
    secrets:
      - app_db_password
    deploy:
      replicas: 2
      placement:
        constraints: [node.role == worker]
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
        failure_action: rollback
      resources:
        limits: { cpus: "0.50", memory: 256M }

networks:
  app-net:
    driver: overlay

secrets:
  app_db_password:
    external: true
```
{: file="stack-web.yaml" }

```bash
docker secret create app_db_password ./db_password.txt
docker stack deploy -c stack-web.yaml shop
docker stack services shop
```

`order: start-first`는 새 컨테이너를 먼저 띄운 뒤 옛것을 내려 빈틈을 없앤다. Secret은 환경 변수가 아니라 컨테이너 안의 `/run/secrets/app_db_password` 파일로 전달되어 `inspect`에 값이 드러나지 않는다.

## 모니터링 스택 올리기

| 서비스 | 배포 | 역할 |
| --- | --- | --- |
| node-exporter | global | 노드의 CPU·메모리·디스크 수치 제공 |
| Prometheus | 1개, 매니저에 고정 | 수치를 주기적으로 수집·저장 |
| Grafana | 1개 | 대시보드 |

Prometheus가 노드를 자동으로 찾도록 Swarm의 DNS를 이용했다. `tasks.서비스이름`을 조회하면 모든 task의 IP가 나온다.

```yaml
scrape_configs:
  - job_name: node-exporter
    dns_sd_configs:
      - names: ["tasks.node-exporter"]
        type: A
        port: 9100
```
{: file="prometheus.yml" }

### 매니저에만 이미지가 있던 문제

`node-exporter`가 3대 중 1대에서만 실행되고 나머지는 `pending`이었다. 이미지를 매니저에서만 내려받아 워커에는 없었던 것이다. **각 노드는 이미지를 스스로 내려받는다.** 모든 노드가 접근할 수 있는 저장소에 이미지를 올리고, 로그인이 필요한 저장소라면 `--with-registry-auth`를 붙여 인증 정보를 함께 전달해야 한다. 그래서 여러 서버를 운영할 때는 Harbor 같은 사내 저장소부터 만든다.

## 다음: 쿠버네티스

| Swarm | Kubernetes |
| --- | --- |
| Task | Pod |
| Service (replicas) | Deployment |
| Service의 VIP | Service (ClusterIP) |
| `--mode global` | DaemonSet |
| Secret | Secret |

이름은 달라도 "원하는 상태를 선언하면 시스템이 맞춘다"는 생각은 같다. 다음 장에서는 쿠버네티스를 정리할 예정이다.
