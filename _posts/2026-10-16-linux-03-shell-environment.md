---
title: "[Linux 3] vi와 셸 환경 다루기"
date: 2026-10-16 20:00:00 +0900
categories: [Linux, 리눅스 기초]
tags: [linux, bash, vi, alias, environment]
description: "vi, 리다이렉션, alias, 프롬프트와 환경 변수 설정의 적용 범위"
render_with_liquid: false
---

## 셸은 통역사다

사용자가 친 명령은 커널에 바로 전달되지 않는다. 그 사이에서 명령을 해석해 커널에 넘겨주는 프로그램이 **셸**이다. 계정마다 쓰는 셸은 `/etc/passwd`의 마지막 칸에 적혀 있다.

```bash
grep kevin /etc/passwd
# kevin:x:1000:1000:kevin:/home/kevin:/bin/bash
chsh kevin        # 셸 바꾸기
```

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

그 밖에 `[[`와 `]]`로 문서의 처음과 끝으로 이동할 수 있고, `:$`도 마지막 줄로 간다. `:w other.txt`는 다른 이름으로 저장한다. `%` 없이 `:s/tcp/korea/`만 쓰면 커서가 있는 줄에만 적용된다.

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

반대 방향인 `<`는 파일 내용을 명령의 입력으로 넣는다. 여러 줄을 바로 파일로 만들 때는 히어 도큐먼트가 편하다.

```bash
wc -l < /etc/passwd          # 파일을 입력으로

cat << 'EOF' > server.log    # EOF가 나올 때까지를 파일로
[INFO] Server started
[ERROR] Database connection timeout
EOF
```

### 결과를 날짜별 파일로 남기기

```bash
sar 2 10 > s1-sar-$(date '+%Y-%m-%d').txt
```

`$( )`는 안의 명령을 먼저 실행해 그 결과로 바꿔 넣는다. 매일 돌려도 파일이 덮어써지지 않아 이후 백업과 로그 실습에서 계속 쓴 방법이다.

## 설정이 어디까지 적용되는가

셸 설정은 **범위**를 먼저 생각해야 한다.

![시스템 레벨 안에 사용자 레벨, 그 안에 세션 레벨이 포함된 그림](/assets/img/posts/shell-scope.svg){: w="800" h="240" }
_설정 범위: 시스템 > 사용자 > 세션_

파일을 고친 뒤에는 `source ~/.bashrc`(또는 `. ~/.bashrc`)를 해야 지금 세션에 반영된다. `source`와 `.`은 같은 명령이다. 그리고 설정 파일은 고치기 전에 항상 백업해 둔다.

| 범위 | 파일 | 대상 |
| --- | --- | --- |
| 시스템 | `/etc/profile` | 모든 사용자의 환경 변수 |
| 시스템 | `/etc/bashrc` | 모든 사용자의 alias, 함수 |
| 사용자 | `~/.bash_profile` | 내가 로그인할 때 |
| 사용자 | `~/.bashrc` | 내가 셸을 열 때마다 |

파일 이름 앞에 `.`이 붙은 것은 숨김 파일이라 `ls -a`로 봐야 보인다.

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

### 같이 등록해 둔 alias

```bash
alias cp='cp -i'
alias mv='mv -i'
alias logtime='echo "[$(date +%T)] 현재 작업 디렉터리: $PWD"'
netport() { ss -ntlp | grep ":$1 "; }     # netport 80
```

`logtime`을 작은따옴표로 감싼 것이 중요하다. 큰따옴표로 감싸면 `$(date)`와 `$PWD`가 **등록하는 순간의 값**으로 굳어 버린다. 작은따옴표로 감싸면 실행할 때마다 새로 계산된다.

`netport`를 일반 사용자로 실행하면 포트는 보이지만 프로세스 이름은 나오지 않는다. 다른 사용자의 프로세스 정보는 root만 볼 수 있기 때문이다.

## 프롬프트 바꾸기

프롬프트 모양은 `PS1` 변수가 정한다.

```bash
echo $PS1
# [\u@\h \W]\$
PS1='(\t:\H-\w)\$ '
# (14:27:38:server1.cloud.com-~)$
```

| 기호 | 의미 |
| --- | --- |
| `\u` | 사용자 이름 |
| `\h`, `\H` | 호스트명 (짧게 / 전체) |
| `\w`, `\W` | 현재 경로 (전체 / 마지막만) |
| `\t` | 24시간제 시각 |
| `\$` | root면 `#`, 아니면 `$` |

이대로는 창을 닫으면 사라진다. `~/.bash_profile`에 `export PS1='...'`로 적고 `source ~/.bash_profile`을 하면 계속 유지된다. 여러 서버를 오갈 때 시각과 호스트명이 프롬프트에 보이면 엉뚱한 서버에서 명령을 치는 실수가 줄어든다.

## 환경 변수

```bash
env | grep -i path     # -i는 대소문자 무시
echo $PATH
```

환경 변수 이름은 대문자로 쓰는 것이 관례다. `export`를 붙이면 지금 셸에서 실행하는 자식 프로세스에도 값이 전달된다.

## history

```bash
history          # 지금까지 친 명령 (기본 1000개)
!181             # 181번 명령 다시 실행
```

기록은 세션의 메모리에 있다가 로그아웃할 때 `~/.bash_history`에 저장된다. 명령에 비밀번호를 직접 쓰면 여기에 그대로 남으므로 주의한다.

## 정리

- `>`와 `>>`를 구분하고, 중요한 파일은 `chattr +i`로 보호한다.
- 설정은 세션 / 사용자 / 시스템 중 어디에 적용할지 먼저 정한다.
- 설정 파일을 고치기 전에는 백업하고, 고친 뒤에는 `source`로 반영한다.
