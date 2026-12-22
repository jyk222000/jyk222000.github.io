---
title: "[Linux 11] 부팅 과정과 사용자·그룹 관리"
date: 2026-10-26 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, boot, systemd, account, group]
description: "부팅 순서와 root 암호 복구, 계정 파일의 구조, 그룹 설계 실습"
render_with_liquid: false
---

## 부팅 과정

![전원부터 systemd target까지의 부팅 순서](/assets/img/posts/boot-flow.svg){: w="800" h="170" }
_BIOS 기준 부팅 순서_

`/boot`나 `/var/log`를 별도 파티션으로 나누는 이유도 여기에 있다. 로그가 쌓여 디스크가 가득 차더라도 부팅에 필요한 영역은 지킬 수 있다.

| 런레벨 | systemd target | 용도 |
| --- | --- | --- |
| 0 | poweroff | 종료 |
| 1 | rescue | 단일 사용자. root 암호 복구 등 |
| 3 | multi-user | 콘솔 다중 사용자 (서버 기본) |
| 5 | graphical | GUI |
| 6 | reboot | 재부팅 |

```bash
systemctl get-default
systemctl set-default multi-user.target   # 서버라면 GUI 없이
shutdown -h +2 "2분 뒤 점검합니다"          # 접속자에게 알리고 종료, 취소는 shutdown -c
```

### 부팅 단계별로 하는 일

1. **BIOS/UEFI**: 하드웨어를 점검하고 부팅할 디스크를 찾는다.
2. **MBR**: 디스크의 첫 부분. 부트로더의 위치가 적혀 있다.
3. **GRUB2**: 어떤 커널로 시작할지 고르고 메모리에 올린다. 설정은 `/boot/grub2/grub.cfg`에 있다.
4. **커널**: 드라이버를 올리고 루트 파일 시스템을 마운트한다.
5. **systemd**: 첫 번째 프로세스(PID 1). 나머지 서비스를 띄운다.

```bash
dmesg | less        # 부팅 중 커널 메시지
uname -r            # 커널 버전
# 6.12.0-211.66.1.el10_2.x86_64
```

### root 비밀번호를 잊었을 때

콘솔에 직접 접근할 수 있다면 복구할 수 있다. RHCSA 시험에도 나오는 절차다.

1. 재부팅하고 GRUB 메뉴에서 `e`를 누른다.
2. `linux`로 시작하는 줄 끝에 `rd.break`를 붙이고 `Ctrl+x`로 부팅한다.
3. 나타난 셸에서 비밀번호를 바꾼다.

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel      # SELinux 라벨 다시 붙이기
exit; exit
```

거꾸로 말하면 콘솔을 만질 수 있는 사람은 누구나 root가 될 수 있다. 서버실 출입 통제 같은 **물리적 보안**이 기술적 보안만큼 중요한 이유다.

## 계정 정보는 어디에 있나

![/etc/passwd 한 줄을 구성하는 일곱 개 필드](/assets/img/posts/passwd-fields.svg){: w="800" h="215" }
_/etc/passwd의 구조_

| 파일 | 역할 |
| --- | --- |
| `/etc/passwd` | 계정 기본 정보 (누구나 읽을 수 있음) |
| `/etc/shadow` | 암호 해시와 만료 정책 |
| `/etc/group` | 그룹과 소속 |
| `/etc/login.defs`, `/etc/default/useradd` | 계정 생성 기본값 |
| `/etc/skel` | 새 홈 디렉터리에 복사되는 파일 |

같은 비밀번호를 써도 `shadow`의 해시가 서로 다른 이유는 계정마다 **솔트(salt)**라는 임의 값을 섞어 해시하기 때문이다.

### 계정 잠금

퇴사, 휴직, 계약 종료 등으로 쓰지 않는 계정은 바로 잠근다.

```bash
usermod -L kevin     # 잠금: shadow의 해시 앞에 ! 가 붙는다
passwd -S kevin      # 상태 확인 (L 또는 LK = 잠김)
usermod -U kevin     # 해제
```

이 잠금은 비밀번호 로그인만 막는다. SSH 키로 들어오는 것까지 막으려면 `usermod -e 1 kevin`처럼 계정 자체를 만료시킨다.

필드를 하나씩 보면 이렇다.

- UID는 0이 root, 1–999가 시스템 계정, 1000부터가 일반 사용자다.
- 시스템 계정의 셸은 `/sbin/nologin`이라 로그인할 수 없다.
- 이름이 무엇이든 **UID가 0이면 root**다. `useradd -o -u 0`처럼 UID를 중복으로 만드는 옵션은 위험하다.

다섯 번째 칸은 설명이다. `chfn`으로 이름, 부서, 연락처를 넣어 두면 어떤 계정이 계속 로그인에 실패할 때 누구에게 연락할지 바로 알 수 있다. 다만 `/etc/passwd`는 누구나 읽을 수 있으니 개인 전화번호 같은 정보는 넣지 않는 편이 좋다.

### shadow 한 줄 읽기

```text
kevin:$y$j9T$<솔트>$<해시>:20749:0:99999:7:::
```

| 칸 | 의미 |
| --- | --- |
| `$y$` | 해시 방식 (yescrypt) |
| `20749` | 마지막 변경일 (1970-01-01부터 센 날수) |
| `0` / `99999` | 최소 / 최대 사용 기간(일) |
| `7` | 만료 며칠 전부터 경고할지 |

해시 칸이 `!`로만 되어 있으면 아직 비밀번호를 정하지 않은 계정이다. 이런 계정과 비밀번호가 아예 빈 계정을 주기적으로 찾아 정리한다.

```bash
awk -F: '$2 ~ /^!+$/ {print $1}' /etc/shadow     # 비밀번호 미설정
awk -F: '$2 == ""    {print $1}' /etc/shadow     # 비밀번호 없음 (즉시 조치)
```

### 새 사용자에게 공통 파일 나눠 주기

`/etc/skel`에 넣어 둔 파일은 계정을 만들 때 홈 디렉터리로 복사된다. 사내 규정을 담은 `README`나 공통 `.bashrc`를 넣어 두면 된다. 이미 있는 계정에는 적용되지 않는다.

### 계정 지우기

```bash
userdel dzuser1            # 계정만 삭제. 홈 디렉터리는 남는다
userdel -r dzuser1         # 홈 디렉터리까지 삭제
find / -nouser -ls 2>/dev/null    # 주인 없는 파일 찾기
```

주인 없는 파일을 그대로 두면, 나중에 같은 UID로 만든 다른 사용자가 그 파일의 주인이 된다. 지우기 전에 목록을 남겨 두고 처리한다.

## 비밀번호 정책

`/etc/login.defs`는 사용 기간 같은 기본값을, `/etc/security/pwquality.conf`는 복잡도를 정한다.

```text
minlen = 12       # 최소 길이
minclass = 3      # 대문자, 소문자, 숫자, 특수문자 중 몇 종류
maxrepeat = 3     # 같은 글자 연속 허용 횟수
```
{: file="/etc/security/pwquality.conf" }

일반 사용자가 규칙에 어긋나는 비밀번호를 넣으면 거절되지만, root가 `passwd`로 바꿔 줄 때는 경고만 나오고 그대로 적용된다. 관리자가 임시로 쉬운 비밀번호를 정해 줬다면 `chage -d 0 사용자`로 다음 로그인 때 반드시 바꾸게 한다.

## 그룹 설계 실습

관리자, 분석, 결제 세 팀이 있고 일부 인원은 다른 팀 업무도 돕는 상황이다.

```bash
groupadd -g 5001 Admin
groupadd -g 6001 Analysts
groupadd -g 7001 Payment

useradd -u 6002 -g Analysts Ana
useradd -u 6003 -g Analysts -G Payment Shirley   # 소속은 분석팀, 결제팀도 지원
id Shirley
# uid=6003(Shirley) gid=6001(Analysts) groups=6001(Analysts),7001(Payment)
```

`-g`는 기본 그룹, `-G`는 보조 그룹이다. 기존 사용자에게 그룹을 추가할 때는 `usermod -aG`처럼 **`-a`를 꼭 붙인다.** 빼면 기존 보조 그룹이 모두 사라진다.

### 팀 공유 폴더 만들기

개발팀은 자유롭게 쓰고, 관리자팀도 접근하는 폴더를 만들었다.

```bash
chown :dev_team /project_files
chmod 2770 /project_files                              # 2 = SGID
setfacl -m g:admin_team:rwx /project_files             # 관리자팀 추가
setfacl -d -m g:admin_team:rwx /project_files          # 새로 생길 파일에도 적용
```

SGID가 없으면 새 파일이 만든 사람의 기본 그룹을 갖게 되어 팀원이 못 쓰는 일이 생긴다.

실제로 어떻게 들어갔는지 `/etc/group`에서 확인하면 이렇다.

```bash
grep -E 'Admin|Analysts|Payment' /etc/group
# Admin:x:5001:Abel
# Analysts:x:6001:
# Payment:x:7001:Shirley
```

분석팀 줄이 비어 있어 이상해 보이지만 정상이다. `/etc/group`에는 **보조 그룹**으로 속한 사람만 적히고, 기본 그룹은 `/etc/passwd`의 GID 칸에 있다. 그래서 소속은 `id` 명령으로 확인하는 편이 정확하다.

### 읽기 전용 폴더도 함께

마케팅팀은 읽기만 하고 관리자팀은 쓸 수 있는 보고서 폴더는 이렇게 만들었다.

```bash
chown :marketing_team /reports
chmod 2750 /reports                           # 그룹은 읽기만
setfacl -m g:admin_team:rwx /reports          # 관리자팀은 쓰기까지
getfacl /reports
# user::rwx
# group::r-x
# group:admin_team:rwx
# mask::rwx
# other::---
```

실습 문제를 처음 풀 때 `chown`과 `setfacl`에서 막혔다. "기본 소유 그룹은 `chown`과 `chmod`로, 예외는 `setfacl`로"라고 역할을 나눠 생각하니 정리됐다.
