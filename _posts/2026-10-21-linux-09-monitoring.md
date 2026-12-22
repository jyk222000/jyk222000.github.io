---
title: "[Linux 9] 서버 모니터링: sar부터 Grafana까지"
date: 2026-10-21 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, monitoring, sar, dstat, prometheus, grafana]
description: "명령어로 자원을 관찰하고 스크립트로 기록한 뒤, 관제 도구를 설치하기까지"
render_with_liquid: false
---

## 무엇을 보는가

모니터링의 흐름은 **이상 징후 → 알림 → 분석 → 해결**이다. 먼저 자원별 기본 명령을 익힌다.

| 자원 | 명령 | 주로 보는 값 |
| --- | --- | --- |
| CPU | `sar 2 5`, `top` | `%idle`이 계속 낮은지, `%iowait`가 높은지 |
| 메모리 | `vmstat 2 5`, `free -h` | `available`, `si`/`so` |
| 디스크 | `iostat -x 2 5` | `%util`, 대기 시간(`await`) |
| 네트워크 | `ss -s`, `iptraf-ng` | 연결 수, 주고받는 양 |

`sar 2 5`는 2초 간격으로 5번 출력하라는 뜻이다. `sar`, `iostat`은 `sysstat` 패키지에 들어 있다.

`free`를 볼 때 `free` 열이 작다고 놀랄 필요는 없다. Linux는 남는 메모리를 디스크 캐시로 활용하고, 필요하면 돌려준다. 실제로 쓸 수 있는 양은 `available` 열이다.

## 한 화면에 모아 보기: dstat, glances

```bash
dstat -t -c -m -d -n 1                 # 시각, CPU, 메모리, 디스크, 네트워크를 1초마다
dstat --top-cpu --top-mem 3            # 가장 많이 쓰는 프로세스
dstat -t -c -m -d -n --output /tmp/server_status.csv 5
```

```text
----system---- ----total-usage---- ------memory-usage----- -dsk/total- -net/total-
     time     |usr sys idl wai stl| used  free  buf   cach| read  writ| recv  send
22-10 11:13:02|  0   1  98   0   0| 730M 1941M  104M  796M|   0     0 | 449B 1551B
```

`--output`으로 CSV를 남기면 나중에 표나 그래프로 만들 수 있다.

`glances`는 같은 정보를 색으로 구분해 보여 주고, 웹 화면도 제공한다.

```bash
pip install --upgrade "glances[web]"
glances                # 터미널
glances -w             # http://서버IP:61208
```

웹으로 보려면 방화벽에서 61208/tcp를 열어야 한다. 기본 상태에서는 비밀번호 없이 누구나 볼 수 있으니 내부망에서만 쓰거나 `--password`를 붙인다.

## 스크립트로 기록하기

매일 자원 사용률을 파일로 남기고 백업 서버로 보내는 실습이다.

```bash
#!/bin/bash
printf "%-20s %-10s %-10s %-10s\n" Time Memory Disk CPU
while true; do
  mem=$(free  | awk '/^Mem/  {printf "%.2f%%", $3/$2*100}')
  disk=$(df / | awk 'NR==2   {print $5}')
  cpu=$(top -bn1 | awk -F'[, ]+' '/^%Cpu/ {
          for (i=1;i<=NF;i++) if ($i=="id") printf "%.2f%%", 100-$(i-1)}')
  printf "%-20s %-10s %-10s %-10s\n" "$(date '+%F %T')" "$mem" "$disk" "$cpu"
  sleep 5
done
```
{: file="srvmon.sh" }

```text
Time                 Memory     Disk       CPU
2026-10-21 15:20:05  35.65%     14%        0.22%
2026-10-21 15:20:10  35.68%     14%        0.18%
```

- `awk`는 줄을 칸으로 나눠 원하는 값만 꺼낸다. `$3/$2`는 사용량 ÷ 전체다.
- `top -bn1`은 화면을 그리지 않고 한 번만 출력한 뒤 끝낸다. 스크립트에서는 `-b`가 꼭 필요하다.
- 수업 때는 시각 없이 기록했는데, 나중에 언제 값인지 알 수 없어 시각 열을 넣었다.

```bash
timeout 60 srvmon.sh > s1_srvmon_$(date '+%F').txt
scp s1_srvmon_$(date '+%F').txt server3:/BACKUP/server1/resource/
```

## 관제 도구가 필요한 이유

서버가 세 대만 되어도 하나씩 접속해 명령을 치기 어렵다. 그래서 각 서버에서 값을 모아 한 화면에 보여 주는 도구를 쓴다. 수업에서는 전통적인 Cacti와 요즘 많이 쓰는 Grafana 계열을 함께 다뤘다.

![서버에서 수집한 메트릭, 로그, 추적이 각각 Prometheus, Loki, Tempo에 저장되고 Grafana에서 보이는 구조](/assets/img/posts/observability-stack.svg){: w="800" h="300" }
_메트릭, 로그, 추적을 한 화면에서_

| 구성 요소 | 역할 |
| --- | --- |
| Alloy | 각 서버에서 데이터를 모아 보내는 에이전트 |
| Prometheus | 숫자로 된 지표(메트릭) 저장 |
| Loki | 로그 저장 |
| Tempo | 요청이 여러 서비스를 거친 경로(추적) 저장 |
| Grafana | 대시보드와 알림 |

**메트릭**으로 이상을 알아채고, **추적**으로 어느 구간인지 좁히고, **로그**로 원인을 확인한다. 이 셋을 함께 보며 아직 모르는 문제까지 파악하려는 접근을 옵저버빌리티라고 한다.

### Grafana 저장소 등록과 설치

Rocky 기본 저장소의 Grafana는 10.2였고 공식 저장소에는 13.2가 있었다. 최신 버전을 쓰려고 공식 저장소를 등록했다.

```ini
[grafana]
name=grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
```
{: file="/etc/yum.repos.d/grafana.repo" }

`gpgcheck=1`은 받은 패키지가 정말 Grafana Labs가 서명한 것인지 확인하라는 뜻이다. 외부 저장소를 추가할 때는 끄지 않는다.

```bash
dnf list grafana alloy loki tempo      # 저장소별 버전 확인
dnf install -y grafana alloy loki tempo
```

### Prometheus 받기

Prometheus는 공식 릴리스 파일을 직접 받아 구성했다. 디렉터리 구조와 실행 옵션을 원하는 대로 정하기 위해서다.

```bash
VER=3.15.0
cd /tmp
curl -LO https://github.com/prometheus/prometheus/releases/download/v${VER}/prometheus-${VER}.linux-amd64.tar.gz
tar xzf prometheus-${VER}.linux-amd64.tar.gz
ls prometheus-${VER}.linux-amd64
# LICENSE  NOTICE  prometheus  prometheus.yml  promtool
```

`prometheus`가 실행 파일이고, `promtool`로 설정 파일 문법을 검사할 수 있다. Alloy처럼 밖에서 보내 주는 데이터를 받으려면 실행할 때 `--web.enable-remote-write-receiver` 옵션을 켠다.

> Prometheus는 원래 대상 서버에 직접 가서 가져오는 **pull** 방식이다. 반대로 에이전트가 보내는 것이 **push** 방식이다. pull은 대상이 살아 있는지 바로 알 수 있고, push는 방화벽 안쪽이나 잠깐 실행되고 끝나는 작업에 유리하다.
{: .prompt-info }
