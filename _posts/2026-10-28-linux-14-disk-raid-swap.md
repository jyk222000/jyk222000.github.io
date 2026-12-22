---
title: "[Linux 14] 디스크 마운트, RAID, swap 추가"
date: 2026-10-28 20:00:00 +0900
categories: [Linux, 리눅스 운영]
tags: [linux, mount, fstab, filesystem, raid, swap]
description: "디스크를 추가해 마운트하고, RAID 10을 고장 내 보고, swap을 늘리기"
render_with_liquid: false
---

## 파일 시스템 고르기

포맷은 디스크의 블록을 어떤 규칙으로 쓸지 정하는 일이고, 그 규칙이 **파일 시스템**이다.

| 파일 시스템 | 특징 |
| --- | --- |
| ext4 | 오래 쓰여 안정적. 크기를 줄일 수도 있다 |
| xfs | 큰 파일과 병렬 쓰기에 강하다. Rocky 기본값. 줄이기는 불가 |
| NTFS | Windows |
| NFS | 네트워크로 다른 서버의 디렉터리를 마운트 (2049 포트) |

성능을 위해서는 운영체제, 애플리케이션 데이터, 로그가 서로 다른 디스크를 쓰는 것이 좋다. 한 디스크에 읽기와 쓰기가 몰리는 것을 핫스폿이라고 한다.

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

새 디스크를 붙인 뒤 단계별로 `lsblk`가 어떻게 바뀌는지 보면 지금 어디까지 했는지 알 수 있다.

```text
sdb      8:16   0   10G  0 disk                 ← 장착만 함
└─sdb1   8:17   0   10G  0 part                 ← fdisk로 파티션 생성
└─sdb1   8:17   0   10G  0 part /volume1        ← 마운트 완료
```

### fstab의 여섯 칸

| 칸 | 의미 |
| --- | --- |
| 1 | 장치 (UUID 권장, 따옴표 없이) |
| 2 | 마운트할 디렉터리 |
| 3 | 파일 시스템 종류 |
| 4 | 옵션 (`defaults`, `ro`, `noexec` 등) |
| 5 | dump 백업 여부. 보통 0 |
| 6 | 부팅 시 검사 순서. 0은 검사 안 함 |

옵션만 바꿨다면 떼었다 붙일 필요 없이 `mount -o remount /volume1`로 적용한다. 떼어 낼 때 `target is busy`가 나오면 그 디렉터리를 쓰는 프로세스가 있는 것이니 `lsof +D /volume1`로 찾는다.

```bash
mount | grep -E 'ext4|xfs'
# /dev/sda2 on / type ext4 (rw,relatime,seclabel)
# /dev/sda3 on /DATA type xfs (rw,relatime,seclabel,...)
```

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

> RAID는 백업이 아니다. 실수로 지운 파일은 모든 디스크에서 동시에 지워지고, 랜섬웨어도 막지 못한다. 디스크 고장에 대비하는 기술일 뿐이라 백업은 따로 해야 한다.
{: .prompt-warning }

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

### 디스크로 추가하는 방법

계획된 점검 시간에 8GB 디스크를 추가해 swap으로 썼다.

```bash
fdisk /dev/sdc
# n → p → 1 → Enter → Enter      파티션 생성
# t → 82                          종류를 Linux swap으로
# p → w                           확인 후 저장
partprobe                         # 바뀐 파티션 표 다시 읽기
mkswap /dev/sdc1
swapon /dev/sdc1
swapon --show
# NAME      TYPE      SIZE USED PRIO
# /dev/sda5 partition   8G   0B   -2
# /dev/sdc1 partition   8G   0B   -3
```

`PRIO`가 큰 쪽부터 쓴다. 재부팅해도 유지되도록 `/etc/fstab`에 `UUID=<값> none swap defaults 0 0`을 추가한 뒤, `free -m`으로 합계가 16GB가 된 것을 확인했다. 여기에 4GB 파일까지 더해 20GB로 늘려 봤다.
