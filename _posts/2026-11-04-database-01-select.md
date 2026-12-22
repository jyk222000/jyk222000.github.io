---
title: "[Database 1] SELECT 기초: 조회와 조건, 정렬"
date: 2026-11-04 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, oracle, select, where]
description: "데이터의 종류와 SQL 분류, SELECT 실행 순서, WHERE와 ORDER BY 연습 문제"
render_with_liquid: false
---

2장 Database 정리다. SQL 실습은 Oracle과 HR 예제 스키마(employees, departments 등)로 진행했다.

## 데이터의 종류

| 구분 | 특징 | 예 |
| --- | --- | --- |
| 정형 | 스키마가 엄격함 | Oracle, MySQL, MariaDB, PostgreSQL |
| 반정형 | 키-값 규칙은 있지만 유연함 | JSON 로그, MongoDB 문서 |
| 비정형 | 정해진 구조가 없음 | 이미지, 영상, 문서 |

데이터를 모으는 이유는 조회와 분석이다. 데이터 → 정보 → 지식 → 인사이트로 이어진다. 그리고 느린 DB의 가장 흔한 원인은 잘못 작성한 쿼리다. 좋은 쿼리는 **디스크 블록을 적게 읽는 쿼리**다.

## SQL의 분류

| 분류 | 대상 | 명령 |
| --- | --- | --- |
| DQL | 조회 | `SELECT` |
| DML | 행 | `INSERT`, `UPDATE`, `DELETE` |
| DDL | 객체 | `CREATE`, `ALTER`, `DROP` |
| DCL | 권한 | `GRANT`, `REVOKE` |

## SELECT의 실행 순서

쓰는 순서와 실행되는 순서가 다르다.

![FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY 순으로 실행되는 그림](/assets/img/posts/sql-order.svg){: w="800" h="150" }
_SELECT는 뒤에서 두 번째로 실행된다_

그래서 `SELECT`에서 만든 별칭은 `WHERE`에서 쓸 수 없고 `ORDER BY`에서는 쓸 수 있다.

## 열을 고르고 가공하기

```sql
DESC employees;                                 -- 열 이름과 타입 확인

SELECT last_name, salary, 12 * salary + 100     -- 연봉에 100을 더함
FROM   employees;

SELECT last_name, salary, 12 * (salary + 100)   -- 월급에 100을 더한 뒤 12배
FROM   employees;
```

괄호 하나로 결과가 달라진다. 급여가 1000이라면 위는 12,100이고 아래는 13,200이다.

### 별칭과 문자열 잇기

```sql
SELECT employee_id          AS "Emp #",
       last_name || ', ' || job_id AS "Employee and Title"
FROM   employees;
```

별칭에 공백이나 특수 문자를 넣거나 대소문자를 유지하려면 큰따옴표로 감싼다. `||`는 문자열을 잇는다. 이 둘을 쓰면 조회 결과를 문장으로 만들 수 있다.

```sql
SELECT '나의 사번은 ' || employee_id || '이고, ' || job_id || ' 업무를 한다.' AS 자기소개
FROM   employees;
```

값 안에 작은따옴표가 있으면 `q'[ ... ]'`로 감싸 해결한다.

```sql
SELECT q'[Kim's desk]' FROM dual;
```

`dual`은 테이블이 필요 없는 계산을 할 때 쓰는 한 줄짜리 더미 테이블이다.

### 중복 제거

```sql
SELECT DISTINCT department_id FROM employees;
SELECT COUNT(DISTINCT department_id) FROM employees;
```

`DISTINCT`를 붙이면 NULL도 한 줄로 나온다. 하지만 `COUNT(DISTINCT ...)`는 NULL을 세지 않으므로 두 결과의 개수가 하나 차이 날 수 있다.

## WHERE에서 헷갈리는 것들

- `BETWEEN a AND b`는 양 끝을 **포함**한다.
- `AND`가 `OR`보다 먼저다. 섞이면 괄호를 쓴다.
- 데이터는 대소문자를 구분한다. `'whalen'`으로는 `Whalen`을 찾을 수 없다.
- 작은따옴표는 문자·날짜 값, 큰따옴표는 별칭에 쓴다.
- `LIKE`에서 `%`는 0글자 이상, `_`는 정확히 1글자다.

```sql
-- 원본 열을 바꾸면 모든 행에 함수를 적용해야 하고 일반 인덱스도 못 쓴다
WHERE LOWER(last_name) = 'higgins'

-- 입력값을 바꾸면 한 번만 계산하면 된다
WHERE last_name = INITCAP('higgins')
```

### AND와 OR을 섞을 때

```sql
-- 의도: SA_REP이거나 AD_PRES인 사람 중에서 급여가 15,000을 넘는 사람
WHERE job_id = 'SA_REP'
OR    job_id = 'AD_PRES' AND salary > 15000      -- 틀림: SA_REP은 급여와 상관없이 모두 나온다

WHERE (job_id = 'SA_REP' OR job_id = 'AD_PRES')
AND   salary > 15000                              -- 맞음
```

`AND`가 먼저 묶이기 때문이다. 같은 열을 비교한다면 `job_id IN ('SA_REP', 'AD_PRES')`가 더 읽기 쉽다.

### LIKE에서 밑줄 찾기

`_`는 "아무 글자 하나"라서 `'%AD_%'`는 밑줄이 없는 값과도 일치한다. 글자 그대로의 밑줄을 찾으려면 `ESCAPE`를 쓴다.

```sql
SELECT last_name, job_id
FROM   employees
WHERE  job_id LIKE '%AD!_%' ESCAPE '!';
```

### 실행할 때 값 입력받기

```sql
SELECT last_name, email
FROM   employees
WHERE  employee_id = &empno;      -- 실행하면 empno 값을 물어본다
```

`&`는 SQL Developer나 SQL*Plus가 제공하는 치환 기능이다. 애플리케이션에서 이런 식으로 문자열을 끼워 넣으면 **SQL 인젝션**에 노출되므로 바인드 변수를 쓴다.

## ORDER BY

```sql
SELECT last_name, salary, commission_pct
FROM   employees
WHERE  commission_pct IS NOT NULL
ORDER  BY salary DESC, commission_pct DESC;

SELECT last_name, manager_id
FROM   employees
ORDER  BY manager_id DESC NULLS LAST;
```

Oracle은 NULL을 가장 큰 값으로 본다. 내림차순으로 정렬하면 NULL이 맨 위에 오므로, 아래로 보내려면 `NULLS LAST`를 붙인다.

## 연습 문제

**1. 급여가 5,000 초과 12,000 이하이고, 부서가 20 또는 50인 사원을 급여가 높은 순으로**

```sql
SELECT last_name AS "Employee",
       TO_CHAR(salary, '$99,999.0') AS "Monthly Salary"
FROM   employees
WHERE  salary > 5000 AND salary <= 12000
AND    department_id IN (20, 50)
ORDER  BY salary DESC;
```

`BETWEEN 5000 AND 12000`으로 쓰면 5,000도 포함된다. "초과"인지 "이상"인지 문제를 정확히 읽어야 한다. 그리고 `ORDER BY`에는 별칭이 아니라 원래 열 `salary`를 썼다. `TO_CHAR`의 결과는 글자라서 별칭으로 정렬하면 숫자 크기순이 아닐 수 있다.

**2. 1994년에 입사한 사원**

```sql
SELECT last_name, hire_date
FROM   employees
WHERE  hire_date >= DATE '1994-01-01'
AND    hire_date <  DATE '1995-01-01';
```

수업에서는 `hire_date LIKE '94%'`로 풀었다. 날짜를 글자로 자동 변환해 비교하는 방식이라, 날짜 표시 형식이 다른 환경에서는 결과가 나오지 않는다. 범위로 쓰면 설정과 상관없이 정확하고 인덱스도 쓸 수 있다.

**3. SA_ 직무는 커미션 0.2 이상, 나머지는 급여 10,000 이상**

```sql
SELECT first_name, last_name, job_id, salary, commission_pct
FROM   employees
WHERE  (job_id LIKE 'SA!_%' ESCAPE '!'     AND commission_pct >= 0.2)
OR     (job_id NOT LIKE 'SA!_%' ESCAPE '!' AND salary >= 10000);
```

조건이 두 갈래로 나뉠 때는 갈래마다 괄호로 묶는다.
