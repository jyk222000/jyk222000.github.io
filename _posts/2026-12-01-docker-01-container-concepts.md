---
title: "[Docker 1] 컨테이너란 무엇인가"
date: 2026-12-01 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, container, image, namespace, cgroup]
description: "VM과 컨테이너의 차이, 이미지와 레이어, 격리를 만드는 커널 기능"
render_with_liquid: false
---

4장 Container는 과정 전체의 핵심이다. 명령어보다 먼저 "컨테이너는 결국 프로세스"라는 것부터 이해하고 넘어갔다.

## VM과 컨테이너

![VM은 게스트 OS를 각각 갖고, 컨테이너는 호스트의 커널을 공유하는 구조 비교](/assets/img/posts/vm-vs-container.svg){: w="800" h="330" }
_차이는 커널을 따로 갖느냐, 함께 쓰느냐_

| | 가상머신 | 컨테이너 |
| --- | --- | --- |
| 가상화 대상 | 하드웨어 | 프로세스 실행 환경 |
| 커널 | 각자 따로 | 호스트와 공유 |
| 시작 | OS 부팅 필요 | 프로세스만 실행 |
| 격리 수준 | 강함 | VM보다 약함 |

컨테이너에 들어 있는 것은 앱과 라이브러리, 실행 파일뿐이다. "Ubuntu 컨테이너"에도 Ubuntu의 파일만 있을 뿐 커널은 없다.

그렇다면 VM은 필요 없을까? 그렇지 않다. 실제로는 **VM 위에 컨테이너**를 올리는 구성이 많다. VM으로 서버를 나눠 보안 경계를 만들고, 그 안에서 컨테이너로 애플리케이션을 배포한다. AWS의 EC2에 도커를 설치하는 것이 바로 이 구조다.

## 이미지와 컨테이너

- **이미지**: 앱과 실행에 필요한 파일을 묶은 **읽기 전용** 패키지
- **컨테이너**: 이미지를 실행한 것. 격리된 프로세스

![여러 컨테이너가 읽기 전용 이미지 레이어를 공유하고 각자 쓰기 레이어를 갖는 그림](/assets/img/posts/image-layers.svg){: w="800" h="290" }
_이미지는 공유하고, 바뀐 내용만 컨테이너마다 따로 쓴다_

이미지는 여러 **레이어**로 되어 있다. `docker pull`을 할 때 `Already exists`가 나오는 것은 이미 가진 레이어를 다시 받지 않기 때문이다. 실행할 때는 OverlayFS가 레이어들을 하나의 디렉터리처럼 합쳐 보여 준다.

컨테이너 안에서 만든 파일은 쓰기 레이어에 저장된다. **중지만 하면 남아 있지만 삭제하면 사라진다.** 데이터를 남기려면 [볼륨](/posts/docker-08-volume/)을 써야 한다.

### 프로세스라는 증거

컨테이너를 띄우고 **호스트에서** 프로세스 목록을 보면 그대로 보인다.

```bash
docker run -d --name myweb-host --net=host nginx:1.31.10
ps -ef | grep nginx
# root   2258215  2258190  nginx: master process nginx -g daemon off;
# uuidd  2258253  2258215  nginx: worker process

docker rm -f myweb-host
ps -ef | grep nginx        # 사라졌다
```

VM이라면 호스트에서는 가상머신 프로세스 하나만 보이고 안에서 무엇이 도는지 알 수 없다. 컨테이너는 호스트 커널이 직접 실행하는 프로세스라서 번호까지 붙어 있다.

## 격리는 커널이 만든다

도커가 새로 발명한 기술이 아니라, 리눅스 커널 기능을 쓰기 쉽게 묶은 것이다.

- **namespace**: 무엇을 **볼 수 있는지** 나눈다
- **cgroup**: 얼마나 **쓸 수 있는지** 제한한다

| namespace | 격리 대상 | 컨테이너에서 보이는 모습 |
| --- | --- | --- |
| mnt | 마운트 | `ls /`에 자기 파일만 보임 |
| net | 네트워크 | 자기만의 `eth0`과 IP |
| pid | 프로세스 번호 | 첫 프로세스가 PID 1 |
| uts | 호스트명 | `hostname`이 컨테이너 ID |
| ipc | 프로세스 간 통신 | 공유 메모리가 섞이지 않음 |
| user | 사용자 ID | 컨테이너의 root를 호스트의 일반 사용자로 매핑 가능 |

```bash
docker run -it --rm ubuntu:24.04 bash
ps -ef       # bash가 PID 1
hostname     # 컨테이너 ID
date         # UTC
```

시간이 UTC로 나오는 것은 격리 때문이 아니라 이미지의 시간대 설정이 UTC라서다. 시각 자체는 호스트와 같다. 로그 시간을 맞추려면 `-e TZ=Asia/Seoul`(이미지에 tzdata가 있을 때)이나 `/etc/localtime` 마운트를 쓴다.

직접 확인하는 방법도 있다. 호스트에서 본 프로세스와 컨테이너 안의 프로세스가 서로 다른 namespace에 속해 있는지 비교하면 된다.

```bash
sudo ls -l /proc/1/ns/net                                             # 호스트
sudo ls -l /proc/$(docker inspect -f '{{.State.Pid}}' myweb)/ns/net   # 컨테이너
# net:[4026531840] 과 net:[4026532573] 처럼 번호가 다르다
```

## docker run을 하면 일어나는 일

![docker CLI에서 dockerd, containerd, runc를 거쳐 커널이 컨테이너를 만드는 순서](/assets/img/posts/docker-engine-flow.svg){: w="800" h="210" }
_명령 하나가 여러 구성 요소를 거친다_

초기 도커는 컨테이너 생성을 LXC에 맡겼다. 이후 직접 만든 라이브러리(libcontainer)가 표준화 단체인 OCI에 기증되어 지금의 `runc`가 되었다. 표준이 있기 때문에 도커로 만든 이미지를 쿠버네티스에서도 그대로 쓸 수 있다.

## 설치하면서 챙긴 것

Ubuntu 서버에 공식 문서의 절차대로 설치하고 두 가지를 더 했다.

**1. 도커 전용 디스크**

이미지와 컨테이너 데이터는 `/var/lib/docker`에 쌓인다. 여기가 가득 차서 OS까지 멈추지 않도록 별도 디스크를 xfs로 포맷해 마운트했다. 방법은 [Linux 14편](/posts/linux-14-disk-raid-swap/)과 같다.

**2. sudo 없이 사용하기**

```bash
sudo usermod -aG docker $USER    # 다시 로그인하면 적용
sudo systemctl enable docker
```

> `docker` 그룹에 들어간 사용자는 호스트의 어떤 폴더든 컨테이너에 연결할 수 있어 사실상 root와 같다. 아무에게나 주지 않는다.
{: .prompt-warning }

## 컨테이너가 많아지면: 오케스트레이션

컨테이너 하나에는 애플리케이션 하나만 담는 것이 권장된다. 그러면 컨테이너가 수십 개로 늘어나고, 배포·확장·복구를 사람이 직접 할 수 없게 된다. 이 일을 맡는 것이 **오케스트레이션** 도구이고, 대표가 쿠버네티스와 Docker Swarm이다.

| 배포 방식 | 설명 |
| --- | --- |
| 롤링 업데이트 | 일부씩 새 버전으로 교체 |
| 블루-그린 | 두 버전을 모두 띄우고 트래픽을 한 번에 전환 |
| 카나리 | 일부 사용자에게만 먼저 공개하고 점차 확대 |
