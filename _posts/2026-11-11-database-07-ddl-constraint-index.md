---
title: "[Database 7] 테이블 만들기: DDL, 제약 조건, 인덱스"
date: 2026-11-11 20:00:00 +0900
categories: [Database, 설계]
tags: [database, ddl, constraint, index, tablespace]
description: "테이블이 저장되는 곳부터 제약 조건과 인덱스까지, 객체를 정의하는 방법"
render_with_liquid: false
---

## 테이블은 실제로 어디에 저장될까

![테이블이 테이블스페이스라는 논리 단위를 거쳐 데이터 파일이라는 물리 파일에 저장되는 구조](/assets/img/posts/tablespace.svg){: w="800" h="230" }
_논리 단위와 물리 파일을 나눠 관리한다_

```sql
SELECT tablespace_name FROM dba_tablespaces;               -- 논리 저장 단위
SELECT file_name, tablespace_name FROM dba_data_files;     -- 실제 파일(.DBF)
SELECT owner, table_name, tablespace_name
FROM   dba_tables WHERE table_name = 'EMPLOYEES';
```

사용자는 테이블만 보지만 데이터는 결국 `.DBF` 파일에 들어 있다. 물리적인 백업의 대상도 이 파일이다. DBMS는 이런 정보를 **데이터 사전**에 정리해 두고 있어서 SQL로 조회할 수 있다. 데이터 사전에는 이름이 대문자로 저장되므로 `'employees'`로 찾으면 나오지 않는다.

## 데이터 타입

- 길이가 늘 같으면 `CHAR`, 달라지면 `VARCHAR2`
- `NUMBER(10,2)`: 전체 10자리 중 소수 2자리

| 타입 | 특징 |
| --- | --- |
| `CHAR(10)` | 짧은 값도 공백으로 채워 10칸을 쓴다 |
| `VARCHAR2(10)` | 들어온 만큼만 쓴다 |
| `NUMBER` | 정수와 소수, 최대 38자리 |
| `NUMBER(10, 2)` | 정수부 8자리 + 소수 2자리. 넘는 소수는 반올림 |
| `DATE` | 날짜와 시각(초까지) |
| `TIMESTAMP` | 초보다 작은 단위까지 |

## CREATE와 기본값

```sql
CREATE TABLE def_test (
  c1 NUMBER       DEFAULT 0,
  c2 VARCHAR2(10) DEFAULT 'Not Yet',
  c3 DATE         DEFAULT SYSDATE
);
INSERT INTO def_test (c1) VALUES (1);     -- c2, c3에는 기본값이 들어간다
```

값을 **생략했을 때**만 기본값이 들어간다. `NULL`을 직접 넣으면 NULL이 저장된다.

### 조회 결과로 테이블 만들기 (CTAS)

```sql
CREATE TABLE dept80 AS
SELECT employee_id, last_name, salary * 12 AS annsal, hire_date
FROM   employees
WHERE  department_id = 80;
```

계산식에는 별칭이 꼭 있어야 한다. 열 이름을 정할 수 없기 때문이다. 그리고 CTAS로 복사하면 **NOT NULL을 제외한 제약 조건과 인덱스는 따라오지 않는다.** 복사본에 기본키가 없어 중복 데이터가 들어가는 일이 생길 수 있다.

## ALTER

```sql
ALTER TABLE dept80 ADD    (job_id VARCHAR2(15) DEFAULT 'NO JOB YET');
ALTER TABLE dept80 MODIFY (last_name VARCHAR2(30));    -- 늘리는 것은 안전, 줄이는 것은 주의
ALTER TABLE dept80 DROP COLUMN job_id;
DESC dept80;                                           -- 바꾼 뒤에는 확인
```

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

### 열 레벨과 테이블 레벨

제약은 열 옆에 바로 적을 수도 있고, 마지막에 모아 적을 수도 있다. 열이 두 개 이상 필요한 **복합키**는 테이블 레벨에서만 쓸 수 있고, `NOT NULL`은 열 레벨에서만 쓸 수 있다.

```sql
CREATE TABLE price_history (
  product_id NUMBER(6)   CONSTRAINT price_prod_fk REFERENCES products(product_id),
  start_date DATE,
  end_date   DATE,
  price      NUMBER(8,2) CONSTRAINT price_price_nn NOT NULL,
  CONSTRAINT price_pk      PRIMARY KEY (product_id, start_date),
  CONSTRAINT price_date_ck CHECK (end_date > start_date)
);
```

### 제약을 어기면

```sql
CREATE TABLE chk_test (
  empno NUMBER(3),
  item  VARCHAR2(20) CONSTRAINT chk_test_item_ck CHECK (item IN ('a', 'b', 'c'))
);
INSERT INTO chk_test VALUES (100, 'z');
-- ORA-02290: check constraint (DZUSER.CHK_TEST_ITEM_CK) violated
```

오류 메시지에 제약 이름이 나온다. 이름을 잘 지어 두면 어느 테이블의 어느 열이 문제인지 바로 알 수 있다.

```sql
SELECT constraint_name, constraint_type, search_condition
FROM   user_constraints WHERE table_name = 'CHK_TEST';
```

자식이 있는 기본키는 그냥 지울 수 없고 `ALTER TABLE dept2 DROP PRIMARY KEY CASCADE`처럼 외래키까지 함께 없애야 한다.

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

### 스캔 방식 읽기

| 실행 계획 | 의미 |
| --- | --- |
| `TABLE ACCESS FULL` | 테이블 전체를 읽음 |
| `INDEX UNIQUE SCAN` | 유일한 값 하나를 찾음 (기본키 조회) |
| `INDEX RANGE SCAN` | 인덱스의 일부 구간을 읽음 |

인덱스를 만들어 두면 좋은 열은 조건에 자주 쓰이고, 값의 종류가 많고, 자주 바뀌지 않는 열이다. 성별처럼 종류가 적은 열은 절반씩 읽게 되어 효과가 없다.

### 뜻밖에 인덱스를 못 쓰는 경우

```sql
WHERE UPPER(last_name) = 'ABEL'         -- 열을 가공함
WHERE salary * 12 > 100000              -- 열을 계산함 → salary > 100000 / 12
WHERE last_name LIKE '%bel'             -- 앞이 정해지지 않음
```

## 뷰와 스키마

- **뷰**: 저장된 쿼리. 데이터를 따로 갖지 않으며, 원본을 감추고 일부 열만 공개할 때 쓴다.
- **스키마**: 사용자의 영역. 다른 사용자의 테이블은 `hr.employees`처럼 앞에 이름을 붙이고, 권한도 있어야 조회할 수 있다.

### 시퀀스

겹치지 않는 일련번호를 만들어 주는 객체다.

```sql
CREATE SEQUENCE order_seq START WITH 1000 INCREMENT BY 1;
INSERT INTO orders (order_id, product_id) VALUES (order_seq.NEXTVAL, 10);
```

트랜잭션을 롤백해도 번호는 되돌아가지 않는다. 그래서 중간에 빈 번호가 생길 수 있다. 빈틈없는 번호가 꼭 필요한 업무에는 맞지 않는다.

## 백업 전략

| 구분 | 선택지 |
| --- | --- |
| 범위 | 전체 백업 / 변경분만 하는 증분 백업 |
| 방식 | 서비스를 유지하는 온라인(hot) / 멈추고 하는 오프라인(cold) |

전체 백업을 드물게, 증분 백업을 자주 하는 조합이 일반적이다.
