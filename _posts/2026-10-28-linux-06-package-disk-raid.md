---
title: "[Linux 6] 패키지, 디스크 마운트, RAID, swap 추가"
date: 2026-10-28 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, dnf, mount, fstab, raid, swap]
description: "rpm과 dnf의 차이, 폐쇄망 저장소, 디스크 추가와 RAID 10 장애 테스트, swap 늘리기"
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

## 디스크 추가하기

![새 디스크를 확인하고 파티션, 포맷, 마운트, fstab 등록까지 하는 순서](/assets/img/posts/mount-flow.svg){: w="800" h="150" }
_마운트는 파일 시스템을 디렉터리에 연결하는 일_

```bash
lsblk                     # 새 디스크 sdb 확인
fdisk /dev/sdb            # n → p → 1 → Enter → Enter → w
mkfs.ext4 /dev/sdb1       # 포맷 (기존 데이터는 사라진다)
mkdir /volume1
mount /dev/sdb1 /volume1
blkid /dev/sdb1           # UUID 확인
```

```text
UUID=<blkid로 확인한 값>  /volume1  ext4  defaults  0 0
```
{: file="/etc/fstab" }

`/dev/sdb1` 대신 UUID를 쓰는 이유는 디스크를 추가하거나 순서가 바뀌면 장치 이름이 달라질 수 있어서다. `fstab`에 오타가 있으면 부팅이 멈출 수 있으므로 **재부팅 전에 `mount -a`로 검증**한다.

파일 시스템은 용도에 따라 고른다. Rocky의 기본값은 xfs이고, 이후 Docker 전용 디스크(`/var/lib/docker`)도 xfs로 만들었다.

## RAID

![RAID 0, 1, 5, 10의 데이터 배치와 최소 디스크 수, 고장 허용 범위](/assets/img/posts/raid-levels.svg){: w="800" h="330" }
_데이터를 나눠 쓰면 빨라지고, 똑같이 쓰면 안전해진다_

RAID 10은 미러링한 묶음을 다시 스트라이핑한다. 용량은 절반만 쓰지만 성능과 안정성이 모두 좋아서 데이터베이스에 많이 쓰인다. 순서가 반대인 RAID 01은 디스크 하나가 고장 나면 스트라이프 묶음 전체를 못 쓰게 되어 두 번째 고장에 더 약하다.

### mdadm으로 RAID 10 만들고 고장 내 보기

```bash
dnf -y install mdadm
mdadm --create --verbose /dev/md0 --level=10 --raid-devices=4 \
  /dev/sdc /dev/sdd /dev/sde /dev/sdf
cat /proc/mdstat                         # 동기화 진행률
mkfs.ext4 /dev/md0
mkdir -p /mnt/raid && mount /dev/md0 /mnt/raid
mdadm --detail --scan >> /etc/mdadm.conf # 재부팅 후에도 같은 이름으로 인식
```

테스트 파일을 만든 뒤 디스크 하나를 일부러 고장 처리했다.

```bash
mdadm --fail /dev/md0 /dev/sdc
mdadm --remove /dev/md0 /dev/sdc
cat /mnt/raid/test.txt                   # 그대로 읽힌다
mdadm --add /dev/md0 /dev/sdc            # 새 디스크로 교체 → 자동 복구 시작
```

디스크가 하나 빠져도 파일이 그대로 읽히고, 다시 넣으면 복구가 진행되는 것까지 확인했다.

## swap 늘리기

메모리가 바닥나면 커널의 **OOM Killer**가 프로세스를 골라 강제 종료한다. 대응은 프로세스 튜닝 → 자원 제한 → swap 추가 → 메모리 증설 순으로 검토한다.

| | 디스크 추가 | 파일로 추가 |
| --- | --- | --- |
| 상황 | 계획된 점검 | 급하게 필요할 때 |
| 준비 | 디스크 장착, 파티션 | 빈 공간만 있으면 됨 |

급할 때 쓰는 파일 방식은 이렇다.

```bash
dd if=/dev/zero of=/swapfile bs=1M count=4096
chmod 600 /swapfile        # 다른 사용자가 메모리 내용을 읽지 못하게
mkswap /swapfile
swapon /swapfile
swapon --show
```

여기까지는 재부팅하면 사라진다. 계속 쓰려면 `/etc/fstab`에 `/swapfile none swap defaults 0 0`을 추가한다.
