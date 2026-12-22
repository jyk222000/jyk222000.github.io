---
title: "[Docker 9] Dockerfile: 작고 안전한 이미지 만들기"
date: 2026-12-14 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, dockerfile, multi-stage, trivy, dive]
description: "명령별 차이와 캐시, 이미지 크기 줄이기, 취약점 검사까지"
render_with_liquid: false
---

## Dockerfile 명령

| 명령 | 역할 |
| --- | --- |
| `FROM` | 베이스 이미지 |
| `RUN` | **빌드할 때** 실행. 패키지 설치 등 |
| `COPY` | 파일 복사. 단순 복사는 항상 이것 |
| `ADD` | 복사 + 로컬 tar 자동 해제, URL 다운로드 |
| `WORKDIR` | 작업 디렉터리 |
| `ENV` / `ARG` | 실행 환경 변수 / 빌드할 때만 쓰는 변수 |
| `USER` | 실행 사용자 |
| `EXPOSE` | 사용하는 포트를 **문서로** 남김 |
| `CMD` | 기본 실행 명령. `docker run` 뒤에 적으면 바뀜 |
| `ENTRYPOINT` | 고정된 실행 명령. 뒤에 적은 값은 인자가 됨 |

처음에는 `EXPOSE`가 포트를 여는 명령인 줄 알았는데 아니다. 포트를 공개하는 것은 `-p`이고, `EXPOSE`가 없어도 `-p`는 동작한다.

`CMD`와 `ENTRYPOINT`는 각각 마지막 하나만 적용된다. 함께 쓰면 `CMD`가 `ENTRYPOINT`의 기본 인자가 된다.

```dockerfile
FROM ubuntu:24.04
RUN apt-get update \
 && apt-get install -y --no-install-recommends nginx \
 && rm -rf /var/lib/apt/lists/*
COPY index.html /var/www/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
{: file="Dockerfile" }

```bash
docker build -t myweb:4.0 .                      # 마지막 점(.)은 빌드 컨텍스트
docker build -t myweb:4.0 -f dockerfile_myweb .  # 파일 이름이 다를 때
docker build --no-cache -t myweb:4.0 .           # 캐시 없이
```

`daemon off;`가 필요한 이유는 PID 1이 끝나면 컨테이너도 끝나기 때문이다. nginx가 백그라운드로 가 버리면 컨테이너는 바로 종료된다.

### 실습에서 막혔던 곳

| 증상 | 원인 |
| --- | --- |
| `exec: nignx: not found` | CMD 오타 |
| 내 페이지 대신 nginx 기본 화면 | Ubuntu 패키지의 문서 경로는 `/var/www/html`. 공식 nginx 이미지는 `/usr/share/nginx/html` |
| `php5 has no installation candidate` | Ubuntu 24.04에는 php5가 없음 |
| `requires 1 argument` | `docker build` 끝의 `.`을 빠뜨림 |

### 이미지를 만드는 두 가지 방법

컨테이너 안에서 이것저것 설치한 뒤 `docker commit`으로 저장할 수도 있다. 빠르지만 무엇을 했는지 기록이 없다. Dockerfile은 **만드는 과정을 코드로 남긴다.** Git으로 관리하고, 리뷰하고, 언제든 다시 만들 수 있다. 서버 설정을 코드로 관리하는 IaC(Infrastructure as Code)와 같은 생각이다.

### 캐시가 깨지는 지점

```text
[1/4] FROM python:3.12-slim
[2/4] COPY requirements.txt .                 CACHED
[3/4] RUN pip install -r requirements.txt     CACHED
[4/4] COPY . .                                ← 소스를 고쳤으므로 여기부터 다시
```

위에서부터 비교하다가 바뀐 단계를 만나면 **그 아래는 모두 다시** 실행한다. 그래서 잘 바뀌지 않는 것을 위에, 자주 바뀌는 것을 아래에 둔다.

### CMD와 ENTRYPOINT 비교

```dockerfile
ENTRYPOINT ["python"]
CMD ["./app/py_app.py"]
```

```bash
docker run py_flask:1.0                    # python ./app/py_app.py
docker run py_flask:1.0 --version          # python --version        (CMD만 바뀜)
docker run --entrypoint sh -it py_flask:1.0   # 문제를 살펴볼 때 셸로 들어가기
```

`CMD nginx -g ...`처럼 대괄호 없이 쓰면 `/bin/sh -c`를 거쳐 실행된다. 그러면 PID 1이 셸이 되어 종료 신호가 앱에 전달되지 않을 수 있다. **대괄호 형식**을 쓴다.

## 이미지를 작게

작은 이미지는 받는 시간이 짧고, 들어 있는 프로그램이 적어 취약점도 줄어든다.

![Ubuntu 345MB, Debian 322MB, Alpine 24.9MB 이미지 크기 비교](/assets/img/posts/image-size.svg){: w="800" h="250" }
_베이스 이미지를 바꾸는 효과가 가장 크다_

1. `alpine`이나 `slim` 베이스를 쓴다. 단, Alpine은 C 라이브러리가 달라(musl) 일부 프로그램이 동작하지 않을 수 있다.
2. 설치와 정리를 **같은 `RUN`**에 쓴다. 다음 `RUN`에서 지워도 이전 레이어에 남아 크기가 줄지 않는다.
3. `.dockerignore`로 `.git`, `node_modules`, `.env`를 제외한다.
4. 멀티 스테이지 빌드를 쓴다.

### 멀티 스테이지 빌드

![빌드용 이미지에서 만든 실행 파일만 최종 이미지로 복사하는 구조](/assets/img/posts/multi-stage.svg){: w="800" h="220" }
_컴파일러는 버리고 결과물만 가져간다_

```dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY gostart.go .
RUN CGO_ENABLED=0 go build -o /gostart gostart.go

FROM scratch
COPY --from=builder /gostart /gostart
EXPOSE 9090
CMD ["/gostart"]
```

Go로 만든 작은 웹 앱의 최종 이미지가 9.81MB였다. 레이어별로 낭비된 공간은 `dive`로 확인할 수 있다.

### 크기를 줄인 실제 예

Flask 이미지가 734MB나 됐다. `history`로 원인을 찾았다.

```text
RUN apk add --update build-base ...      450MB     ← 컴파일 도구
RUN pip install -r requirements.txt      16.8MB
```

앱은 17MB인데 설치할 때만 필요한 컴파일러가 450MB였다. 빌드 단계와 실행 단계를 나누면 결과만 가져올 수 있다.

```dockerfile
FROM python:3.12-alpine AS builder
RUN apk add --no-cache build-base
COPY app/requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-alpine
WORKDIR /py_app
COPY --from=builder /install /usr/local
COPY app ./app
EXPOSE 9000
CMD ["python", "./app/py_app.py"]
```

### dive로 낭비 찾기

`dive`는 레이어마다 어떤 파일이 추가되고 지워졌는지 보여 준다.

```bash
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive:latest myweb:5.0
```

앞 레이어에서 추가한 파일을 뒤에서 지우면 "낭비된 공간"으로 표시된다. 설치와 삭제를 같은 `RUN`에 넣어야 한다는 말을 눈으로 확인할 수 있다.

## 이미지를 안전하게

```dockerfile
RUN useradd -r -u 1001 webuser
USER webuser
EXPOSE 8080
```

root가 아닌 사용자로 실행하면 침해가 생겼을 때 피해를 줄일 수 있다. 일반 사용자는 1024 미만의 포트를 쓰기 어려우므로 8080 같은 포트를 쓴다.

취약점은 **Trivy**로 검사했다.

```bash
trivy image --severity HIGH,CRITICAL myweb:5.0-sec
```

처음에는 glibc 관련 HIGH 취약점이 2건 나왔다. 이미 수정 버전이 나와 있어서 `RUN`에 `apt-get upgrade -y`를 추가하고 다시 빌드하니 0건이 되었다. 새 취약점은 계속 발견되므로 한 번으로 끝내지 않고 CI에서 매번 검사하는 것이 좋다.

이미지에 비밀번호를 넣지 않는 것도 중요하다. `ENV`나 `ARG`로 넣은 값은 `docker history`와 `inspect`로 볼 수 있다.

### 실행할 때도 권한을 줄인다

```bash
docker run -d --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges \
  -p 8080:8080 myweb:5.1-sec
```

- `--read-only`: 컨테이너 안의 파일을 바꿀 수 없게 한다. 필요한 곳만 `--tmpfs`로 연다.
- `--cap-drop ALL`: root의 세부 권한을 모두 뺀다. 꼭 필요한 것만 `--cap-add`로 더한다.
- `--privileged`는 격리를 거의 없애는 옵션이므로 쓰지 않는다.

### 안전한 이미지 체크리스트

- [ ] 공식 이미지나 출처가 분명한 이미지를 쓰는가
- [ ] 태그를 `latest`가 아닌 버전으로 고정했는가
- [ ] `USER`로 일반 사용자를 지정했는가
- [ ] `.dockerignore`에 `.env`, `.git`이 있는가
- [ ] 취약점 검사를 통과했는가
