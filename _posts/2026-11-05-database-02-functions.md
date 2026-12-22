---
title: "[Database 2] 문자·숫자·날짜 함수와 NULL 처리"
date: 2026-11-05 20:00:00 +0900
categories: [Database, SQL]
tags: [database, sql, oracle, function, null]
description: "데이터를 다듬는 단일 행 함수와 형 변환, NULL을 안전하게 다루는 방법"
render_with_liquid: false
---

## 단일 행 함수와 그룹 함수

- **단일 행 함수**: 한 행을 받아 한 결과를 낸다. 100행이면 결과도 100행이다.
- **그룹 함수**: 여러 행을 받아 한 결과를 낸다. [다음 글](/posts/database-03-group-by/)에서 다룬다.

## 문자 함수

| 함수 | 예 | 결과 |
| --- | --- | --- |
| `UPPER`, `LOWER`, `INITCAP` | `INITCAP('steven king')` | `Steven King` |
| `CONCAT` | `CONCAT('a', 'b')` | `ab` (두 개만 가능) |
| `SUBSTR` | `SUBSTR('Oracle', 1, 3)` | `Ora` |
| `SUBSTR` (뒤에서) | `SUBSTR('Oracle', -2, 2)` | `le` |
| `INSTR` | `INSTR('a.b', '.')` | `2` (없으면 0) |
| `LPAD`, `RPAD` | `LPAD('24', 5, '*')` | `***24` |
| `REPLACE` | `REPLACE('IT_PROG', '_', ' ')` | `IT PROG` |
| `TRIM` | `TRIM('  a  ')` | `a` |

문자열 위치는 0이 아니라 **1부터** 센다.

```sql
-- 사내 이메일 주소 만들기
SELECT first_name, last_name, LOWER(email) || '@example.com' AS email
FROM   employees
WHERE  department_id = 80;

-- 성이 'en'으로 끝나는 사람
SELECT last_name FROM employees WHERE SUBSTR(last_name, -2, 2) = 'en';
```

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

### 글자 단위로 바꾸기: TRANSLATE와 REPLACE

`REPLACE`는 **문자열**을 통째로, `TRANSLATE`는 **글자 하나하나**를 짝지어 바꾼다.

```sql
SELECT TRANSLATE('Hello Oracle', 'aeiou', '*****') FROM dual;
-- H*ll* Or*cl*          (대문자 O는 목록에 없어서 그대로)

SELECT TRANSLATE('2026년11월05일', '0123456789년월일', '0123456789') FROM dual;
-- 20261105              (짝이 없는 글자는 지워진다)

SELECT REGEXP_REPLACE('2026년11월05일', '[^0-9]', '') FROM dual;
-- 20261105              (숫자가 아닌 것을 모두 제거)
```

세 번째처럼 정규식을 쓰면 지울 글자를 하나씩 나열하지 않아도 된다.

## 숫자 함수

```sql
SELECT ROUND(345.678), ROUND(345.678, 2), ROUND(345.678, -2), TRUNC(345.678, 1)
FROM   dual;
-- 346   345.68   300   345.6
```

두 번째 값이 음수면 소수점 왼쪽에서 반올림한다. `MOD(10, 3)`은 나머지 1, `POWER(2, 5)`는 32다.

## 날짜 함수

Oracle에서 날짜끼리 빼면 **일수**가 나온다. 그래서 7로 나누면 주가 된다.

```sql
SELECT last_name,
       ROUND(SYSDATE - hire_date)                AS days,
       ROUND((SYSDATE - hire_date) / 7)          AS weeks,
       ROUND(MONTHS_BETWEEN(SYSDATE, hire_date)) AS months
FROM   employees;
```

월은 길이가 제각각이라 30으로 나누지 않고 `MONTHS_BETWEEN`을 쓴다.

| 함수 | 의미 |
| --- | --- |
| `ADD_MONTHS(d, n)` | n개월 뒤. 30주년은 `ADD_MONTHS(hire_date, 12*30)` |
| `NEXT_DAY(d, '금요일')` | 다음 금요일. 요일 이름은 세션 언어를 따른다 |
| `LAST_DAY(d)` | 그 달의 마지막 날 |

## 형 변환

```sql
SELECT TO_CHAR(SYSDATE, 'YYYY/MM/DD DAY HH24:MI:SS') FROM dual;
SELECT TO_CHAR(salary, '$99,999.0')                  FROM employees;
SELECT TO_NUMBER(REPLACE('011.44.1344', '.', ''))    FROM dual;
SELECT TO_DATE('2026-11-05', 'YYYY-MM-DD')           FROM dual;
```

- `9`는 자리가 비면 표시하지 않고 `0`은 0으로 채운다.
- 자릿수가 모자라면 `#######`이 나온다. 넉넉하게 잡는다.
- **월은 `MM`, 분은 `MI`**다. `HH24:MM`으로 쓰면 분 자리에 월이 나온다. 오류가 나지 않아서 찾기 어렵다.

### 함수 겹쳐 쓰기

안쪽부터 실행된다.

```sql
SELECT UPPER(CONCAT(SUBSTR(last_name, 1, 8), '_US')) FROM employees;
-- Higgins → Higgins → Higgins_US → HIGGINS_US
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

### NULL 함수 비교

같은 직원 두 명에게 함수를 적용하면 이렇게 달라진다.

| 식 | 커미션 0.2 | 커미션 NULL |
| --- | --- | --- |
| `NVL(commission_pct, 0)` | 0.2 | 0 |
| `NVL2(commission_pct, 'SAL+COMM', 'SAL')` | SAL+COMM | SAL |
| `commission_pct + 1` | 1.2 | NULL |

`NVL`의 두 값은 타입이 같아야 한다. 숫자 열에 문자를 보여 주려면 먼저 글자로 바꾼다.

```sql
SELECT last_name, NVL(TO_CHAR(commission_pct), 'No Commission') AS comm
FROM   employees;
```

`COALESCE`는 순서대로 살펴 처음으로 NULL이 아닌 값을 고른다. "커미션이 있으면 커미션을 더한 급여를, 없으면 2,000을 더한 급여를"이라는 조건은 이렇게 쓴다.

```sql
SELECT last_name, salary, commission_pct,
       COALESCE(salary + commission_pct * salary, salary + 2000) AS new_salary
FROM   employees;
```

커미션이 NULL이면 첫 번째 식 전체가 NULL이 되는 성질을 거꾸로 이용한 것이다.
