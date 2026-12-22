---
title: "[Linux 12] sudo와 SSH로 서버 접근 통제하기"
date: 2026-10-27 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, sudo, ssh, pam, security]
description: "sudo 실습 네 가지로 배우는 최소 권한, SSH 키 접속과 su 제한"
render_with_liquid: false
---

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

### 단계별 실습

권한을 좁혀 가며 네 가지를 해 봤다.

| 대상 | 허용 범위 | 평가 |
| --- | --- | --- |
| 운영팀 bruno | `ALL=(ALL) ALL` | 사실상 root. 꼭 필요한 관리자에게만 |
| 개발팀 robin | `httpd` 재시작 | 업무에 필요한 명령 하나 |
| QA enzo | 에러 로그 읽기 | 파일 하나를 읽기만 |
| ops_team 그룹 | 명령 묶음(별칭) | 사람이 바뀌어도 규칙은 그대로 |

```text
robin  ALL=(root) /usr/bin/systemctl restart httpd
```

```bash
su - robin
systemctl restart httpd           # sudo 없이: 관리자 인증을 요구한다
sudo systemctl restart httpd      # 허용된 명령: 성공
sudo -l                           # 내가 쓸 수 있는 명령 목록
```

허용되지 않은 명령을 시도하면 거절되고 기록이 남는다.

```text
Sorry, user tom is not allowed to execute '/bin/systemctl stop httpd' as root on server1.cloud.com.
```

```bash
grep sudo /var/log/secure         # 누가 언제 무엇을 실행했는지
```

root 계정을 함께 쓰면 누가 한 일인지 알 수 없다. sudo는 권한을 나누는 도구이면서 **기록을 남기는 도구**이기도 하다.

> 허용할 명령을 고를 때는 그 안에서 셸을 열 수 있는지 확인한다. `vi`, `less`, `find` 같은 명령을 sudo로 허용하면 그 안에서 root 셸을 띄울 수 있다. 수업에서 허용했던 `journalctl`도 결과를 `less`로 보여 주므로 같은 문제가 있다.
{: .prompt-warning }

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

### SSH 키 만들기

![개인키는 내 PC에, 공개키는 서버의 authorized_keys에 두고 서명으로 인증하는 과정](/assets/img/posts/ssh-key-auth.svg){: w="800" h="260" }
_개인키는 한 번도 네트워크를 지나가지 않는다_

```bash
ssh-keygen -t ed25519                 # 키 한 쌍 생성
ssh-copy-id kevin@server2             # 공개키를 서버에 등록
ssh kevin@server2                     # 비밀번호 없이 접속
```

| 파일 | 내용 | 권한 |
| --- | --- | --- |
| `~/.ssh/id_ed25519` | 개인키. 절대 공유하지 않는다 | 600 |
| `~/.ssh/id_ed25519.pub` | 공개키 | 644 |
| `~/.ssh/authorized_keys` | 접속을 허용할 공개키 목록 (서버 쪽) | 600 |

권한이 너무 열려 있으면 SSH가 키를 무시한다. 키를 등록했는데 계속 비밀번호를 묻는다면 권한부터 본다. 서버끼리 키를 등록해 두면 `scp`도 비밀번호 없이 되므로 cron 백업 자동화에 꼭 필요하다.

### 포트를 바꿀 때 함께 할 일

```bash
semanage port -a -t ssh_port_t -p tcp 2222     # SELinux에 새 포트 등록
firewall-cmd --permanent --add-port=2222/tcp
firewall-cmd --reload
sshd -t                                         # 설정 문법 검사
systemctl restart sshd
ssh -p 2222 kevin@server1                       # 새 창에서 확인
```

## su 제한

`su`로 root가 될 수 있는 사람도 줄일 수 있다. PAM은 여러 프로그램의 인증 방식을 한곳에서 관리하는 구조이고, 프로그램별 설정이 `/etc/pam.d/`에 있다.

```text
auth    required    pam_wheel.so use_uid
```
{: file="/etc/pam.d/su" }

이 줄의 주석을 풀면 `wheel` 그룹에 속한 사람만 `su`를 쓸 수 있다. wheel에 있는 kevin은 되고, 없는 jeff는 비밀번호를 맞게 입력해도 거절된다.

```bash
usermod -aG wheel jeff      # jeff도 허용하려면
```

## 접속 기록 확인

| 명령 | 내용 | 읽는 파일 |
| --- | --- | --- |
| `w`, `who` | 지금 접속한 사용자 | `/var/run/utmp` |
| `last` | 접속 성공 기록 | `/var/log/wtmp` |
| `lastb` | 접속 **실패** 기록 | `/var/log/btmp` |

시스템 계정에 로그인 흔적이 있거나 `lastb`가 갑자기 늘면 침입 시도를 의심한다.

`lastlog`는 계정별 마지막 접속을 보여 준다. `bin`, `daemon` 같은 시스템 계정은 항상 `Never logged in`이어야 정상이다.
