---
title: "[Database 8] MongoDB 기초: 문서 모델과 조회, 집계"
date: 2026-11-13 20:00:00 +0900
categories: [Database, NoSQL]
tags: [database, mongodb, nosql, aggregation, scaling]
description: "NoSQL이 필요한 이유와 확장 방식, 문서 조회와 집계 파이프라인"
render_with_liquid: false
---

## 왜 NoSQL인가

NoSQL은 "Not Only SQL"이다. 관계형을 대체한다기보다, 구조가 자주 바뀌거나 양이 많은 데이터를 다루기 위한 선택지다.

| 유형 | 특징 | 용도 |
| --- | --- | --- |
| 문서 (MongoDB) | JSON과 비슷한 문서 | 웹·앱 데이터 |
| 키-값 (Redis) | 키로 매우 빠르게 조회 | 캐시, 세션 |
| 그래프 | 관계 자체를 저장 | 추천 |

| | 관계형 | MongoDB |
| --- | --- | --- |
| 저장 단위 | 테이블 / 행 | 컬렉션 / 문서 |
| 설계 기준 | 데이터의 구조 | **어떻게 조회할 것인가** |
| 하위 속성 | 테이블을 나눠 조인 | 문서 안에 배열·객체로 포함 |

이미지 같은 파일은 DB에 직접 넣지 않고 S3 같은 저장소에 두고 주소만 DB에 저장하는 것이 일반적이다.

MongoDB는 데이터를 BSON(이진 형식의 JSON)으로 저장한다. 날짜, ObjectId처럼 JSON에 없는 타입을 쓸 수 있고, `_id`를 지정하지 않으면 자동으로 만들어 준다.

### 정형 데이터와 다른 점

사용자 한 명의 주소가 여러 개라면 관계형에서는 주소 테이블을 따로 만들어 조인한다. 문서형에서는 문서 안에 그대로 넣는다.

```json
{
  "name": "kevin",
  "addresses": [
    { "type": "home", "city": "Seoul" },
    { "type": "work", "city": "Seongnam" }
  ],
  "hobbies": ["climbing", "coffee"]
}
```

항상 함께 읽는 데이터라면 한 번에 가져올 수 있어 빠르다. 반대로 같은 데이터가 여러 문서에 복사되어 있으면 수정할 때 모두 고쳐야 한다. 그래서 "어떻게 조회할 것인가"를 먼저 정하고 설계한다.

## 확장 방식

| | 스케일 업 | 스케일 아웃 |
| --- | --- | --- |
| 방법 | 서버 사양을 올림 | 서버 대수를 늘림 |
| 한계 | 한 대의 최대 사양 | 데이터를 나누는 설계가 필요 |
| 줄일 때 | 스케일 다운 | 스케일 인 |

서버를 직접 사면 트래픽이 줄어도 장비는 그대로 남는다. 클라우드의 오토 스케일링은 필요할 때만 늘리고 줄여 이 낭비를 없앤다.

### CAP 이론

관계형이 ACID를 기준으로 설명된다면 분산 데이터베이스는 **CAP**으로 설명한다. 일관성(C), 가용성(A), 분할 허용(P) 중 네트워크가 끊긴 상황에서는 C와 A를 모두 지킬 수 없다는 내용이다. 서버가 여러 대면 네트워크 단절은 언제든 생기므로, 실제 선택은 "그 순간 오래된 값이라도 답할 것인가, 답하지 않을 것인가"가 된다.

## 기본 조회

```javascript
use shop

db.items.insertMany([
  { name: "무선 마우스", price: 35000, category: "전자기기", tags: ["pc", "wireless"] },
  { name: "모니터 암",   price: 45000, category: "가구",     tags: ["pc"] }
])

db.items.find({ price: { $gte: 40000 } })
db.items.find({ tags: { $in:  ["pc", "wireless"] } })   // 하나라도 있으면
db.items.find({ tags: { $all: ["pc", "wireless"] } })   // 모두 있어야
db.items.find({ $or: [{ category: "가구" }, { price: { $lt: 40000 } }] })
```

`use mydb`만으로는 DB가 만들어지지 않고, 첫 데이터를 넣을 때 생긴다. 편하지만 오타를 내면 새 컬렉션이 조용히 생기므로, 실무에서는 컬렉션도 미리 설계해서 만든다.

### 조건 연산자

| 연산자 | 의미 |
| --- | --- |
| `$gte`, `$lte`, `$gt`, `$lt` | 이상, 이하, 초과, 미만 |
| `$in`, `$all` | 하나라도 포함, 모두 포함 |
| `$or`, `$and` | 또는, 그리고 |
| `$regex` | 정규식 일치 |

명언 모음을 크롤링해 넣은 `quotes` 컬렉션으로 연습했다.

```javascript
db.quotes.find({ author: "Albert Einstein" })
db.quotes.find({ text: { $regex: "life", $options: "i" } })     // 대소문자 무시
db.quotes.find({ author: "J.K. Rowling", text: { $regex: "truly" } })
db.quotes.find({ tags: { $regex: "^ha" } })                      // ha로 시작하는 태그
db.quotes.find({ "tags.0": "life" })                             // 첫 번째 태그가 life
```

조건을 쉼표로 이어 쓰면 AND다. 배열 필드에 값을 그냥 비교하면 "배열 안에 그 값이 있는가"로 동작한다. 정규식은 `^`로 시작을 고정하지 않으면 인덱스를 제대로 활용하지 못한다.

### 다른 데이터베이스 참조하기

```javascript
use mydev
db.dev1.insertOne({ devname: "python" })

const myops = db.getSiblingDB("myops")    // 데이터베이스를 바꾸지 않고 접근
myops.ops1.countDocuments()
```

### 수정과 삭제

```javascript
db.items.updateOne({ name: "모니터 암" }, { $set: { price: 42000 } })
db.items.updateMany({ category: "전자기기" }, { $inc: { stock: 10 } })
db.items.deleteOne({ name: "모니터 암" })
```

`$set` 없이 값만 넘기면 `updateOne`은 오류를 낸다. 예전 방식의 `update`나 `replaceOne`에서는 문서 전체가 그 값으로 바뀌므로 주의한다.

### 크기가 정해진 컬렉션

```javascript
db.createCollection("app_logs", { capped: true, size: 6142800, max: 10000 })
```

`capped` 컬렉션은 꽉 차면 가장 오래된 문서부터 자동으로 밀어낸다. 최근 로그만 남기면 되는 경우에 맞는다.

## 집계 파이프라인

앞 단계의 출력이 다음 단계의 입력이 된다.

![match, unwind, group, sort, limit 순서로 데이터가 줄어드는 파이프라인](/assets/img/posts/mongo-pipeline.svg){: w="800" h="170" }
_아래는 비슷한 역할의 SQL 절_

```javascript
// 가장 많이 쓰인 태그 10개
db.quotes.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", count: { $sum: 1 } } },
  { $sort:  { count: -1 } },
  { $limit: 10 }
])
```

핵심은 **처리할 양을 앞에서 줄이는 것**이다. `$match`는 가능한 한 앞에 둔다. SQL에서 `HAVING`보다 `WHERE`에서 먼저 거르는 것과 같은 원리다.

배열을 풀어 주는 `$unwind`가 핵심이다. 태그가 3개인 문서 하나가 태그가 1개씩인 문서 3개로 바뀌고, 그래야 태그별로 묶을 수 있다.

## 저장 엔진과 포트

MongoDB의 기본 저장 엔진은 **WiredTiger**다. 문서 단위로 잠그고 데이터를 압축해 저장하며, 자주 쓰는 데이터는 메모리에 캐시한다.

```javascript
db.serverStatus().storageEngine
```

| 데이터베이스 | 기본 포트 |
| --- | --- |
| Oracle | 1521 |
| MariaDB / MySQL | 3306 |
| MongoDB | 27017 |
| Redis | 6379 |

더 빠른 응답이 필요하면 메모리 전용 엔진으로 바꾸기보다 앞에 Redis를 캐시로 두는 구성을 많이 쓴다.

## 클러스터를 쓰는 이유

- **고가용성**: 한 대가 죽어도 다른 노드가 이어받는다.
- **읽기 분산**: 쓰기는 Primary에서, 읽기는 Secondary로 나눌 수 있다.

노드들은 하트비트로 서로의 상태를 확인하고, Primary가 사라지면 투표로 새 Primary를 뽑는다. 우선순위와 데이터의 최신 정도가 결과에 영향을 준다. 과반수가 필요하므로 보통 홀수로 구성한다. Kafka와 쿠버네티스, Docker Swarm의 Raft도 비슷한 방식이다.
