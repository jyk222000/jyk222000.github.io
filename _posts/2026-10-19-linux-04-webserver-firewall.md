---
title: "[Linux 4] 웹 서버와 방화벽, 첫 셸 스크립트"
date: 2026-10-19 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, apache, systemd, firewalld, shell-script]
description: "Apache를 띄우고 방화벽을 열고, 반복 작업을 셸 스크립트로 묶기"
render_with_liquid: false
---

## Apache 웹 서버 띄우기

```bash
yum -y install httpd
systemctl start httpd
curl localhost:80     # 서버 안에서는 응답이 온다
```

그런데 Windows 브라우저에서는 열리지 않았다. 서비스는 떠 있지만 방화벽이 외부 요청을 막고 있기 때문이다.

![브라우저 요청이 firewalld 규칙을 거쳐 httpd로 가는 흐름](/assets/img/posts/firewall-web-request.svg){: w="800" h="210" }
_안에서는 되는데 밖에서 안 되면 방화벽을 본다_

```bash
ss -ntlp | grep :80                          # 80번 포트가 LISTEN 중인지 확인
firewall-cmd --add-port=80/tcp --permanent   # 영구 규칙 추가
firewall-cmd --reload                        # 적용
firewall-cmd --list-all                      # 확인
```

`--permanent`로 추가한 규칙은 `--reload`를 해야 실제로 적용된다. **설정 → 리로드 → 확인** 세 단계를 한 묶음으로 기억하면 된다.

### 부팅할 때 자동 시작

```bash
systemctl enable httpd       # 부팅 시 자동 실행
systemctl is-enabled httpd
```

`start`는 지금 켜는 것이고 `enable`은 다음 부팅부터 켜는 것이다. 둘 다 하려면 `systemctl enable --now httpd`를 쓴다.

### 규칙 지우기

```bash
firewall-cmd --remove-port=80/tcp --permanent
firewall-cmd --reload
```

다시 막으면 브라우저에서 바로 접속이 끊긴다. 열고 막기를 반복해 보면 방화벽이 어디에서 작동하는지 확실히 알 수 있다.

Linux 방화벽의 실제 필터링은 커널의 netfilter가 한다. `iptables`, `nftables`, `firewall-cmd`는 그 규칙을 사람이 다루기 쉽게 만든 도구들이다.

## 웹 페이지 바꾸기

Apache가 보여 주는 파일은 `/var/www/html`에 있다.

```bash
echo '<h1>Welcome to My Server</h1>' > index.html
cp index.html /var/www/html/index.html
```

CSS와 이미지가 있는 페이지는 WinSCP로 폴더째 옮긴 뒤 복사했다.

```bash
cd 'What is your motto'      # 이름에 공백이 있으면 따옴표로 감싼다
cp -r * /var/www/html        # -r: 하위 디렉터리까지
```

## Apache 프로세스 들여다보기

```bash
ps -ef | grep -v grep | grep httpd
# root    97193      1  0 13:05 ?  00:00:00 /usr/sbin/httpd -DFOREGROUND
# apache  97194  97193  0 13:05 ?  00:00:00 /usr/sbin/httpd -DFOREGROUND
# apache  97195  97193  0 13:05 ?  00:00:00 /usr/sbin/httpd -DFOREGROUND
#           PID   PPID
```

첫 줄이 부모다. PPID가 1이니 `systemd`가 띄운 것이고, 나머지는 부모(97193)가 만든 자식들이다. 부모는 1024번 아래 포트인 80번을 열어야 해서 root로 실행되고, 실제 요청을 받는 자식들은 권한이 낮은 `apache` 계정으로 실행된다. 웹 요청 처리 중에 문제가 생겨도 피해를 줄이려는 설계다.

## 반복 작업은 스크립트로

포트를 열 때마다 명령을 세 번 치는 대신 스크립트로 묶었다.

```bash
#!/bin/bash
read -p 'port: ' port
read -p 'protocol [tcp|udp]: ' protocol

firewall-cmd --permanent --add-port="$port/$protocol"
firewall-cmd --reload
firewall-cmd --list-all
```
{: file="fw_enable.sh" }

```bash
chmod 744 fw_enable.sh   # 소유자에게 실행 권한
./fw_enable.sh
```

첫 줄의 `#!/bin/bash`는 이 파일을 어떤 프로그램으로 실행할지 알려 주는 표시(셔뱅)다.

서비스를 등록하는 스크립트에서는 `systemctl deamon-reload`라고 적어 `Unknown command verb` 오류를 만났다. 올바른 철자는 **daemon**이다. 수업 내내 가장 자주 낸 오타였다.

### 여는 스크립트와 닫는 스크립트

닫는 스크립트는 `--add-port`를 `--remove-port`로 바꾸면 된다. 둘을 하나로 합치면 관리하기 더 쉽다.

```bash
#!/bin/bash
# 사용법: fw.sh add|remove 80 tcp
action=$1; port=$2; protocol=${3:-tcp}

if [[ ! $action =~ ^(add|remove)$ || ! $port =~ ^[0-9]+$ ]]; then
  echo "사용법: $0 add|remove 포트 [tcp|udp]" >&2
  exit 1
fi

firewall-cmd --permanent --"$action"-port="$port/$protocol" \
  && firewall-cmd --reload \
  && firewall-cmd --list-ports
```
{: file="fw.sh" }

> 실습 중 SSH 서비스와 22번 포트를 함께 제거해 본 적이 있다. 이미 연결된 세션은 유지되지만 **새 접속은 막힌다.** 원격 서버에서는 SSH 규칙을 절대 먼저 지우지 않는다.
{: .prompt-danger }

### 서비스 등록 스크립트

```bash
#!/bin/bash
read -rp 'service: ' name

systemctl daemon-reload            # 유닛 파일이 바뀌었을 때 다시 읽기
systemctl enable --now "$name"     # 시작 + 부팅 시 자동 시작
systemctl --no-pager status "$name"
```
{: file="start-proc.sh" }

## 정리

- 서버 안에서 되고 밖에서 안 되면 방화벽부터 확인한다.
- 방화벽은 설정 → 리로드 → 확인을 한 묶음으로 한다.
- 두 번 이상 반복한 작업은 스크립트로 만들고, 입력값은 검사한다.
