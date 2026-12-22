---
title: "[Linux 5] 부팅부터 계정, sudo, SSH 보안까지"
date: 2026-10-27 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, boot, account, sudo, ssh, security]
description: "부팅 과정, 사용자·그룹 관리, sudo로 최소 권한 주기, SSH 접속 강화"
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

## sudo로 필요한 만큼만

root를 공유하는 대신 필요한 명령만 허용한다. 설정은 `/etc/sudoers`를 직접 고치지 않고 `/etc/sudoers.d/`에 팀별 파일로 나누는 편이 관리하기 쉽다.

```text
Cmnd_Alias OPS_SERVICES = /usr/bin/systemctl restart httpd, /usr/bin/systemctl status httpd

%ops_team ALL=(root) OPS_SERVICES
```
{: file="/etc/sudoers.d/ops_dept" }

```bash
chmod 0440 /etc/sudoers.d/ops_dept
visudo -c     # 문법 검사
```

이제 운영팀은 `httpd` 재시작은 할 수 있지만 중지는 할 수 없다. 실습에서는 정의하지 않은 별칭을 규칙에 적어 `visudo -c`가 잡아냈다. 문법이 깨지면 sudo 자체를 못 쓸 수 있으니 저장 후 검사는 필수다.

에러 로그만 보면 되는 QA 담당자에게는 명령 하나만 열어 준다.

```text
enzo ALL=(root) NOPASSWD: /bin/cat /var/log/httpd/error_log
```

## SSH 접속 강화

Telnet은 내용을 평문으로 보내고 SSH는 암호화한다. SSH를 쓰더라도 기본 설정 그대로는 자동화된 공격에 계속 노출된다.

```text
Port 2222                  # 기본 포트를 노리는 자동 스캔 줄이기
PermitRootLogin no         # root 직접 접속 금지
PasswordAuthentication no  # 키로만 접속
MaxAuthTries 3             # 시도 횟수 제한
LoginGraceTime 10s         # 로그인 대기 시간
```
{: file="/etc/ssh/sshd_config" }

> 비밀번호 로그인을 끄기 전에 SSH 키 접속이 되는지 먼저 확인하고, 기존 창은 닫지 않은 채 새 창으로 테스트한다. 포트를 바꿀 때는 방화벽과 SELinux에도 새 포트를 허용해야 한다.
{: .prompt-danger }

포트 변경은 스캔을 줄여 줄 뿐이다. 실제 방어는 키 인증과 root 차단이 맡는다.

`su`로 root가 될 수 있는 사람도 제한할 수 있다. `/etc/pam.d/su`에서 `pam_wheel.so` 줄의 주석을 풀면 `wheel` 그룹 구성원만 `su`를 쓸 수 있다.

## 접속 기록 확인

| 명령 | 내용 | 읽는 파일 |
| --- | --- | --- |
| `w`, `who` | 지금 접속한 사용자 | `/var/run/utmp` |
| `last` | 접속 성공 기록 | `/var/log/wtmp` |
| `lastb` | 접속 **실패** 기록 | `/var/log/btmp` |

시스템 계정에 로그인 흔적이 있거나 `lastb`가 갑자기 늘면 침입 시도를 의심한다.
