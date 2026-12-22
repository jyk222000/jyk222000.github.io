---
title: "[Linux 7] 권한과 특수 권한, ACL"
date: 2026-10-21 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, permission, umask, suid, acl]
description: "chmod와 umask, SUID가 필요한 이유, ACL로 특정 사용자에게만 권한 주기"
render_with_liquid: false
---

## 인증과 인가

- **인증(AuthN)**: 누구인지 확인한다. 로그인.
- **인가(AuthZ)**: 무엇을 할 수 있는지 정한다. 권한.

권한은 업무에 필요한 만큼만 준다. 이것이 **최소 권한 원칙(PoLP)**이다.

클라우드의 **IAM**(Identity and Access Management)도 이름 그대로 이 두 가지를 다루는 서비스다.

## 권한 표시 읽기

![drwxr-x--- 를 종류, 소유자, 그룹, 기타로 나눠 읽는 그림](/assets/img/posts/permission-bits.svg){: w="800" h="230" }
_r=4, w=2, x=1을 더해 한 자리 숫자로 쓴다_

## chmod

| 대상 | 권한 | 이유 |
| --- | --- | --- |
| 관리자 전용 스크립트 | `700` | 나만 읽고 쓰고 실행 |
| 웹 디렉터리 | `755` | 누구나 들어올 수 있어야 함 |
| 웹 문서 | `644` | 누구나 읽고, 수정은 소유자만 |

디렉터리의 `x`는 실행이 아니라 **들어갈 수 있는 권한**이다. 그래서 파일과 디렉터리는 권한을 따로 줘야 하고, `find`를 쓰면 한 번에 나눠 처리할 수 있다.

```bash
find /opt/webroot -type d -exec chmod 755 {} \;
find /opt/webroot -type f -exec chmod 644 {} \;
```

새 파일의 기본 권한은 `umask`가 정한다. 값이 022면 파일은 666에서 022를 뺀 644, 디렉터리는 755가 된다. 정확히는 뺄셈이 아니라 해당 비트를 끄는 방식이라, 077이어도 음수가 되지 않고 600이 된다.

### 기호로 바꾸기

```bash
chmod +x file          # 모두에게 실행 권한 (umask의 영향을 받는다)
chmod u+x,g+x file     # 소유자와 그룹에만
chmod o-rwx file       # 기타 사용자의 권한 모두 제거
chmod -R 700 dir       # 하위까지 모두
```

숫자는 전체를 한 번에 정하고, 기호는 필요한 부분만 바꾼다. `-R`은 파일에도 `x`를 붙여 버릴 수 있어서 웹 폴더처럼 파일과 디렉터리의 권한이 달라야 하는 곳에는 위의 `find` 방식을 쓴다. 대문자 `X`를 쓰는 방법도 있다. `chmod -R u=rwX,go=rX webroot`는 디렉터리에만 `x`를 준다.

### 배포 스크립트 잠그기

다른 사람이 읽지도, 고치지도 못해야 하는 스크립트의 권한을 단계별로 바꿔 봤다.

```bash
chmod 000 deploy.sh        # 모두 차단. root가 아니면 소유자도 읽을 수 없다
chmod u+rwx deploy.sh      # 소유자에게만 → 700
ls -l deploy.sh
# -rwx------. 1 root root 178 deploy.sh
```

여기서 `chmod +x`를 하면 그룹과 기타에도 실행 권한이 붙어 `711`이 된다. 소유자에게만 주려면 `u+x`로 대상을 꼭 적는다.

## umask 계산해 보기

| umask | 파일 (666 기준) | 디렉터리 (777 기준) |
| --- | --- | --- |
| `022` | 644 | 755 |
| `027` | 640 | 750 |
| `077` | 600 | 700 |

값이 커질수록 새 파일의 권한이 줄어 더 안전해진다. 파일의 시작값이 777이 아니라 666인 이유는 새로 만든 파일이 곧바로 실행되지 않게 하기 위해서다.

## 특수 권한: passwd 명령의 비밀

일반 사용자가 비밀번호를 바꾸면 `/etc/shadow`가 수정된다. 그런데 이 파일의 권한은 `----------`이다. 어떻게 가능할까?

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x. 1 root root 91424 Feb 23 2026 /usr/bin/passwd
```

소유자 실행 자리에 `x` 대신 `s`(**SUID**)가 있다. SUID가 붙은 파일은 누가 실행하든 **파일 소유자의 권한으로** 동작한다. `passwd`의 소유자는 root이므로 실행되는 동안 root 권한을 갖고, root는 권한 표시와 상관없이 `shadow`를 수정할 수 있다.

| 특수 권한 | 숫자 | 효과 |
| --- | --- | --- |
| SUID | 4000 | 실행하는 동안 소유자 권한 |
| SGID | 2000 | 디렉터리에 주면 새 파일이 그 그룹을 물려받음 |
| Sticky bit | 1000 | 공용 폴더(`/tmp`)에서 자기 파일만 삭제 가능 |

SUID는 편리하지만 잘못 붙으면 권한 상승 통로가 된다. [Linux 6편](/posts/linux-06-grep-find-path/)의 `find` 명령으로 주기적으로 점검하는 이유다.

### 특정 사용자에게만 권한을 주려면: ACL

`chmod`는 소유자·그룹·기타 세 갈래로만 나눌 수 있다. 한 명에게만 따로 권한을 주려면 ACL을 쓴다.

```bash
setfacl -m u:kevin:rx /reports
getfacl /reports
```

### SUID를 직접 만들어 보기

root만 쓸 수 있는 파일에 기록을 남기는 작은 C 프로그램을 만들고 `4755`를 줬다.

```bash
gcc -o update_log update_log.c
chown root:root update_log
chmod 4755 update_log
ls -l update_log
# -rwsr-xr-x. 1 root root 17104 update_log
```

일반 사용자 kevin이 실행하면 root 소유 파일에 이런 줄이 추가된다.

```text
Updated by kevin (UID: 1000) at Wed Oct 21 11:01:46 2026
```

프로그램이 알고 있는 "실제 사용자"는 kevin이지만 파일을 쓰는 순간의 권한은 root다. 그래서 SUID 프로그램에 허점이 있으면 누구나 root처럼 행동할 수 있게 된다. 참고로 셸 스크립트에는 SUID를 줘도 Linux가 무시한다.

### Sticky bit

```bash
ls -ld /tmp
# drwxrwxrwt. 19 root root 4096 /tmp
```

마지막 글자가 `t`다. 누구나 파일을 만들 수 있지만 남의 파일은 지울 수 없다. 누구나 쓸 수 있는 곳이라 공격자가 파일을 숨겨 두는 장소로도 쓰이므로, 낯선 실행 파일이 없는지 점검 대상에 넣는다.

### ACL 더 써 보기

```bash
setfacl -m g:admin_team:rwx /reports      # 그룹 추가
setfacl -d -m g:admin_team:rwx /reports   # 앞으로 생길 파일에도 (default ACL)
setfacl -x u:kevin /reports               # 한 항목만 제거
setfacl -b /reports                       # 모두 제거
ls -ld /reports
# drwxr-xr-x+ 2 root root 4096 /reports
```

권한 끝에 `+`가 붙어 있으면 ACL이 설정된 것이다. 이때 가운데 그룹 자리에 보이는 값은 실제 그룹 권한이 아니라 **mask**(ACL로 줄 수 있는 최대 권한)이므로, 정확한 권한은 `getfacl`로 확인한다.
