---
title: "[Linux 13] 패키지와 저장소, MariaDB 설치"
date: 2026-10-27 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, rpm, dnf, repository, mariadb]
description: "rpm과 dnf의 차이, 국내 미러와 폐쇄망 저장소, MariaDB 설치와 원격 접속"
render_with_liquid: false
---

## 패키지 설치 방법 세 가지

| 방법 | 특징 |
| --- | --- |
| 소스 컴파일 | `./configure` → `make` → `make install`. 옵션을 세밀하게 조정 |
| `rpm` | 파일 하나를 설치. 의존성은 직접 해결 |
| `dnf` / `yum`, `apt` | 저장소에서 의존성까지 자동 설치 |

```bash
rpm -qa | grep sysstat    # 설치 여부
rpm -ql sysstat           # 설치된 파일 목록
rpm -qi sysstat           # 패키지 정보
```

### 버전 고정

운영 서버에서 무심코 `dnf update`를 하면 협의된 버전이 바뀔 수 있다. 중요한 패키지는 고정해 둔다.

```bash
dnf -y install python3-dnf-plugin-versionlock
dnf versionlock add httpd
dnf versionlock list
```

단, 고정한 패키지는 보안 패치도 받지 못하므로 따로 챙겨야 한다.

### 인터넷이 없는 환경: 로컬 저장소

폐쇄망에서는 설치 ISO를 저장소로 쓴다.

```bash
mkdir -p /mnt/localrepo
mount /dev/sr0 /mnt/localrepo
```

```ini
[ISO_BaseOS]
name=Local BaseOS
baseurl=file:///mnt/localrepo/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///mnt/localrepo/RPM-GPG-KEY-Rocky-10

[ISO_AppStream]
name=Local AppStream
baseurl=file:///mnt/localrepo/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///mnt/localrepo/RPM-GPG-KEY-Rocky-10
```
{: file="/etc/yum.repos.d/local.repo" }

기존 인터넷 저장소 파일은 다른 곳으로 옮겼다. 남겨 두면 접속을 시도하느라 느려지거나 오류가 나고, 패키지가 정말 로컬에서 설치됐는지도 구분할 수 없기 때문이다.

로컬 저장소가 제대로 동작하는지는 설치할 때 `Repository` 열로 확인한다.

```bash
dnf clean all
dnf repolist
# ISO_AppStream   Local AppStream
# ISO_BaseOS      Local BaseOS
dnf -y install iptraf-ng
#  iptraf-ng   x86_64   1.2.2-2.el10   ISO_BaseOS   269 k
```

`ISO_BaseOS`에서 받았으니 인터넷으로 나가지 않고 설치된 것이다. DVD를 계속 꽂아 둘 수 없다면 내용을 디스크에 복사(약 9.6GB)하고 `baseurl`을 그 경로로 바꾼다.

## 가까운 미러로 바꾸기

기본 저장소 대신 국내 미러(KAIST)를 등록하면 내려받는 속도가 빨라질 수 있다.

```ini
[baseos]
name=Rocky Linux $releasever - BaseOS (KAIST)
baseurl=https://ftp.kaist.ac.kr/pub/rocky/$releasever/BaseOS/$basearch/os/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-10
```
{: file="/etc/yum.repos.d/Rocky-BaseOS.repo" }

원래 있던 `rocky.repo`를 그대로 두고 추가했더니 이런 경고가 계속 나왔다.

```text
Repository baseos is listed more than once in the configuration
```

같은 이름(`[baseos]`)이 두 파일에 있기 때문이다. 기존 파일에서 해당 항목을 `enabled=0`으로 끄는 것만으로는 이름이 겹친 상태가 남으니, 기존 파일의 `baseurl`을 고치거나 새 저장소에 다른 이름을 붙인다.

## MariaDB 설치

대형 애플리케이션은 원하는 버전을 쓰려고 제작사 저장소를 따로 등록하는 경우가 많다.

```bash
curl -LsSO https://r.mariadb.com/downloads/mariadb_repo_setup
less mariadb_repo_setup                      # 내용을 먼저 확인
bash mariadb_repo_setup --mariadb-server-version="mariadb-10.11"

dnf install -y MariaDB-server MariaDB-client
systemctl enable --now mariadb
```

수업에서는 `curl ... | sudo bash`로 바로 실행했지만, 인터넷에서 받은 스크립트를 root로 곧장 실행하는 것은 위험하다. 파일로 받아 읽어 본 뒤 실행하는 습관이 낫다.

설치 중 두 가지 문제를 만났다.

- **MySQL 관련 패키지와 충돌**: 이미 있던 `mysql8.4-common`과 파일이 겹쳐 먼저 제거했다.
- **서명 키 오류**: 오래된 방식의 서명을 시스템 암호화 정책이 거부했다. 실습에서는 `update-crypto-policies --set LEGACY`로 잠시 낮췄다가 설치 후 `DEFAULT`로 되돌렸다. 시스템 전체의 보안 기준을 낮추는 방법이라, 운영 서버라면 서명 방식이 갱신된 버전을 찾는 쪽이 먼저다.

### 원격 접속 허용하기

MariaDB의 계정은 **이름과 접속 위치가 한 쌍**이다. `'app'@'localhost'`와 `'app'@'192.168.%'`는 서로 다른 계정이다.

```sql
CREATE USER 'app'@'192.168.56.%' IDENTIFIED BY '<강한 비밀번호>';
GRANT ALL PRIVILEGES ON awsdb.* TO 'app'@'192.168.56.%';
SELECT host, user FROM mysql.user;
```

실습에서는 root를 `192.168.%` 전체에 열었지만, 운영에서는 위처럼 **전용 계정에 필요한 데이터베이스만** 허용한다. 방화벽에서 3306/tcp를 열면 Windows의 MySQL Workbench에서 접속할 수 있다. Workbench의 "Standard TCP/IP over SSH" 방식을 쓰면 3306을 밖으로 열지 않고 SSH를 거쳐 접속할 수 있어 더 안전하다.

### 테이블은 결국 파일이다

```sql
CREATE DATABASE awsdb;
USE awsdb;
CREATE TABLE t1 (c1 INT, c2 VARCHAR(10));
INSERT INTO t1 VALUES (10, 'aws');
```

```bash
ls -lh /var/lib/mysql/awsdb/
# -rw-rw----. 1 mysql mysql  65 db.opt
# -rw-rw----. 1 mysql mysql 464 t1.frm      ← 테이블 구조
# -rw-rw----. 1 mysql mysql 64K t1.ibd      ← 실제 데이터와 인덱스
```

`/var/lib/mysql`이 데이터의 실제 위치다. 바이너리라 사람이 읽을 수는 없고 MariaDB만 읽는다. 이 경로는 백업할 때, 그리고 컨테이너로 DB를 띄우고 데이터를 보존할 때 다시 나온다.
