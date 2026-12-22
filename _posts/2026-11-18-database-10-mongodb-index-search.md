---
title: "[Database 10] MongoDB 인덱스와 텍스트 검색"
date: 2026-11-18 20:00:00 +0900
categories: [Database, NoSQL]
tags: [database, mongodb, index, text-search, performance]
description: "텍스트 검색 활용법과 인덱스 전후 실측, 운영할 때 볼 지표"
render_with_liquid: false
---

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

### 조건과 함께 쓰기

영문 상점 데이터로 여러 형태를 시험했다.

```javascript
db.bookstores.createIndex({ name: "text", description: "text" })

// 검색어 + 가격 범위
db.bookstores.find(
  { $text: { $search: "garden" }, price: { $gte: 20, $lte: 100 } },
  { _id: 0, name: 1, price: 1, score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } })
```

집계 파이프라인에서 쓸 때는 `$text`가 들어간 `$match`가 **반드시 첫 단계**여야 한다.

```javascript
db.products.aggregate([
  { $match: { $text: { $search: "스마트폰 카메라" }, price: { $gte: 800000, $lte: 1200000 } } },
  { $project: { _id: 0, name: 1, price: 1, score: { $meta: "textScore" } } },
  { $sort: { score: { $meta: "textScore" } } }
])
```

### 한국어 검색의 한계

MongoDB의 텍스트 검색은 공백과 문장 부호로 단어를 나눈다. "노트북입니다"는 통째로 한 단어라서 `노트북`으로 검색해도 이 단어와는 일치하지 않는다. 상품명에 `노트북`이 따로 있어서 찾아진 것이다. 조사와 어미가 붙는 한국어에서는 이 차이가 크다. 형태소 분석기를 쓰는 Elasticsearch를 고려하는 이유도 여기에 있다.

가중치를 바꿀 때는 기존 인덱스를 먼저 지운다.

```javascript
db.products.getIndexes()                                // 이름 확인
db.products.dropIndex("name_text_description_text")
db.products.createIndex({ name: "text", description: "text" },
                        { weights: { name: 10, description: 5 } })
```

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

| | 인덱스 없음 | `{department}` | `{department, salary}` |
| --- | --- | --- | --- |
| 단계 | COLLSCAN | IXSCAN + FETCH | IXSCAN + FETCH |
| 검사한 문서 | 50,000 | 8,353 | 1,511 |
| 걸린 시간 | 16ms | 8ms | 3ms |

부서 인덱스만 있으면 IT 부서 전체(8,353건)를 꺼낸 다음 급여를 하나씩 확인한다. 급여까지 인덱스에 있으면 조건에 맞는 1,511건만 바로 꺼낸다. 5만 건에서는 13ms 차이지만, 데이터가 늘고 동시에 요청이 몰리면 이 차이가 서비스의 속도를 가른다.

### 복합 인덱스의 순서

`{ department: 1, salary: 1 }`은 부서로 먼저 정렬하고, 같은 부서 안에서 급여로 정렬한다. 전화번호부가 성, 이름 순인 것과 같다.

| 조건 | 인덱스 활용 |
| --- | --- |
| 부서 | 가능 |
| 부서 + 급여 | 가능 |
| 급여만 | 제대로 활용하지 못함 |

기본 원칙은 **ESR**이다. 같음(Equality) 조건, 정렬(Sort), 범위(Range) 순으로 놓는다.

### 인덱스 관리

값이 바뀌면 인덱스도 바뀐다. 문서를 추가·수정·삭제할 때마다 인덱스를 고쳐야 하니, 인덱스가 많을수록 쓰기가 느려진다. 사용하지 않는 인덱스는 찾아서 지운다.

```javascript
db.employees.aggregate([{ $indexStats: {} }])     // 인덱스별 사용 횟수
```

## 느린 쿼리 찾기

```javascript
db.setProfilingLevel(1, { slowms: 100 })          // 100ms 넘는 쿼리만 기록
db.system.profile.find().sort({ ts: -1 }).limit(5)
```

장애 대응 순서는 서버 모니터링과 같다. 응답이 없으면 먼저 `systemctl status mongod`로 서비스가 살아 있는지 보고, 살아 있다면 느린 쿼리와 자원을 확인한다. 조치한 뒤에는 정말 나아졌는지 다시 측정한다.
