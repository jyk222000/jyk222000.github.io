---
title: "[Linux 2] 셸 다루기와 웹 서버 띄우기"
date: 2026-10-19 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, bash, alias, apache, firewalld]
description: "vi, 리다이렉션, alias, 셸 스크립트를 익히고 Apache 웹 서버를 방화벽 너머로 공개하기까지"
render_with_liquid: false
---

## 자주 쓴 vi 명령

| 명령 | 동작 |
| --- | --- |
| `:set nu` / `:set nonu` | 줄 번호 켜기 / 끄기 |
| `:100` | 100번째 줄로 이동 |
| `/tcp`, `?tcp` | 아래로 / 위로 검색 (`n`은 다음) |
| `u` | 되돌리기 |
| `:10,20w part.txt` | 10–20줄만 다른 파일로 저장 |
| `:%s/tcp/korea/g` | 문서 전체에서 모두 바꾸기 |
| `:%s/tcp/korea/gc` | 하나씩 확인하며 바꾸기 |

`%`는 문서 전체, `g`는 한 줄 안의 모든 일치를 뜻한다. `g`를 빼면 줄마다 처음 하나만 바뀐다.

## `>`는 위험하다

```bash
date > today    # 덮어쓰기: 기존 내용은 복구할 수 없다
date >> today   # 이어 쓰기: 로그처럼 쌓이는 파일에 사용
```

실수로 덮어쓰는 일을 막는 방법은 두 가지다.

```bash
set -o noclobber       # 현재 세션에서 > 로 덮어쓰기 금지 (해제는 +o)

chattr +i attr-test    # 특정 파일만 변경 불가로 만들기 (해제는 -i)
lsattr attr-test
# ----i---------e------- attr-test
```

`noclobber`는 세션 전체에 걸리고, `chattr +i`는 파일 하나에만 걸린다. `+i`가 붙은 파일은 root도 수정하거나 지울 수 없다.

## 설정이 어디까지 적용되는가

셸 설정은 **범위**를 먼저 생각해야 한다.

![시스템 레벨 안에 사용자 레벨, 그 안에 세션 레벨이 포함된 그림](/assets/img/posts/shell-scope.svg){: w="800" h="240" }
_설정 범위: 시스템 > 사용자 > 세션_

파일을 고친 뒤에는 `source ~/.bashrc`(또는 `. ~/.bashrc`)를 해야 지금 세션에 반영된다. `source`와 `.`은 같은 명령이다. 그리고 설정 파일은 고치기 전에 항상 백업해 둔다.

## alias

긴 명령에 별명을 붙이는 기능이다.

```bash
alias rm='rm -i'
alias mess-log='tail -f /var/log/messages'
```

프로세스를 찾는 alias는 이렇게 만들었다.

```bash
alias pschk='ps -ef | grep -v grep | grep'
pschk sshd
```

`grep -v grep`은 방금 실행한 `grep` 자신이 목록에 나오는 것을 걸러 낸다.

> 수업에서는 `grep $procname`처럼 변수를 넣었는데, 사실 alias는 인자를 받지 못한다. `$procname`이 비어 있어서 뒤에 쓴 `sshd`가 그대로 이어 붙어 동작한 것이다. 인자를 제대로 받으려면 함수로 만든다.
{: .prompt-info }

```bash
pschk() { ps -ef | grep -v grep | grep -i -- "$1"; }
```

alias에 너무 익숙해지면, alias가 없는 다른 서버나 복구 모드에서 당황할 수 있다. 원래 명령도 알고 있어야 한다.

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

## 정리

- `>`와 `>>`를 구분하고, 중요한 파일은 `chattr +i`로 보호한다.
- 설정은 세션 / 사용자 / 시스템 중 어디에 적용할지 먼저 정한다.
- 서버 안에서 되고 밖에서 안 되면 방화벽부터 확인한다.
