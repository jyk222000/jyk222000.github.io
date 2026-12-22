---
title: "[Database 3] 모델링, 정규화, 제약 조건, 인덱스"
date: 2026-11-16 20:00:00 +0900
categories: [Database, 설계]
tags: [database, modeling, normalization, constraint, index]
description: "엔티티와 관계 설계, 1–3정규화, 제약 조건, 인덱스가 빨라지는 원리"
render_with_liquid: false
---

## 모델링 순서

요구사항 → **개념** 모델링(엔티티와 관계) → **논리** 모델링(속성, 키, 도메인, 정규화) → **물리** 모델링(테이블 생성)

- **엔티티**: 하위 속성을 가질 수 있는 정보의 단위. 나중에 테이블이 된다.
- **속성**: 더 쪼개지지 않는 값
- **관계**: 1:1, 1:N, N:M

1:N에서는 1쪽이 기본키(PK), N쪽이 외래키(FK)를 갖는다. N:M은 테이블로 바로 표현할 수 없어서 중간에 교차 테이블을 둔다. 주문과 상품 사이의 "주문상세"가 그 예다.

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

## 데이터 타입

- 길이가 늘 같으면 `CHAR`, 달라지면 `VARCHAR2`
- `NUMBER(10,2)`: 전체 10자리 중 소수 2자리

## 제약 조건

잘못된 데이터가 들어오는 것을 DB가 막아 준다.

| 제약 | 역할 |
| --- | --- |
| PRIMARY KEY | 중복 불가 + NULL 불가. 인덱스 자동 생성 |
| FOREIGN KEY | 부모에 있는 값(또는 NULL)만 허용 |
| UNIQUE | 중복 불가. NULL은 허용 |
| NOT NULL | 반드시 값이 있어야 함 |
| CHECK | 허용 범위 제한 |

```sql
CREATE TABLE emp_demo (
  empno   NUMBER(4)     CONSTRAINT emp_demo_empno_pk PRIMARY KEY,
  email   VARCHAR2(100) CONSTRAINT emp_demo_email_uk UNIQUE,
  salary  NUMBER(8,2)   CONSTRAINT emp_demo_sal_ck CHECK (salary > 0),
  deptno  NUMBER(4)     CONSTRAINT emp_demo_dept_fk
                        REFERENCES departments(department_id) ON DELETE SET NULL
);
```

이름을 직접 붙이지 않으면 `SYS_C00…` 같은 이름이 생겨 오류가 났을 때 원인을 찾기 어렵다. `테이블_열_종류` 형식으로 지었다.

부모 행을 지울 때 `ON DELETE CASCADE`는 자식 행까지 지우고, `SET NULL`은 자식의 FK만 비운다. CASCADE는 생각보다 많은 데이터가 지워질 수 있어 신중하게 쓴다.

## 인덱스

책 뒤의 찾아보기와 같다. 값을 정렬해 두고, 끝에는 실제 행의 주소(rowid)를 적어 둔다.

![B-Tree 인덱스를 루트부터 리프까지 내려가 King의 rowid를 찾는 과정](/assets/img/posts/btree-index.svg){: w="800" h="320" }
_전체를 읽지 않고 몇 번의 이동으로 찾는다_

```sql
CREATE INDEX emp_lname_idx ON employees(last_name);

-- 조건이 두 개면 결합 인덱스. 열의 순서가 중요하다
CREATE INDEX emp_dept_name_idx ON employees(department_id, last_name);
```

결합 인덱스는 앞쪽 열이 조건에 있어야 제대로 쓰인다. `=`로 비교하는 열을 앞에, 범위로 찾는 열을 뒤에 두는 것이 기본이다.

인덱스가 있다고 항상 쓰이지는 않는다. 옵티마이저가 비용을 계산해서 정한다. 전체의 10% 안팎보다 많이 읽어야 한다면 테이블을 통째로 읽는 편이 빠를 수 있다. 10%는 어림 기준이고 정확한 답은 실행 계획(SQL Developer에서 F10)에 있다.

인덱스는 공짜가 아니다. 데이터를 넣고 고칠 때마다 인덱스도 갱신해야 해서 쓰기가 느려진다. 수업에서 "필요악"이라고 부른 이유다.

## 뷰와 스키마

- **뷰**: 저장된 쿼리. 데이터를 따로 갖지 않으며, 원본을 감추고 일부 열만 공개할 때 쓴다.
- **스키마**: 사용자의 영역. 다른 사용자의 테이블은 `hr.employees`처럼 앞에 이름을 붙이고, 권한도 있어야 조회할 수 있다.

## 백업 전략

| 구분 | 선택지 |
| --- | --- |
| 범위 | 전체 백업 / 변경분만 하는 증분 백업 |
| 방식 | 서비스를 유지하는 온라인(hot) / 멈추고 하는 오프라인(cold) |

전체 백업을 드물게, 증분 백업을 자주 하는 조합이 일반적이다.
