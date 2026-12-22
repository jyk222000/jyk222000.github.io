---
title: "[Database 3] CASE와 GROUP BY로 집계하기"
date: 2026-11-06 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, case, group-by, pivot]
description: "조건 분기, 그룹 함수와 HAVING, 행을 열로 펼치는 집계"
render_with_liquid: false
---

## 조건 분기: DECODE와 CASE

```sql
SELECT last_name, job_id,
       CASE job_id
         WHEN 'IT_PROG'  THEN salary * 1.10
         WHEN 'ST_CLERK' THEN salary * 1.15
         WHEN 'SA_REP'   THEN salary * 1.20
         ELSE salary
       END AS revised_salary
FROM   employees;
```

`DECODE`는 Oracle 전용이고 `CASE`는 표준이다. 범위 조건도 쓸 수 있는 `CASE`가 더 범용적이다.

### 범위로 나누기

`CASE` 뒤에 열을 쓰지 않고 조건을 직접 쓸 수도 있다.

```sql
SELECT last_name, salary,
       CASE WHEN salary <  5000 THEN 'Low'
            WHEN salary < 10000 THEN 'Medium'
            WHEN salary < 20000 THEN 'Good'
            ELSE 'Excellent'
       END AS qualified_salary
FROM   employees;
```

위에서부터 확인해 **처음 맞는 조건에서 멈춘다.** 그래서 두 번째 줄에 `salary >= 5000`을 쓰지 않아도 된다. 순서를 바꿔 `< 20000`을 맨 위에 두면 대부분이 Good이 되어 버린다.

### 원하는 순서로 정렬하기

```sql
SELECT employee_id, first_name, job_id, salary
FROM   employees
ORDER  BY CASE job_id WHEN 'IT_PROG' THEN 1
                      WHEN 'SA_MAN'  THEN 2
                      ELSE 3 END,
          salary DESC;
```

## 그룹 함수

```sql
SELECT AVG(salary), SUM(salary), MAX(salary), MIN(salary)
FROM   employees
WHERE  job_id LIKE '%REP%';

SELECT MIN(hire_date), MAX(hire_date) FROM employees;   -- 날짜와 문자에도 쓸 수 있다
```

`COUNT`는 무엇을 세는지에 따라 결과가 다르다.

| 식 | 세는 것 |
| --- | --- |
| `COUNT(*)` | 전체 행 |
| `COUNT(commission_pct)` | NULL이 아닌 행 |
| `COUNT(DISTINCT department_id)` | NULL을 뺀 종류의 수 |

## GROUP BY와 HAVING

`SELECT`에 쓴 열 중 그룹 함수로 감싸지 않은 것은 반드시 `GROUP BY`에 있어야 한다.

```sql
-- REP 직무를 제외하고, 직무별 급여 합계가 13,000을 넘는 것만
SELECT   job_id, SUM(salary) AS total
FROM     employees
WHERE    job_id NOT LIKE '%REP%'     -- 행 조건은 WHERE
GROUP BY job_id
HAVING   SUM(salary) > 13000         -- 그룹 결과 조건은 HAVING
ORDER BY total DESC;
```

행에 대한 조건은 `WHERE`에 쓴다. 묶기 전에 미리 걸러야 처리할 양이 줄어든다.

`GROUP BY`에 `CASE`를 더하면 행을 열로 펼칠 수도 있다.

```sql
SELECT department_id,
       COUNT(CASE WHEN TO_CHAR(hire_date, 'Q') = '1' THEN 1 END) AS "1분기",
       COUNT(CASE WHEN TO_CHAR(hire_date, 'Q') = '2' THEN 1 END) AS "2분기",
       COUNT(CASE WHEN TO_CHAR(hire_date, 'Q') = '3' THEN 1 END) AS "3분기",
       COUNT(CASE WHEN TO_CHAR(hire_date, 'Q') = '4' THEN 1 END) AS "4분기"
FROM   employees
WHERE  department_id IS NOT NULL
GROUP  BY department_id;
```

### 조건에 맞는 것만 세기

`COUNT(CASE WHEN 조건 THEN 1 END)`가 동작하는 이유는 조건에 맞지 않으면 `CASE`가 NULL을 돌려주고, `COUNT`는 NULL을 세지 않기 때문이다. 여기에 `ELSE 0`을 붙이면 0도 값이라 **전부 세어 버린다.** `SUM`을 쓸 때는 반대로 `ELSE 0`을 붙이는 것이 자연스럽다.

```sql
-- 직무별로 급여가 10,000 이상인 사람의 비율
SELECT job_id,
       COUNT(*) AS total,
       COUNT(CASE WHEN salary >= 10000 THEN 1 END) AS high_cnt,
       ROUND(COUNT(CASE WHEN salary >= 10000 THEN 1 END) / COUNT(*) * 100, 1) AS high_pct
FROM   employees
GROUP  BY job_id;
```

### 연도별 집계

```sql
SELECT TO_CHAR(hire_date, 'YYYY') AS year_hired,
       COUNT(*)                   AS total_emp,
       SUM(salary)                AS total_salary,
       ROUND(AVG(salary), 1)      AS avg_salary
FROM   employees
GROUP  BY TO_CHAR(hire_date, 'YYYY')
ORDER  BY year_hired;
```

`GROUP BY`는 `SELECT`보다 먼저 실행되므로 별칭을 쓰지 않고 식을 그대로 적는다.

### 직무 × 부서 교차표

```sql
SELECT job_id AS "Job",
       SUM(CASE WHEN department_id = 20 THEN salary END) AS "Dept20",
       SUM(CASE WHEN department_id = 50 THEN salary END) AS "Dept50",
       SUM(CASE WHEN department_id = 80 THEN salary END) AS "Dept80",
       SUM(salary) AS "Total"
FROM   employees
GROUP  BY job_id;
```

세로로 긴 데이터를 보고서처럼 가로로 펼치는 방법이다. 엑셀의 피벗 테이블과 같다.

## 소계와 총계: ROLLUP, CUBE

```sql
SELECT department_id, job_id, SUM(salary),
       GROUPING(department_id) AS grp_dept,
       GROUPING(job_id)        AS grp_job
FROM   employees
WHERE  department_id < 50
GROUP  BY ROLLUP(department_id, job_id);
```

| 방식 | 만들어지는 합계 |
| --- | --- |
| `ROLLUP(a, b)` | (a, b)별, a별 소계, 전체 합계 |
| `CUBE(a, b)` | 위에 더해 b별 소계까지 |

소계 행에서는 빠진 열이 NULL로 나온다. 원래 데이터가 NULL인 행과 구분하려고 `GROUPING()`을 쓴다. 값이 1이면 소계 때문에 생긴 NULL이다.

## 연습 문제

**1. 관리자별로 가장 낮은 급여를 구하되, 관리자가 없는 사원은 빼고 최저 급여가 6,000 이상인 그룹만**

```sql
SELECT   manager_id, MIN(salary)
FROM     employees
WHERE    manager_id IS NOT NULL
GROUP BY manager_id
HAVING   MIN(salary) >= 6000
ORDER BY MIN(salary) DESC;
```

**2. 1990년 이후 입사자 중 CLERK을 제외하고, 부서·직무별 인원이 2명 이상이며 평균 급여가 5,000을 넘는 그룹**

```sql
SELECT   department_id, job_id,
         COUNT(*) AS cnt, SUM(salary) AS total, ROUND(AVG(salary)) AS average
FROM     employees
WHERE    hire_date >= DATE '1990-01-01'
AND      job_id NOT LIKE '%CLERK%'
GROUP BY department_id, job_id
HAVING   COUNT(*) >= 2 AND AVG(salary) > 5000
ORDER BY total DESC, cnt DESC;
```

문장을 읽으며 "한 사람을 보고 판단할 수 있는 조건인가?"를 묻는다. 그렇다면 `WHERE`, 묶어 봐야 알 수 있다면 `HAVING`이다.
