---
title: "[Linux 1] 실습 서버 만들기: VM, 네트워크, SSH"
date: 2026-10-16 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, virtualbox, network, ssh, osi]
description: "VirtualBox에 Rocky Linux 서버 3대를 만들고, 내부·외부 네트워크를 나눠 SSH로 접속하기까지의 정리"
render_with_liquid: false
---

클라우드 교육과정 1장(Linux & Network)에서 배운 내용을 다시 정리한 글이다. 첫 단계는 실습에 쓸 서버를 직접 만드는 것이었다.

## 서버와 PC의 공통점: 4대 리소스

서버든 PC든 결국 네 가지 자원을 나눠 쓴다. 이후 모니터링, 부하 테스트, 컨테이너 자원 제한까지 전부 이 네 가지로 돌아온다.

| 리소스 | 역할 | 확인 명령 |
| --- | --- | --- |
| CPU | 연산 | `sar`, `top` |
| Memory | 프로세스가 올라가는 작업 공간 | `vmstat`, `free` |
| Disk | 저장소 | `iostat`, `df` |
| Network | 트래픽 | `ss`, `ip` |

운영체제는 크게 Windows, Linux, Unix(AIX, HP-UX, Solaris) 계열로 나뉜다. Linux는 다시 Red Hat 계열(RHEL, Rocky, CentOS)과 Debian 계열(Debian, Ubuntu)이 대표적이고, 컨테이너에서는 5MB 정도로 작은 Alpine을 많이 쓴다. 실습은 Rocky Linux 10으로 진행했다.

## 가상머신 만들기

**하이퍼바이저**는 물리 하드웨어의 자원을 쪼개 가상머신에 나눠 주는 계층이다. 실습에서는 VirtualBox를 사용했다.

설치할 때 디스크는 한 덩어리로 쓰지 않고 용도별로 나눴다.

![100GB 디스크를 루트, DATA, BACKUP, swap 파티션으로 나눈 그림](/assets/img/posts/disk-partition.svg){: w="800" h="210" }
_용도별 파티션 구성_

swap은 흔히 "물리 메모리의 2배"로 잡으라고 하지만, 메모리가 작던 시절부터 내려온 기준이다. 메모리가 큰 서버라면 용도에 맞춰 더 작게 잡기도 한다.

## 네트워크를 두 개 붙이는 이유

VM마다 어댑터를 두 개 붙였다. 하나는 인터넷으로 나가는 용도(NAT), 다른 하나는 내 PC와 서버들끼리 통신하는 용도(Host-only)다.

![내 PC에서 Host-only 네트워크로 서버 3대에 접속하고, 서버는 NAT로 인터넷에 나가는 구성도](/assets/img/posts/linux-lab-network.svg){: w="800" h="310" }
_실습 네트워크 구성_

서버를 새로 설치하지 않고 **복제**했다면 다음을 꼭 바꿔야 한다.

- 호스트명과 IP
- MAC 주소: 복제할 때 새로 생성하지 않으면 같은 네트워크에서 충돌한다

```bash
hostnamectl set-hostname server3.cloud.com
hostname
ip addr                  # ifconfig 대신 요즘은 ip 명령을 쓴다
ping -c 2 192.168.56.1   # 내 PC (Host-only 게이트웨이)
ping -c 2 8.8.8.8        # 외부 (Google DNS)
```

여기서 `192.168.56.1`로 보낸 ping만 실패했는데, 서버 문제가 아니라 **Windows 방화벽**이 ICMP를 막고 있어서였다. 통신이 안 될 때는 받는 쪽 방화벽도 의심해야 한다.

## OSI 7계층으로 다시 보기

![OSI 7계층별로 다루는 것과 실습에서 만난 대상을 정리한 표](/assets/img/posts/osi-7-layer.svg){: w="800" h="400" }
_외우기보다 실습에서 만난 것과 연결해 두면 덜 헷갈린다_

`ping`은 되는데 웹 접속이 안 된다면 3계층까지는 정상이고, 4계층(포트·방화벽)이나 7계층(서비스)을 보면 된다. 계층을 알면 장애 범위를 이렇게 좁힐 수 있다.

## SSH로 접속하기

```bash
yum -y install openssh-server
systemctl start sshd
systemctl status sshd
```

터미널은 MobaXterm과 PuTTY를, 파일 전송은 WinSCP를 썼다. 실습 초반에는 편의를 위해 `/etc/ssh/sshd_config`에서 `PermitRootLogin yes`로 root 접속을 열었다.

> root 직접 접속은 실습용 설정이다. 운영 서버에서는 반드시 막아야 하고, 방법은 [Linux 5편](/posts/linux-05-account-sudo-ssh/)에 정리했다.
{: .prompt-warning }

### 이름으로 접속하기

IP 대신 이름으로 접속하려면 모든 서버의 `/etc/hosts`에 서로를 등록한다. 클러스터는 구성원끼리 이름으로 찾을 수 있어야 하므로, 나중에 Docker Swarm을 만들 때도 같은 작업을 한다.

```text
192.168.56.101  server1 server1.cloud.com
192.168.56.102  server2 server2.cloud.com
192.168.56.103  server3 server3.cloud.com
```
{: file="/etc/hosts" }

```bash
ssh root@server2
```

## 정리

- 서버는 CPU, 메모리, 디스크, 네트워크 네 가지로 본다.
- 디스크는 OS·데이터·백업을 나누고, 네트워크는 내부용과 외부용을 나눈다.
- 통신이 안 되면 아래 계층부터 하나씩 확인한다.
