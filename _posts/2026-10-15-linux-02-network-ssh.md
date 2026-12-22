---
title: "[Linux 2] 서버 네트워크와 SSH 접속"
date: 2026-10-15 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, network, osi, ssh, gateway, dns]
description: "NAT·Host-only·브리지의 차이, 게이트웨이와 DNS, SSH로 서버 사이를 오가는 방법"
render_with_liquid: false
---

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

### VirtualBox 네트워크 모드 비교

![NAT, Host-only, 브리지 모드에서 VM이 통신할 수 있는 상대를 비교한 그림](/assets/img/posts/vbox-network-modes.svg){: w="800" h="290" }
_모드에 따라 VM이 만날 수 있는 상대가 다르다_

- **NAT**: VM이 내 PC의 주소를 빌려 인터넷에 나간다. 밖에서 VM으로 먼저 들어올 수는 없다.
- **Host-only**: 내 PC와 VM끼리만 통신한다. 인터넷에는 나가지 못한다.
- **브리지**: VM이 공유기에서 IP를 직접 받아 같은 네트워크의 다른 PC와 대등하게 통신한다.

혼자 실습할 때는 NAT + Host-only 조합이면 충분하고, 강의실의 다른 사람 서버와 통신할 때는 브리지를 썼다. 이때는 모두가 같은 IP 대역을 써야 한다.

## OSI 7계층으로 다시 보기

![OSI 7계층별로 다루는 것과 실습에서 만난 대상을 정리한 표](/assets/img/posts/osi-7-layer.svg){: w="800" h="400" }
_외우기보다 실습에서 만난 것과 연결해 두면 덜 헷갈린다_

`ping`은 되는데 웹 접속이 안 된다면 3계층까지는 정상이고, 4계층(포트·방화벽)이나 7계층(서비스)을 보면 된다. 계층을 알면 장애 범위를 이렇게 좁힐 수 있다.

각 계층에서 자주 쓰는 말도 정리해 두면 좋다.

- **NIC**: 랜카드. 물리적인 연결을 담당한다.
- **MAC 주소**: NIC에 붙은 고유 번호. 같은 네트워크 안에서 상대를 찾을 때 쓴다(2계층).
- **IP 주소**: 네트워크를 넘어 상대를 찾을 때 쓴다(3계층).
- **포트**: 한 서버 안에서 어느 프로그램으로 갈지 정한다(4계층). 0번부터 65535번까지 있다.

들어오는 방향은 인바운드(ingress), 나가는 방향은 아웃바운드(egress)라고 한다. AWS 보안 그룹을 설정할 때도 같은 용어가 나온다.

## 연결 확인하기

```bash
ip addr                  # 내 IP. ifconfig 대신 요즘은 ip 명령을 쓴다
ip route                 # 어느 길로 나가는지
ping -c 2 192.168.56.1   # 내 PC
ping -c 2 8.8.8.8        # 외부: IP로 통신이 되는가
ping -c 2 google.com     # 외부: 이름을 IP로 바꿀 수 있는가
```

`8.8.8.8`은 되는데 `google.com`이 안 된다면 네트워크가 아니라 **DNS** 문제다. DNS는 이름을 IP로 바꿔 주는 서비스이고, Google의 `8.8.8.8`과 KT의 `168.126.63.1`이 대표적인 공개 서버다.

### 게이트웨이는 하나만

다른 네트워크로 나가는 패킷은 **기본 게이트웨이**로 간다. 네트워크 카드가 여러 개인 모니터링 서버에서 이 부분이 꼬인 적이 있다.

```bash
ip route
# default via 10.0.2.2    dev enp0s3  proto dhcp   metric 100
# default via 10.10.10.1  dev enp0s9  proto static metric 102
# default via 192.169.0.1 dev enp0s10 proto static metric 103
```

`default`가 세 줄이다. metric이 낮은 첫 줄이 우선이지만, 그 카드가 끊기면 인터넷과 연결되지 않은 내부망으로 패킷을 보내게 된다. 세 번째 줄은 `192.168`을 `192.169`로 잘못 적은 오타이기도 했다. 내부망 카드에서 기본 게이트웨이를 없애 해결했다.

```bash
nmcli -f NAME,DEVICE con show      # 연결 이름과 장치 짝 확인
nmcli con mod "Profile 1" ipv4.gateway "" ipv4.never-default yes
nmcli con mod "Profile 2" ipv4.gateway "" ipv4.never-default yes
nmcli con up "Profile 1"; nmcli con up "Profile 2"

ip route | grep default
# default via 10.0.2.2 dev enp0s3 proto dhcp metric 100
```

같은 대역(`10.10.10.0/24`)과의 통신은 게이트웨이 없이도 되므로 내부 서버끼리는 그대로 연결된다.

## SSH로 접속하기

```bash
yum -y install openssh-server
systemctl start sshd
systemctl status sshd
```

실습 초반에는 편의를 위해 `/etc/ssh/sshd_config`에서 `PermitRootLogin yes`로 root 접속을 열었다.

> root 직접 접속은 실습용 설정이다. 운영 서버에서는 반드시 막아야 하고, 방법은 [Linux 12편](/posts/linux-12-sudo-ssh-security/)에 정리했다.
{: .prompt-warning }

MobaXterm과 PuTTY는 서버 IP와 세션 이름을 저장해 두면 다음부터 더블클릭으로 접속된다. MobaXterm에서는 `Alt`를 누른 채 드래그하면 줄 단위가 아니라 사각형 영역만 선택할 수 있어서 로그에서 특정 열만 복사할 때 유용했다.

### 처음 접속할 때 나오는 질문

```text
The authenticity of host '192.168.56.102' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no)?
```

처음 보는 서버라 진짜인지 확인할 수 없다는 뜻이다. `yes`를 누르면 서버의 공개키가 `~/.ssh/known_hosts`에 저장되고, 다음에 키가 달라지면 경고가 뜬다. 서버를 다시 설치하지 않았는데 이 경고가 나오면 누군가 중간에 끼어들었을 가능성을 의심해야 한다.

### 이름으로 접속하기

IP 대신 이름으로 접속하려면 모든 서버의 `/etc/hosts`에 서로를 등록한다.

```text
192.168.56.101  server1 server1.cloud.com
192.168.56.102  server2 server2.cloud.com
192.168.56.103  server3 server3.cloud.com
```
{: file="/etc/hosts" }

```bash
ssh root@server2
ssh root@server2.cloud.com
```

클러스터는 구성원끼리 이름으로 찾을 수 있어야 하므로, 나중에 Docker Swarm을 만들 때도 같은 작업을 한다.

## 정리

- 네트워크는 내부용과 외부용을 나누고, 기본 게이트웨이는 외부로 나가는 쪽 하나만 둔다.
- IP는 되고 이름이 안 되면 DNS를 본다.
- 통신이 안 되면 아래 계층부터 하나씩 확인한다. 받는 쪽 방화벽도 잊지 않는다.
