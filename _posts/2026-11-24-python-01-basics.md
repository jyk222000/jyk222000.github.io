---
title: "[Python 1] 자료형과 제어문, 그리고 실습에서 만난 버그들"
date: 2026-11-24 20:00:00 +0900
categories: [Python, 파이썬 기초]
tags: [python, list, dict, deque, exception]
description: "문자열, 리스트, 딕셔너리와 반복문을 로그 분석·주문 예제로 익히고, 자주 낸 실수를 정리"
render_with_liquid: false
---

3장 Python의 목표는 문법 자체보다 **데이터를 읽고, 정제하고, 보여 주는 것**이었다. 인프라 업무에서도 로그 분석과 자동화에 그대로 쓰인다.

## 문자열

`input()`은 항상 문자열을 돌려준다. 계산하려면 `int(input())`처럼 바꿔야 한다.

```python
user_id, region, date = 7, "SEO", "20231025"
print(f"ORD_{date}_{region}_{user_id:03d}.csv")   # ORD_20231025_SEO_007.csv

print(f"{87.5:.1f}점, {0.875:.1%}, {1250000:,}원")  # 87.5점, 87.5%, 1,250,000원
```

`{score:1f}`와 `{score:.1f}`는 다르다. 점이 없으면 소수 자릿수가 아니라 최소 너비 지정이라 `87.500000`이 나온다.

| 메서드 | 용도 |
| --- | --- |
| `split()`, `join()` | 나누기, 합치기 |
| `replace()` | 바꾸기 |
| `strip()` | 앞뒤 공백·줄바꿈 제거 |
| `find()` | 위치 찾기, 없으면 `-1` (`index()`는 오류) |

## 리스트: 스택과 큐

```python
a = [1, 2, 3]
a[1:2] = ['x', 'y']    # [1, 'x', 'y', 3]   구간을 원소들로 교체
a[1] = ['x', 'y']      # [1, ['x', 'y'], 'y', 3]   한 칸에 리스트를 통째로
```

![스택은 마지막에 넣은 것을 먼저, 큐는 처음 넣은 것을 먼저 꺼내는 그림](/assets/img/posts/stack-queue.svg){: w="800" h="260" }
_뒤로 가기는 스택, 작업 대기열은 큐_

```python
from collections import deque

history = ['구글', '네이버', '다음']
history.pop()                     # '다음'

tasks = deque(['메일 전송', '보고서 출력'])
tasks.append('데이터 백업')
tasks.popleft()                   # '메일 전송'
```

리스트에서 `pop(0)`을 하면 뒤의 원소를 모두 한 칸씩 당겨야 해서 느리다. 큐에는 `deque`를 쓴다.

### 리스트 컴프리헨션

```python
logs = [
    '10:01:05 [INFO] User logged in.',
    '10:01:10 [ERROR] Database connection failed.',
    '10:01:15 [WARNING] Low disk space on /dev/sda1.',
]
alerts = [l for l in logs if '[ERROR]' in l or '[WARNING]' in l]
has_error = any('[ERROR]' in l for l in logs)
```

## 딕셔너리: 세기와 찾기

단어나 문자를 세는 코드는 거의 매일 나왔다.

```python
from collections import Counter

counts = {}
for w in words:
    counts[w] = counts.get(w, 0) + 1    # 없으면 0에서 시작

Counter(words).most_common(5)           # 같은 일을 하는 표준 도구
```

키가 없을 수 있다면 `d[key]` 대신 `d.get(key)`를 쓴다. 중첩된 버스 요금표를 조회하는 실습에서는 `get`과 `None` 검사로 잘못된 입력을 처리했다.

## 반복문과 예외 처리

사용자 입력을 받는 프로그램은 숫자 대신 문자가 들어와도 멈추면 안 된다.

```python
import random

answer, tries = random.randint(1, 100), 0
while True:
    try:
        guess = int(input("1–100: "))
    except ValueError:
        print("숫자를 입력해 주세요.")
        continue
    if not 1 <= guess <= 100:
        print("범위를 벗어났습니다.")
        continue

    tries += 1
    if guess == answer:
        print(f"{tries}번 만에 정답!")
        break
    print("Down" if guess > answer else "Up")
```

`except:`만 쓰면 `Ctrl+C`까지 잡아 버려 프로그램을 끌 수 없게 된다. 잡을 예외의 종류를 적는다.

목록에 번호가 필요하면 `enumerate`를 쓴다.

```python
for no, (name, score) in enumerate(zip(names, scores), start=1):
    print(f"{no}번 {name}: {'합격' if score >= 60 else '불합격'}")
```

## 숫자 정제

수집한 데이터의 가격은 대부분 문자열이다.

```python
products = [
    {"name": "무선 키보드",   "price": "50,000원", "delivery": "무료배송"},
    {"name": "게이밍 마우스", "price": "35,000원", "delivery": "3,000원"},
]

def to_won(s):
    return 0 if s == "무료배송" else int(s.replace("원", "").replace(",", ""))

cleaned = [{**p, "price": to_won(p["price"]), "delivery": to_won(p["delivery"])}
           for p in products]
```

## 실습 코드에서 찾은 버그

정리하면서 다시 읽어 보니 조용히 잘못 동작하던 코드가 있었다. 오류가 나지 않아서 더 위험하다.

**1. 문자열 `"False"`는 참이다**

```python
available = input("구매 가능? [True | False] ")
if available:                 # 잘못: "False"를 입력해도 통과한다
    order()
if available == "True":       # 이렇게 비교해야 한다
    order()
```

**2. 컴프리헨션의 변수 이름이 다르다**

```python
prices = [i['price'] for p in cleaned]   # 앞 반복문의 i가 남아 있으면 같은 값만 반복된다
prices = [p['price'] for p in cleaned]
```

**3. `sum`을 변수 이름으로 쓰기**

```python
sum = 0            # 이후 sum(...) 함수를 쓸 수 없다
total = 0          # 내장 함수 이름은 피한다
```
