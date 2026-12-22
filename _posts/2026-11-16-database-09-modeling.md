---
title: "[Database 9] 데이터 모델링과 정규화"
date: 2026-11-16 20:00:00 +0900
categories: [Database, 설계]
tags: [database, modeling, normalization, erd]
description: "요구사항에서 테이블까지, 주문 데이터로 해 보는 1–3정규화"
render_with_liquid: false
---

## 모델링 순서

요구사항 → **개념** 모델링(엔티티와 관계) → **논리** 모델링(속성, 키, 도메인, 정규화) → **물리** 모델링(테이블 생성)

- **엔티티**: 하위 속성을 가질 수 있는 정보의 단위. 나중에 테이블이 된다.
- **속성**: 더 쪼개지지 않는 값
- **관계**: 1:1, 1:N, N:M

1:N에서는 1쪽이 기본키(PK), N쪽이 외래키(FK)를 갖는다. N:M은 테이블로 바로 표현할 수 없어서 중간에 교차 테이블을 둔다. 주문과 상품 사이의 "주문상세"가 그 예다.

### 관계를 정하는 질문

두 엔티티를 놓고 양쪽 방향으로 묻는다.

- 회원 한 명은 주문을 여러 번 할 수 있는가? → 예
- 주문 하나에 회원이 여러 명일 수 있는가? → 아니오

한쪽만 "여러 개"면 1:N, 양쪽 모두면 N:M이다. 주문과 상품은 양쪽 모두 "예"라서 N:M이고, 그래서 주문상세가 필요하다.

## 정규화하지 않으면 생기는 문제

주문 정보를 한 테이블에 모두 넣었다고 하자.

| 주문번호 | 회원ID | 회원등급 | 상품ID | 상품명 | 단가 | 수량 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | M01 | Gold | P1 | 키보드 | 50,000 | 1 |
| 1 | M01 | Gold | P2 | 마우스 | 35,000 | 2 |
| 2 | M01 | Gold | P1 | 키보드 | 50,000 | 1 |

- **수정 이상**: M01이 VIP가 되면 세 행을 모두 고쳐야 한다. 하나라도 빠뜨리면 등급이 두 개가 된다.
- **삽입 이상**: 아직 주문이 없는 새 상품은 등록할 수 없다.
- **삭제 이상**: 2번 주문을 지우는 것은 괜찮지만, P2가 들어 있는 유일한 주문을 지우면 마우스라는 상품 정보까지 사라진다.

## 정규화

중복을 없애 수정할 때 데이터가 어긋나지 않게 하는 과정이다.

![원본 주문 테이블을 1, 2, 3정규화를 거쳐 네 테이블로 나누는 과정](/assets/img/posts/normalization.svg){: w="800" h="400" }
_주문 테이블을 정규화하는 과정_

| 단계 | 규칙 | 예시에서 한 일 |
| --- | --- | --- |
| 1NF | 반복되는 값이나 묶음을 분리 | 주문 / 주문상세로 분리 |
| 2NF | 복합키의 **일부**에만 딸린 열을 분리 | 단위·단가는 상품ID에만 딸려 있으므로 상품 테이블로 |
| 3NF | 키가 아닌 열에 딸린 열을 분리 | 회원명·등급은 회원ID에 딸려 있으므로 회원 테이블로 |

실제 서비스라면 주문 시점의 단가는 주문상세에도 남긴다. 상품 가격이 바뀌었을 때 과거 주문 금액까지 바뀌면 안 되기 때문이다. 정규화는 규칙이지만 업무 의미가 먼저다.

### 테이블로 만들기

```sql
CREATE TABLE members (
  member_id VARCHAR2(10) CONSTRAINT members_pk PRIMARY KEY,
  name      VARCHAR2(50) CONSTRAINT members_name_nn NOT NULL,
  grade     VARCHAR2(10) DEFAULT 'Silver'
);
CREATE TABLE products (
  product_id VARCHAR2(10) CONSTRAINT products_pk PRIMARY KEY,
  name       VARCHAR2(100),
  price      NUMBER(10)   CONSTRAINT products_price_ck CHECK (price >= 0)
);
CREATE TABLE orders (
  order_id   NUMBER       CONSTRAINT orders_pk PRIMARY KEY,
  member_id  VARCHAR2(10) CONSTRAINT orders_member_fk REFERENCES members(member_id),
  ordered_at DATE         DEFAULT SYSDATE
);
CREATE TABLE order_items (
  order_id   NUMBER       CONSTRAINT items_order_fk   REFERENCES orders(order_id),
  product_id VARCHAR2(10) CONSTRAINT items_product_fk REFERENCES products(product_id),
  quantity   NUMBER(5)    CONSTRAINT items_qty_ck CHECK (quantity > 0),
  unit_price NUMBER(10),                                        -- 주문 시점의 단가
  CONSTRAINT items_pk PRIMARY KEY (order_id, product_id)
);
```

부모 테이블을 먼저 만들어야 외래키를 걸 수 있다. 지울 때는 반대로 자식부터 지운다.

### 다시 합치는 경우: 반정규화

테이블을 나눌수록 조회할 때 조인이 늘어난다. 자주 보는 화면이 느리다면 일부러 중복을 허용하기도 한다. 예를 들어 주문 목록에 총액을 미리 계산해 저장해 둔다. 이때는 원본이 바뀔 때 함께 갱신하는 방법까지 정해야 한다. **먼저 정규화하고, 측정해서 느린 곳만 푸는 것**이 순서다.
