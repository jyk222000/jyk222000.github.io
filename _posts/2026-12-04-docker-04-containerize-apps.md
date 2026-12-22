---
title: "[Docker 4] 앱을 컨테이너로 만들기: Python, Node.js, 크롤러"
date: 2026-12-04 20:00:00 +0900
categories: [Container, Docker]
tags: [docker, python, nodejs, mongodb, crawler]
description: "스크립트 하나부터 크롤러와 웹 대시보드까지, 직접 만들며 만난 오류들"
render_with_liquid: false
---

명령어를 익힌 다음에는 직접 만든 프로그램을 컨테이너로 실행해 봤다. 성공한 결과보다 중간에 만난 오류에서 배운 것이 많았다.

## 1. 파이썬 스크립트 실행하기

```bash
docker run -itd --name python_test python:3.14-slim
docker cp py_lotto.py python_test:/
docker exec -it python_test python /py_lotto.py
# 로또 게임 회수를 입력하세요: 3
# 로또번호[1]: [10, 12, 16, 39, 8, 35]
```

내 PC에 파이썬이 없어도 원하는 버전으로 실행된다. 버전이 다른 파이썬 여러 개를 충돌 없이 쓸 수 있는 것도 장점이다. 한 번만 실행할 스크립트라면 이미지를 만들지 않고 이렇게 끝낼 수도 있다.

```bash
docker run -it --rm -v "$PWD":/work -w /work python:3.14-slim python py_lotto.py
```

## 2. Node.js 앱을 이미지로

```dockerfile
FROM node:24-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 8000
CMD ["node", "runapp.js"]
```
{: file="Dockerfile" }

`package.json`을 먼저 복사하고 소스는 나중에 복사한 것이 핵심이다. 도커는 바뀐 단계부터 다시 빌드한다. 소스만 고쳤다면 `npm ci`는 캐시를 그대로 써서 몇 초 만에 끝난다. 처음부터 `COPY . .`을 하면 글자 하나를 고쳐도 패키지를 전부 다시 설치한다.

```bash
docker build -t my-nodejs-app:1.0 .
docker run -d -p 8005:8000 --name mynode my-nodejs-app:1.0
curl localhost:8005
# Hostname: fea01f16a81f
# User: root
# Hello from your container!
```

`User: root`가 눈에 띈다. 따로 정하지 않으면 컨테이너의 프로그램은 root로 실행된다. 고치는 방법은 [Docker 9편](/posts/docker-09-dockerfile/)에서 다룬다.

### Ctrl+C가 듣지 않는 이유

포그라운드로 실행하고 `Ctrl+C`를 눌러도 앱이 바로 꺼지지 않았고, 세 번 누르자 강제로 종료됐다. PID 1로 실행된 프로세스는 직접 처리하지 않은 종료 신호를 무시하기 때문이다. `docker run --init`을 붙이거나 이미지에 `tini`를 넣으면 신호를 대신 전달해 준다. 그러지 않으면 `docker stop`을 할 때마다 10초씩 기다리게 된다.

## 3. 크롤러와 MongoDB 연결하기

![크롤러 세 개가 MongoDB에 데이터를 저장하고 웹 대시보드가 읽어 보여 주는 구성](/assets/img/posts/crawler-architecture.svg){: w="800" h="290" }
_모두 같은 사용자 정의 네트워크 안에 있다_

뉴스, 날씨, 환율을 수집하는 크롤러와 결과를 보여 주는 Flask 앱을 각각 컨테이너로 만들었다.

```bash
docker network create crawler-net

docker run -d --name mongodb_host --network crawler-net \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD='<비밀번호>' \
  -v mongo_data:/data/db mongo:8
```

크롤러는 접속 정보를 코드에 적지 않고 환경 변수로 받는다.

```python
import os
from datetime import datetime, timezone
from pymongo import MongoClient

client = MongoClient(os.environ["MONGO_URI"], serverSelectionTimeoutMS=5000)
db = client["crawling_db"]

def save(items):
    for item in items:
        db.news_data.update_one(
            {"link": item["link"]},                        # 같은 링크면 새로 만들지 않고 갱신
            {"$set": {**item, "crawled_at": datetime.now(timezone.utc)}},
            upsert=True)
```
{: file="news_crawler.py" }

```bash
docker build -t news-crawler:1.0 -f news-Dockerfile .
docker run --rm --network crawler-net \
  -e MONGO_URI='mongodb://admin:<비밀번호>@mongodb_host:27017/?authSource=admin' \
  news-crawler:1.0
# 8개의 데이터를 'mongodb_host'에 저장했습니다.
```

할 일이 끝나면 사라져도 되는 작업이라 `--rm`을 붙였다. 처음에는 `insert_many`를 썼더니 두 번 실행하자 같은 기사가 16건 쌓였다. 반복해서 실행하는 작업은 **여러 번 실행해도 결과가 같도록** 만들어야 한다.

### 만난 오류와 원인

| 오류 | 원인 |
| --- | --- |
| `unknown instruction: requirements.txt` | Dockerfile에서 줄이 잘못 나뉘어 파일 이름이 명령으로 해석됨 |
| `Authentication failed` | 관리자 계정은 `admin` DB에 있다. `authSource=admin`이 필요 |
| `Temporary failure in name resolution` | 코드의 DB 이름이 실제 컨테이너 이름과 다르거나 네트워크가 다름 |
| 코드를 고쳤는데 같은 오류 | 이미지를 다시 빌드하지 않음 |

네 번째가 가장 허무했다. 소스를 고쳐도 **이미지 안의 파일은 그대로**다. 빌드한 다음 컨테이너를 새로 만들어야 반영된다. 이름과 주소를 환경 변수로 빼 두면 이런 수정에는 빌드조차 필요 없다.

### 웹 대시보드 붙이기

```bash
docker run -d --name web_dashboard --network crawler-net -p 5000:5000 \
  -e MONGO_URI='mongodb://admin:<비밀번호>@mongodb_host:27017/?authSource=admin' \
  total-app:1.0
docker logs -f web_dashboard
```

처음에는 다른 네트워크에 띄워 500 오류가 났다. DB의 포트를 호스트에 공개하지 않아도 같은 네트워크 안에서는 통신할 수 있다. 밖에서 직접 접속할 일이 없다면 **DB에는 `-p`를 쓰지 않는 것**이 안전하다.

컨테이너 네 개를 순서대로 띄우고 지우는 일이 점점 번거로워진다. 이 문제를 해결하는 것이 [Docker 10편](/posts/docker-10-compose/)의 Compose다.
