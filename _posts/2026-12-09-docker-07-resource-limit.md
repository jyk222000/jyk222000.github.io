---
title: "[Docker 7] 컨테이너 자원 제한과 부하 테스트"
date: 2026-12-09 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, cgroup, cpu, memory, oom, stress]
description: "CPU·메모리·디스크를 제한하고 stress로 한계를 확인하기"
render_with_liquid: false
---

## 왜 자원을 제한해야 할까

제한이 없으면 컨테이너 하나가 호스트의 자원을 모두 쓸 수 있다. 메모리 누수나 과도한 요청이 옆 서비스까지 멈추게 만든다. 적정값은 감으로 정하지 않고 부하 테스트와 모니터링으로 찾는다.

### CPU

| 옵션 | 의미 |
| --- | --- |
| `--cpus=0.5` | **상한**. 코어 0.5개까지만 |
| `--cpu-shares=512` | **경쟁할 때의 비중**. 기본값 1024 |
| `--cpuset-cpus=0,3` | 사용할 코어 지정 |

`--cpu-shares`는 헷갈리기 쉽다. 512를 줬다고 절반만 쓰는 것이 아니다. CPU가 남으면 100%도 쓰고, 1024짜리와 같은 코어를 두고 경쟁할 때만 1:2로 나뉜다.

```bash
docker run -d --name batch-job --cpu-shares=256 --cpus=1.0 alpine sh -c 'while :; do :; done'
docker stats --no-stream batch-job     # 약 100%

docker update --cpus=0.25 batch-job    # 실행 중에도 변경 가능
docker stats --no-stream batch-job     # 약 24%
```

### 메모리

```bash
docker run -d --memory=512m --memory-swap=1g nginx      # RAM 512MB + swap 512MB
docker run -d --memory=512m --memory-swap=512m nginx    # swap 사용 안 함
```

`--memory-swap`은 swap 크기가 아니라 **RAM과 swap을 합한 값**이다. 생략하면 메모리의 2배가 된다. `stress`로 확인한 결과는 이렇다.

| 요청한 메모리 | 200MB, swap 없음 | 200MB, swap 자동(총 400MB) |
| --- | --- | --- |
| 150MB | 성공 | 성공 |
| 190MB | 성공 | — |
| 250MB | **OOM으로 종료** | 성공 |
| 300MB | — | 성공 |
| 400MB | — | **OOM으로 종료** |

한도를 넘으면 커널이 SIGKILL(9)로 종료한다. 컨테이너가 137로 죽었다면 메모리를 의심한다.

### 디스크 속도

```bash
docker run -it --rm --device-write-bps /dev/sda:1mb ubuntu:14.04 \
  dd if=/dev/zero of=test.out bs=1M count=10 oflag=direct
# 10485760 bytes copied, 10.0 s, 1.0 MB/s     (제한이 없을 때는 200MB/s 이상)
```

## 실험 자세히 보기

### CPU 비중이 작동하는 순간

```bash
docker run -d --name cpu_1024 --cpu-shares 1024 <stress이미지> stress --cpu 4
docker run -d --name cpu_512  --cpu-shares 512  <stress이미지> stress --cpu 4
docker stats --no-stream
```

코어가 4개인 서버에서 둘 다 4개씩 쓰려고 하면 경쟁이 생기고, 약 2:1로 나뉜다. 하나를 끄면 남은 쪽이 놀고 있는 CPU를 모두 가져간다.

| 컨테이너 | 경쟁할 때 | 혼자일 때 |
| --- | --- | --- |
| 1024 | 약 67% | 100% |
| 512 | 약 33% | 100% |

중요한 서비스에 높은 비중을 주고 배치 작업은 낮게 주면, 한가할 때는 배치가 빨리 끝나고 바쁠 때는 서비스가 우선권을 갖는다. 여기에 `--cpus`로 상한까지 정하면 배치가 폭주해도 안전하다.

### 코어를 지정하면

```bash
docker run -d --name cpuset_1 --cpuset-cpus=0,3 <stress이미지> stress --cpu 2
docker update --cpus=0.2 cpuset_1
```

0번과 3번 코어만 바빠지고, `--cpus=0.2`를 주면 두 코어가 10%씩 쓴다. `--cpus`는 코어마다가 아니라 **모든 코어를 합친 양**이다.

### 메모리 설정 확인하기

```bash
docker run -d --name nginx-1g --memory=1g nginx:1.31.10
docker inspect -f 'mem={{.HostConfig.Memory}} swap={{.HostConfig.MemorySwap}}' nginx-1g
# mem=1073741824 swap=2147483648       ← 지정하지 않은 값이 자동으로 2배
```

도커가 허용하는 최소 메모리는 6MB다. `--memory=6m`으로 MySQL을 띄우니 시작 메시지까지는 나왔지만 실제로 쓸 수 있는 상태는 아니었다. **시작되는 것과 동작하는 것은 다르다.** DB에는 최소한 수백 MB를 준다.

### OOM인지 확인하는 방법

```bash
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' mydb
# true 137
```

`137`만으로는 사람이 `kill`한 것과 구분되지 않는다. `OOMKilled`가 `true`면 메모리 한도를 넘은 것이다.

## 적정값은 어떻게 찾을까

1. 제한 없이 실제와 비슷한 부하를 준다.
2. `docker stats`나 cAdvisor로 평소와 최고 사용량을 기록한다.
3. 최고값에 여유를 더해 상한으로 정한다.
4. 같은 부하를 다시 줘서 응답 시간과 오류를 확인한다.
5. 운영하면서 계속 조정한다.

| 도구 | 특징 |
| --- | --- |
| `stress` | CPU와 메모리에 직접 부하 |
| JMeter | 화면으로 시나리오 작성 |
| Locust | 파이썬으로 시나리오 작성 |
| k6 | JavaScript로 작성, CI에 넣기 쉬움 |

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  stages: [{ duration: '30s', target: 50 }, { duration: '1m', target: 50 }],
  thresholds: { http_req_duration: ['p(95)<500'], http_req_failed: ['rate<0.01'] },
};
export default function () {
  check(http.get('http://192.168.56.101:8001'), { '200': (r) => r.status === 200 });
}
```
{: file="load.js" }

평균이 아니라 **p95**(100번 중 95번째로 느린 응답)를 기준으로 삼는다. 평균은 일부 사용자가 겪는 아주 느린 응답을 가려 버린다.

자원 제한은 보안에도 도움이 된다. 한 컨테이너가 요청 폭주(DoS)를 받아도 정해진 몫 이상은 쓰지 못하므로 옆 서비스까지 멈추는 일을 막을 수 있다. 부하 테스트는 반드시 내가 관리하는 서버에만 한다.
