---
title: "[Database 6] DML과 트랜잭션, 락"
date: 2026-11-10 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, dml, transaction, acid, trigger]
description: "데이터를 바꾸는 명령과 트랜잭션이 필요한 이유, 두 세션으로 확인한 락"
render_with_liquid: false
---

## INSERT

```sql
INSERT INTO departments VALUES (70, 'Public Relations', 100, 1700);
INSERT INTO departments (department_id, department_name) VALUES (40, 'Cloud Team');
```

열 이름을 생략하면 모든 값을 테이블 순서대로 넣어야 한다. 나중에 열이 추가되면 바로 깨지므로 **열 이름을 적는 편**이 안전하다. 적지 않은 열에는 NULL이나 기본값이 들어간다.

다른 테이블의 조회 결과를 그대로 넣을 수도 있다.

```sql
INSERT INTO sales_reps (id, name, salary, commission_pct)
SELECT employee_id, last_name, salary, commission_pct
FROM   employees
WHERE  job_id LIKE '%REP%';
```

## DML은 WHERE부터 확인

`UPDATE`와 `DELETE`에서 `WHERE`를 빠뜨리면 전체 행이 바뀐다. 같은 조건으로 `SELECT`를 먼저 실행해 대상을 확인하는 습관을 들인다.

```sql
-- 구조만 복사: 항상 거짓인 조건을 준다
CREATE TABLE sales_reps AS
SELECT employee_id, last_name, salary FROM employees WHERE 0 = 1;
```

### DELETE, TRUNCATE, DROP

| 명령 | 지우는 것 | 되돌리기 | 분류 |
| --- | --- | --- | --- |
| `DELETE` | 조건에 맞는 행 | `ROLLBACK` 가능 | DML |
| `TRUNCATE` | 모든 행 (구조는 남음) | 불가 | DDL |
| `DROP` | 테이블 자체 | 불가 (휴지통에서 복원할 수 있는 경우도 있음) | DDL |

`DELETE`는 되돌릴 수 있게 이전 값을 모두 기록하므로 많은 행을 지우면 오래 걸린다. 전체를 비울 때는 `TRUNCATE`가 빠르지만 실수를 돌이킬 수 없다.

## 트랜잭션과 ACID

| 특성 | 의미 |
| --- | --- |
| 원자성 (Atomicity) | 모두 성공하거나 모두 취소된다 |
| 일관성 (Consistency) | 제약 조건을 항상 만족한다 |
| 고립성 (Isolation) | 동시에 실행돼도 서로 방해하지 않는다 |
| 지속성 (Durability) | 커밋한 결과는 사라지지 않는다 |

같은 행을 두 세션이 건드리면 어떻게 될까? 급여가 4400인 직원으로 실험했다.

![세션 A의 UPDATE 중에 세션 B는 이전 값을 읽고, 같은 행의 UPDATE는 기다리는 시간 흐름](/assets/img/posts/transaction-timeline.svg){: w="800" h="420" }
_읽기는 막히지 않고, 쓰기만 기다린다_

1. A가 `UPDATE`를 하면 해당 행이 잠기고, 바뀌기 전 값이 **undo** 영역에 보관된다.
2. 아직 커밋 전이므로 B가 조회하면 undo를 이용해 만든 **이전 값 4400**이 보인다.
3. B가 같은 행을 수정하려 하면 A가 커밋이나 롤백을 할 때까지 기다린다.

A가 커밋을 잊고 자리를 비우면 B는 계속 멈춰 있다. 트랜잭션은 짧게 유지해야 한다.

DDL을 실행하거나 `exit`로 정상 종료하면 자동으로 커밋되고, 비정상 종료되면 롤백된다. DML 도중 무심코 `CREATE TABLE`을 실행하면 앞의 변경까지 확정되니 주의한다.

### 직접 해 보기

SQL Developer 창을 두 개 띄우면 두 세션으로 실험할 수 있다.

```sql
-- 세션 A
UPDATE employees SET salary = 5000 WHERE employee_id = 200;

-- 세션 B
SELECT salary FROM employees WHERE employee_id = 200;             -- 4400 (이전 값)
UPDATE employees SET salary = 6000 WHERE employee_id = 200;       -- 멈춤

-- 세션 A
COMMIT;                                                           -- 이 순간 B의 UPDATE가 진행된다
```

이 상태에서 B가 커밋하면 최종 값은 6000이다. A가 넣은 5000은 사라졌다. 이런 **갱신 손실**이 문제가 되는 업무라면 읽을 때부터 `SELECT ... FOR UPDATE`로 행을 잠근다.

### 교착 상태

A가 1번 행을 잡고 2번을 기다리고, B가 2번을 잡고 1번을 기다리면 둘 다 영원히 기다린다. DB가 이를 발견해 한쪽을 오류로 끝낸다. 모든 프로그램이 **같은 순서로** 행을 잠그게 만들면 예방할 수 있다.

### SAVEPOINT

```sql
UPDATE employees SET salary = salary * 1.1 WHERE department_id = 60;
SAVEPOINT after_60;
DELETE FROM employees WHERE department_id = 50;
ROLLBACK TO after_60;        -- DELETE만 취소
COMMIT;                      -- 60번 부서 인상만 확정
```

## 트리거: 주문이 들어오면 재고 줄이기

```sql
CREATE OR REPLACE TRIGGER trg_after_insert_order
AFTER INSERT ON orders
FOR EACH ROW
BEGIN
  UPDATE inventory
  SET    stock_quantity = stock_quantity - :NEW.order_quantity
  WHERE  product_id = :NEW.product_id
  AND    stock_quantity >= :NEW.order_quantity;

  IF SQL%ROWCOUNT = 0 THEN
    RAISE_APPLICATION_ERROR(-20001, '재고가 부족합니다.');
  END IF;
END;
/
```

재고를 먼저 조회한 뒤 빼면, 그 사이에 다른 주문이 끼어들 수 있다. 그래서 조건을 `UPDATE`에 넣어 확인과 차감을 한 번에 처리했다.

트리거는 편리하지만 눈에 보이지 않게 실행된다. `INSERT` 한 줄이 다른 테이블을 바꾸고 있다는 사실을 모르면 원인을 찾기 어렵다. 그래서 요즘은 이런 로직을 애플리케이션에 두는 경우도 많다.
