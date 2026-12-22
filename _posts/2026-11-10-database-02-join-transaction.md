---
title: "[Database 2] JOIN, 서브쿼리, 트랜잭션"
date: 2026-11-10 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, join, subquery, transaction, acid]
description: "조인 종류와 셀프 조인, 순위 함수, 트랜잭션과 락이 동작하는 순서"
render_with_liquid: false
---

## JOIN

나눠 저장한 테이블을 공통 열로 다시 연결한다. 테이블 N개를 연결하려면 조인 조건이 최소 **N-1개** 필요하다. 조건을 빠뜨리면 모든 조합이 나온다. 직원 20명과 부서 8개라면 160행이다(크로스 조인).

![INNER, LEFT, RIGHT, FULL 조인의 결과 범위](/assets/img/posts/join-types.svg){: w="800" h="250" }
_조인 종류별 결과_

```sql
-- 표준 SQL
SELECT e.last_name, d.department_name
FROM   employees e
JOIN   departments d ON e.department_id = d.department_id;

-- 부서가 없는 직원까지 보려면
SELECT e.last_name, d.department_name
FROM   employees e
LEFT JOIN departments d ON e.department_id = d.department_id;
```

`NATURAL JOIN`은 이름이 같은 열을 자동으로 찾아 연결한다. 편해 보이지만 우연히 이름이 같은 열이 더 있으면 엉뚱한 조건이 추가되므로, `ON`이나 `USING`으로 명시하는 편이 안전하다.

### 셀프 조인

직원의 상사도 직원이다. 같은 테이블을 별칭 두 개로 불러 연결한다.

```sql
-- 자신의 상사보다 먼저 입사한 직원
SELECT w.last_name AS worker, m.last_name AS manager
FROM   employees w
JOIN   employees m ON w.manager_id = m.employee_id
WHERE  w.hire_date < m.hire_date;
```

### 비동등 조인

`=`이 아닌 조건으로도 연결할 수 있다. 급여가 어느 등급 구간에 속하는지 찾을 때 쓴다.

```sql
SELECT e.last_name, e.salary, j.grade_level
FROM   employees e
JOIN   job_grades j ON e.salary BETWEEN j.lowest_sal AND j.highest_sal;
```

## 서브쿼리

아직 모르는 값을 다른 `SELECT`로 구해서 쓴다. 결과가 한 행이면 `=`, 여러 행이면 `IN`, `ANY`, `ALL`을 쓴다.

- `> ALL (…)`: 최댓값보다 크다
- `< ALL (…)`: 최솟값보다 작다
- `< ANY (…)`: 최댓값보다 작기만 하면 된다

`FROM` 절에 넣은 서브쿼리는 **인라인 뷰**라고 부르고, 임시 테이블처럼 쓴다. 수업에서는 서브쿼리가 조인보다 유리한 경우가 많다고 배웠지만, 옵티마이저가 서로 바꿔 실행하기도 하므로 실행 계획으로 확인하는 것이 정확하다.

## 순위 구하기

```sql
SELECT last_name, salary,
       RANK()       OVER (ORDER BY salary DESC) AS rank,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM   employees;
```

급여가 100, 90, 90, 80이라면 결과는 이렇게 달라진다.

| 급여 | RANK | DENSE_RANK | ROW_NUMBER |
| --- | --- | --- | --- |
| 100 | 1 | 1 | 1 |
| 90 | 2 | 2 | 2 |
| 90 | 2 | 2 | 3 |
| 80 | **4** | **3** | **4** |

`PARTITION BY`를 더하면 부서별 순위처럼 그룹 안에서 순위를 매긴다. 6–10위만 뽑으려면 순위를 먼저 구해 별칭으로 고정한 뒤 바깥에서 거른다.

```sql
SELECT *
FROM  (SELECT last_name, salary,
              ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
       FROM employees)
WHERE rn BETWEEN 6 AND 10;
```

부서 평균을 직원 옆에 붙이는 것도 윈도우 함수를 쓰면 한 줄로 끝난다.

```sql
SELECT last_name, salary,
       ROUND(AVG(salary) OVER (PARTITION BY department_id)) AS dept_avg
FROM   employees;
```

## DML은 WHERE부터 확인

`UPDATE`와 `DELETE`에서 `WHERE`를 빠뜨리면 전체 행이 바뀐다. 같은 조건으로 `SELECT`를 먼저 실행해 대상을 확인하는 습관을 들인다.

```sql
-- 구조만 복사: 항상 거짓인 조건을 준다
CREATE TABLE sales_reps AS
SELECT employee_id, last_name, salary FROM employees WHERE 0 = 1;
```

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
