---
title: "[Database 5] 서브쿼리와 윈도우 함수"
date: 2026-11-10 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, subquery, window-function, cte]
description: "서브쿼리의 종류, Top-N과 순위, 같은 문제를 세 가지 방법으로 풀기"
render_with_liquid: false
---

## 서브쿼리

아직 모르는 값을 다른 `SELECT`로 구해서 쓴다. 결과가 한 행이면 `=`, 여러 행이면 `IN`, `ANY`, `ALL`을 쓴다.

- `> ALL (…)`: 최댓값보다 크다
- `< ALL (…)`: 최솟값보다 작다
- `< ANY (…)`: 최댓값보다 작기만 하면 된다

`FROM` 절에 넣은 서브쿼리는 **인라인 뷰**라고 부르고, 임시 테이블처럼 쓴다. 수업에서는 서브쿼리가 조인보다 유리한 경우가 많다고 배웠지만, 옵티마이저가 서로 바꿔 실행하기도 하므로 실행 계획으로 확인하는 것이 정확하다.

### 단일 행 서브쿼리

```sql
-- Taylor와 같은 직무이면서 급여는 더 많은 사원
SELECT last_name, job_id, salary
FROM   employees
WHERE  job_id = (SELECT job_id FROM employees WHERE last_name = 'Taylor')
AND    salary > (SELECT salary FROM employees WHERE last_name = 'Taylor');
```

Taylor가 두 명이면 서브쿼리가 두 행을 돌려줘 `ORA-01427: single-row subquery returns more than one row` 오류가 난다. 이름처럼 중복될 수 있는 값 대신 사번 같은 기본키로 찾는 것이 안전하다.

### 다중 행 서브쿼리

```sql
-- 도시 이름이 T로 시작하는 곳에서 일하는 사원
SELECT employee_id, last_name, department_id
FROM   employees
WHERE  department_id IN (SELECT department_id FROM departments
                         WHERE  location_id IN (SELECT location_id FROM locations
                                                WHERE  city LIKE 'T%'));
```

> `NOT IN`은 조심해야 한다. 서브쿼리 결과에 NULL이 하나라도 있으면 **결과가 0건**이 된다. NULL과의 비교는 참도 거짓도 아니기 때문이다. `NOT EXISTS`를 쓰거나 서브쿼리에서 NULL을 뺀다.
{: .prompt-warning }

### 그룹의 그룹

"평균 급여가 가장 낮은 직무"처럼 집계 결과를 다시 집계할 때도 쓴다.

```sql
SELECT job_id, AVG(salary)
FROM   employees
GROUP  BY job_id
HAVING AVG(salary) = (SELECT MIN(AVG(salary)) FROM employees GROUP BY job_id);
```

### 복잡한 문제는 나눠서

"가장 많은 사람이 입사한 요일에 들어온 사원"은 한 번에 쓰기 어렵다. 세 단계로 나누면 풀린다.

1. 요일별 인원수의 최댓값을 구한다.
2. 그 인원수를 가진 요일을 찾는다.
3. 그 요일에 입사한 사원을 찾는다.

```sql
SELECT last_name, TO_CHAR(hire_date, 'DAY') AS hired_day
FROM   employees
WHERE  TO_CHAR(hire_date, 'D') IN (
         SELECT TO_CHAR(hire_date, 'D') FROM employees
         GROUP  BY TO_CHAR(hire_date, 'D')
         HAVING COUNT(*) = (SELECT MAX(COUNT(*)) FROM employees
                            GROUP  BY TO_CHAR(hire_date, 'D')));
```

바깥 조건을 `=`가 아니라 `IN`으로 쓴 이유는 공동 1위 요일이 있을 수 있어서다.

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

### ROWNUM의 함정

```sql
SELECT ROWNUM, last_name, salary
FROM   employees
WHERE  ROWNUM <= 5
ORDER  BY salary DESC;        -- 틀림: 아무 5명을 뽑은 뒤 정렬한다
```

`ROWNUM`은 정렬 전에 매겨진다. 정렬한 결과를 서브쿼리로 감싼 뒤 번호를 매겨야 한다. Oracle 12c부터는 더 간단한 문법이 있다.

```sql
SELECT last_name, salary FROM employees
ORDER  BY salary DESC
FETCH  FIRST 5 ROWS ONLY;

SELECT last_name, salary FROM employees
ORDER  BY salary DESC
OFFSET 5 ROWS FETCH NEXT 5 ROWS ONLY;     -- 6–10위
```

### NTILE: 등급 나누기

```sql
SELECT last_name, salary,
       DECODE(NTILE(4) OVER (ORDER BY salary DESC), 1, 'A', 2, 'B', 3, 'C', 'D') AS grade
FROM   employees;
```

사람 수를 기준으로 4등분한다. 급여가 같아도 경계에 걸리면 다른 등급이 될 수 있다.

## 한 문제, 세 가지 풀이

"사원과 그 부서의 평균 급여를 함께 보여라."

```sql
-- 1. 셀프 조인 + GROUP BY
SELECT e1.last_name, e1.salary, e1.department_id, ROUND(AVG(e2.salary)) AS avg_sal
FROM   employees e1 JOIN employees e2 ON e1.department_id = e2.department_id
GROUP  BY e1.employee_id, e1.last_name, e1.salary, e1.department_id;

-- 2. 인라인 뷰
SELECT e.last_name, e.salary, e.department_id, a.avg_sal
FROM   employees e
JOIN  (SELECT department_id, ROUND(AVG(salary)) AS avg_sal
       FROM   employees GROUP BY department_id) a
  ON   e.department_id = a.department_id;

-- 3. 윈도우 함수
SELECT last_name, salary, department_id,
       ROUND(AVG(salary) OVER (PARTITION BY department_id)) AS avg_sal
FROM   employees;
```

1번은 부서원 수만큼 행이 불어났다가 다시 묶이므로 부서가 클수록 불리하다. 3번은 테이블을 한 번만 읽는다. `GROUP BY`에 `employee_id`를 넣은 것도 중요하다. 이름과 급여가 같은 동명이인이 한 줄로 합쳐지는 것을 막는다.

2번에 조건을 하나 더하면 "자기 부서 평균보다 많이 받는 사원"도 바로 구할 수 있다. `WHERE e.salary > a.avg_sal`.

## WITH: 이름 붙인 서브쿼리

```sql
-- 전체 급여의 1/8보다 많이 쓰는 부서
WITH summary AS (
  SELECT d.department_name, SUM(e.salary) AS dept_total
  FROM   employees e JOIN departments d ON e.department_id = d.department_id
  GROUP  BY d.department_name
)
SELECT department_name, dept_total
FROM   summary
WHERE  dept_total > (SELECT SUM(dept_total) / 8 FROM summary)
ORDER  BY dept_total DESC;
```

같은 서브쿼리를 두 번 쓰지 않아도 되고, 위에서 아래로 읽히니 이해하기 쉽다.
