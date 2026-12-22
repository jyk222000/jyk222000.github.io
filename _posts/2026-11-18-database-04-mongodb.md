---
title: "[Database 4] MongoDB: 문서 모델, 집계, 인덱스 성능 비교"
date: 2026-11-18 20:00:00 +0900
categories: [Database, NoSQL]
tags: [database, mongodb, nosql, aggregation, index]
description: "NoSQL이 필요한 이유와 MongoDB 조회·집계, 인덱스 전후 성능 실측"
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

## 텍스트 검색

```javascript
db.products.createIndex(
  { name: "text", description: "text" },
  { weights: { name: 10, description: 5 } }     // 상품명 일치에 가중치
)

db.products.find(
  { $text: { $search: "스마트폰 태블릿" } },      // 둘 중 하나라도
  { score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } })

db.products.find({ $text: { $search: "\"온라인 회의\"" } })   // 정확한 구절
db.products.find({ $text: { $search: "스마트폰 -충전" } })     // 제외
```

텍스트 인덱스는 컬렉션마다 하나만 만들 수 있다. 가중치를 바꾸려면 기존 인덱스를 지우고 다시 만들어야 한다. 한국어 형태소 분석이나 복잡한 검색·분석이 필요하면 Elasticsearch를 함께 쓴다. 다만 구성이 무거워지므로, 도입하기 전에 두 방식을 측정해서 비교해 봐야 한다.

## 인덱스 효과 측정하기

직원 문서 5만 건에서 IT 부서이면서 급여가 기준을 넘는 직원을 찾았다. `explain("executionStats")`로 확인한다.

```javascript
db.employees.find({ department: "IT", salary: { $gt: 80000 } })
            .explain("executionStats")

db.employees.createIndex({ department: 1, salary: 1 })
```

![인덱스가 없을 때 5만 건, 단일 인덱스 8353건, 복합 인덱스 1511건을 검사한 막대그래프](/assets/img/posts/mongo-index-bench.svg){: w="800" h="250" }
_인덱스에 따라 검사한 문서 수_

실행 계획에서는 `COLLSCAN`(전체 검사)이 `IXSCAN`(인덱스 검사)으로 바뀌었다. 시간보다 눈여겨볼 값은 `totalDocsExamined`다. 결과로 돌려준 건수에 가까울수록 낭비가 적다.

정렬에도 인덱스가 도움이 된다. 이미 정렬된 상태로 저장되어 있어 메모리에서 다시 정렬할 필요가 없다.

## 클러스터를 쓰는 이유

- **고가용성**: 한 대가 죽어도 다른 노드가 이어받는다.
- **읽기 분산**: 쓰기는 Primary에서, 읽기는 Secondary로 나눌 수 있다.

노드들은 하트비트로 서로의 상태를 확인하고, Primary가 사라지면 투표로 새 Primary를 뽑는다. 우선순위와 데이터의 최신 정도가 결과에 영향을 준다. 과반수가 필요하므로 보통 홀수로 구성한다. Kafka와 쿠버네티스, Docker Swarm의 Raft도 비슷한 방식이다.
