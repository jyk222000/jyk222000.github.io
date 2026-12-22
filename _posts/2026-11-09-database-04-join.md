---
title: "[Database 4] JOIN 완전 정리"
date: 2026-11-09 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, join, self-join, outer-join]
description: "조인 종류와 셀프·비동등 조인, 실습에서 실수한 조인 조건"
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

세 번 이상 이어지는 경우도 있다. 매니저의 상사까지 찾으려면 같은 테이블을 세 번 부른다.

![employees 테이블을 사원, 매니저, 매니저의 상사 세 역할로 연결한 셀프 조인](/assets/img/posts/self-join.svg){: w="800" h="250" }
_같은 테이블이지만 별칭마다 역할이 다르다_

```sql
SELECT d.department_name                              AS "부서명",
       m.first_name || ' ' || m.last_name             AS "매니저",
       top_m.first_name || ' ' || top_m.last_name     AS "매니저의 상사",
       COUNT(e.employee_id)                           AS "관리 사원수",
       ROUND(AVG(e.salary))                           AS "팀 평균급여",
       MAX(e.salary) - MIN(e.salary)                  AS "팀내 급여편차"
FROM   employees e
JOIN   employees m      ON e.manager_id    = m.employee_id
JOIN   employees top_m  ON m.manager_id    = top_m.employee_id
JOIN   departments d    ON m.department_id = d.department_id
GROUP  BY d.department_name, m.first_name, m.last_name, top_m.first_name, top_m.last_name
HAVING COUNT(e.employee_id) >= 2
ORDER  BY "팀 평균급여" DESC;
```

`JOIN`은 내부 조인이라 상사가 없는 매니저의 팀은 결과에서 빠진다. 모두 보려면 `top_m`을 `LEFT JOIN`으로 연결해야 한다.

## Oracle 방식과 표준 방식

```sql
-- Oracle 전통 방식: 조인 조건과 필터 조건이 WHERE에 섞인다
SELECT e.last_name, d.department_name, l.city
FROM   employees e, departments d, locations l
WHERE  e.department_id = d.department_id
AND    d.location_id   = l.location_id
AND    l.city = 'Toronto';

-- 표준 방식: 연결은 ON, 필터는 WHERE
SELECT e.last_name, d.department_name, l.city
FROM   employees e
JOIN   departments d ON e.department_id = d.department_id
JOIN   locations   l ON d.location_id   = l.location_id
WHERE  l.city = 'Toronto';
```

결과는 같다. 표준 방식은 조인 조건을 빠뜨리면 문법 오류가 나서 실수로 크로스 조인을 만드는 일이 줄어든다.

## 외부 조인에서 개수 세기

부서별 인원을 구하되 사원이 없는 부서도 0으로 보여 주려면 부서 쪽을 기준으로 삼는다.

```sql
SELECT d.department_id, d.department_name, COUNT(e.employee_id) AS emp_cnt
FROM   departments d
LEFT   JOIN employees e ON e.department_id = d.department_id
GROUP  BY d.department_id, d.department_name
ORDER  BY d.department_id;
```

`COUNT(*)`로 쓰면 사원이 없는 부서도 **1**로 나온다. 짝이 없어도 NULL로 채운 행이 하나 생기기 때문이다. NULL을 세지 않는 `COUNT(e.employee_id)`를 써야 0이 된다.

실습에서는 `employees LEFT JOIN departments`로 풀었는데, 이러면 기준이 사원이라 빈 부서는 나오지 않는다. **모두 보여야 하는 쪽이 왼쪽**이다.

### ON과 WHERE의 차이

```sql
-- 사원이 없는 부서도 남는다
LEFT JOIN employees e ON e.department_id = d.department_id AND e.salary > 10000

-- 사원이 없는 부서가 사라진다: 외부 조인이 내부 조인으로 바뀐 셈
LEFT JOIN employees e ON e.department_id = d.department_id
WHERE e.salary > 10000
```

## 실습에서 틀린 조인

사원이 **과거에 맡았던 직무**를 구하는 문제였다. `job_history`에는 과거 직무가, `employees`에는 현재 직무가 있다.

```sql
SELECT e.last_name, j.job_title, jh.start_date, jh.end_date, d.department_name
FROM   job_history jh
JOIN   employees   e ON e.employee_id   = jh.employee_id
JOIN   jobs        j ON j.job_id        = jh.job_id        -- 과거 직무
JOIN   departments d ON d.department_id = jh.department_id
ORDER  BY e.last_name, jh.start_date;
```

처음에는 `jobs`를 `e.job_id`와 연결했다. 오류 없이 결과가 나오지만, 과거 기간 옆에 **현재 직무**가 표시된다. 조인은 틀려도 그럴듯한 결과를 내기 때문에, 몇 행은 원본과 직접 비교해 봐야 한다.

## 연습: 같은 부서의 동료 찾기

```sql
SELECT e.department_id, e.last_name AS employee, c.last_name AS colleague
FROM   employees e
JOIN   employees c ON  c.department_id = e.department_id
                   AND c.employee_id  <> e.employee_id       -- 자기 자신 제외
ORDER  BY e.department_id, e.last_name;
```
