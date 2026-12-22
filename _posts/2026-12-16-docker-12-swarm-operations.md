---
title: "[Docker 12] Swarm 운영: 무중단 업데이트, 스택, 모니터링"
date: 2026-12-16 20:00:00 +0900
categories: [Container, Orchestration]
tags: [docker, swarm, rolling-update, secret, prometheus, grafana]
description: "롤링 업데이트와 롤백, 스택과 시크릿, 클러스터 모니터링 구축"
render_with_liquid: false
---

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

### 이력으로 확인하기

```text
NAME                 IMAGE          NODE             DESIRED STATE   CURRENT STATE
rollup_myweb.1       nginx:1.31.10  swarm-worker02   Running         Running 33 seconds ago
 \_ rollup_myweb.1   nginx:1.25.1   swarm-worker02   Shutdown        Shutdown 33 seconds ago
rollup_myweb.2       nginx:1.31.10  swarm-worker01   Running         Running 25 seconds ago
 \_ rollup_myweb.2   nginx:1.25.1   swarm-worker01   Shutdown        Shutdown 26 seconds ago
```

`\_`로 들여 쓴 줄이 이전 task다. 기본으로 5개까지 남는데, 이것은 **기록**이지 되돌릴 수 있는 버전의 개수가 아니다. 수업 메모에는 "이력 번호를 지정해 더 이전으로 롤백"이라고 적었지만 Swarm의 `rollback`에는 그런 옵션이 없다. 쿠버네티스의 `kubectl rollout undo --to-revision`과 헷갈린 것이다.

### 옵션으로 속도 조절하기

| 옵션 | 의미 |
| --- | --- |
| `--update-parallelism 2` | 한 번에 2개씩 교체 |
| `--update-delay 10s` | 다음 묶음까지 기다리는 시간 |
| `--update-monitor 15s` | 새 task가 실패하는지 지켜보는 시간 |
| `--update-order start-first` | 새것을 먼저 띄우고 옛것을 내림 |
| `--update-failure-action rollback` | 실패하면 자동으로 되돌림 |

3개 중 2개를 동시에 바꾸면 그 순간 1개만 남는다. 트래픽이 많은 시간이라면 `start-first`를 쓰거나 하나씩 바꾼다. 헬스체크가 없으면 Swarm은 컨테이너가 **떠 있기만 해도** 정상으로 본다. 자동 롤백이 의미 있으려면 헬스체크가 꼭 필요하다.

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

### 시크릿이 제대로 들어갔는지

```bash
docker exec <컨테이너ID> ls -l /run/secrets/
# -r--r----- 1 nginx nginx 18 app_db_password
```

파일은 디스크가 아니라 메모리에만 존재하고, 해당 서비스의 task가 실행되는 노드에만 전달된다. 만든 뒤에는 `docker secret inspect`로도 내용을 볼 수 없다. 값을 바꾸려면 새 이름으로 만들어 교체한다.

비밀번호를 파일로 남기지 않으려면 표준 입력으로 넣는다.

```bash
read -rs PW && printf '%s' "$PW" | docker secret create app_db_password -
unset PW
```

공식 DB 이미지는 `MYSQL_ROOT_PASSWORD_FILE=/run/secrets/...`처럼 `_FILE`이 붙은 환경 변수로 시크릿 파일을 읽는다.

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

### 배포 명령

```bash
docker network create --driver overlay --attachable monitor-net

docker service create --name node-exporter --mode global --network monitor-net \
  --mount type=bind,source=/proc,target=/host/proc,readonly \
  --mount type=bind,source=/sys,target=/host/sys,readonly \
  --mount type=bind,source=/,target=/rootfs,readonly \
  prom/node-exporter:latest \
  --path.procfs=/host/proc --path.sysfs=/host/sys --path.rootfs=/rootfs

docker service create --name prometheus --network monitor-net -p 9090:9090 \
  --constraint 'node.role == manager' \
  --mount type=bind,source="$PWD/prometheus.yml",target=/etc/prometheus/prometheus.yml,readonly \
  --mount type=volume,source=prom_data,target=/prometheus \
  prom/prometheus:latest

docker service create --name grafana --network monitor-net -p 3000:3000 \
  --mount type=volume,source=grafana_data,target=/var/lib/grafana \
  grafana/grafana:latest
```

- 컨테이너는 격리되어 있어 호스트의 상태를 볼 수 없다. 그래서 호스트의 `/proc`과 `/sys`를 읽기 전용으로 연결한다.
- Prometheus를 매니저에 고정한 이유는 설정 파일이 그 서버에만 있기 때문이다. 다른 노드에서 뜨면 파일이 없어 실패한다. 파일을 서버에 두지 않고 `docker config`로 배포하면 이 제약이 사라진다.
- 로컬 볼륨도 노드마다 따로다. Grafana가 다른 노드로 옮겨 가면 대시보드가 비어 보이므로 역시 고정하거나 공유 저장소를 쓴다.

`http://매니저IP:9090/targets`에서 노드 세 개가 모두 `UP`이면 성공이다. Grafana에서 데이터 소스 주소는 `http://prometheus:9090`으로 적는다. 같은 네트워크라 서비스 이름으로 연결된다.

### 볼 만한 지표

```text
100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100      # CPU 사용률
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100            # 메모리 사용률
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100   # 디스크
```

모니터링은 "무엇을 볼 것인가"를 먼저 정해야 한다. 그래프를 많이 그리는 것보다, **어떤 값이 어디까지 가면 누가 무엇을 할지** 정해 두는 것이 중요하다.

## 다음: 쿠버네티스

| Swarm | Kubernetes |
| --- | --- |
| Task | Pod |
| Service (replicas) | Deployment |
| Service의 VIP | Service (ClusterIP) |
| `--mode global` | DaemonSet |
| Secret | Secret |

이름은 달라도 "원하는 상태를 선언하면 시스템이 맞춘다"는 생각은 같다. 다음 장에서는 쿠버네티스를 정리할 예정이다.
