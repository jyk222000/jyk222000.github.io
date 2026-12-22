---
title: "[Database 1] SQL 기초: 조회, 함수, 그룹"
date: 2026-11-06 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, oracle, null, group-by]
description: "정형·비정형 데이터부터 SELECT 실행 순서, NULL 처리, 그룹 함수까지"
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

## NULL은 0이 아니다

NULL은 "알 수 없는 값"이다. 비교도 계산도 할 수 없고, `NULL + 10`은 NULL이다. 비교는 `=`가 아니라 `IS NULL`로 한다.

| 함수 | 동작 |
| --- | --- |
| `NVL(a, b)` | a가 NULL이면 b |
| `NVL2(a, b, c)` | a가 NULL이 아니면 b, NULL이면 c |
| `NULLIF(a, b)` | 둘이 같으면 NULL, 다르면 a |
| `COALESCE(a, b, c…)` | 처음으로 NULL이 아닌 값 |

```sql
-- 커미션이 없는 직원의 연봉이 NULL이 되지 않게
SELECT last_name,
       salary * 12 + salary * 12 * NVL(commission_pct, 0) AS annual_salary
FROM   employees;
```

그룹 함수는 NULL을 제외하고 계산한다. 그래서 `AVG(commission_pct)`는 "커미션을 받는 사람들의 평균"이고, 전체 직원 평균을 원하면 `AVG(NVL(commission_pct, 0))`이라고 써야 한다. 의도에 따라 결과가 완전히 달라진다.

## 자주 쓴 함수

```sql
-- 이메일은 앞 2글자만, 급여는 10자리로 마스킹
SELECT first_name,
       LPAD(salary, 10, '*')           AS masked_salary,
       SUBSTR(email, 1, 2) || '****'   AS masked_email
FROM   employees;

-- 근속 기간을 'n년 n개월'로
SELECT last_name,
       TRUNC(MONTHS_BETWEEN(SYSDATE, hire_date) / 12) || '년 ' ||
       TRUNC(MOD(MONTHS_BETWEEN(SYSDATE, hire_date), 12)) || '개월' AS tenure
FROM   employees;
```

`LENGTH`는 글자 수, `VSIZE`는 바이트 수를 센다. 영문은 같게 나오지만 한글은 다르다.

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
