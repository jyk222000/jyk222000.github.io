---
title: "[Python 1] 문자열, 리스트, 튜플, 딕셔너리"
date: 2026-11-20 20:00:00 +0900
categories: [Python, 파이썬 기초]
tags: [python, string, list, tuple, dict]
description: "파이썬 자료형을 로그 분석, 로또, 재고 관리 예제로 익히기"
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

제목 목록에서 관심 있는 기사만 고르는 것도 같은 방식이다.

```python
titles = [
    '애플, 새로운 스마트폰 공개',
    '글로벌 인공지능 기술 경쟁 심화',
    '오늘의 날씨: 전국 맑음',
    '네이버, 생성형 AI 서비스 출시',
]
keywords = ('인공지능', 'AI')
ai_titles = [t for t in titles if any(k in t for k in keywords)]
print(ai_titles)
# ['글로벌 인공지능 기술 경쟁 심화', '네이버, 생성형 AI 서비스 출시']
```

수업에서는 `if '인공지능' in t or 'AI' in t`로 썼다. 키워드를 따로 빼 두면 조건이 늘어도 목록만 고치면 된다.

### 뒤집기와 번호 붙이기

```python
nums = list(range(5))
print(nums[::-1])               # [4, 3, 2, 1, 0]   새 리스트
print(list(reversed(nums)))     # [4, 3, 2, 1, 0]   반복자를 리스트로
print(nums)                     # [0, 1, 2, 3, 4]   원본은 그대로

planets = ['수성', '금성', '지구']
for i, name in enumerate(planets, start=1):
    print(f"{i}번째 행성: {name}")
```

`nums.reverse()`는 원본을 직접 뒤집고 `None`을 돌려준다. `result = nums.reverse()`라고 쓰면 `result`가 `None`이 된다.

### 로또 번호 뽑기

```python
import random

for game in range(1, 4):
    numbers = sorted(random.sample(range(1, 46), 6))
    print(f"로또번호[{game}]: {numbers}")
```

수업에서는 45개를 섞고 하나씩 꺼내는 과정을 6번 반복했다. `random.sample`은 중복 없이 뽑는 일을 한 번에 해 준다. 참고로 `random`은 예측할 수 있는 난수라서 비밀번호나 토큰을 만들 때는 `secrets` 모듈을 쓴다.

## 튜플: 바꿀 수 없는 묶음

```python
people = (('Alice', 30), ('Bob', 22), ('Charlie', 15))
print(people[1][0])       # Bob
print(people[2][1])       # 15

name, age = people[0]     # 풀어서 받기
# people[0] = ('Dave', 40)   → TypeError
```

바뀌면 안 되는 값에 쓴다. 변경할 수 없기 때문에 딕셔너리의 키로도 쓸 수 있다. 함수가 값을 여러 개 돌려줄 때도 실제로는 튜플로 묶여 나온다.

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

### 중첩된 설정 읽기

```python
config = {
    'database': {'host': 'localhost', 'port': 5432},
    'logging_level': 'INFO',
}
print(config['database']['host'])                      # localhost
print(config.get('cache', {}).get('host', '설정 없음'))  # 설정 없음
```

두 번째 줄처럼 `get`의 기본값으로 빈 딕셔너리를 주면 중간 단계가 없어도 오류가 나지 않는다. API 키나 비밀번호는 코드에 적지 않고 환경 변수에서 읽는다.

### 두 리스트를 짝지어 딕셔너리로

```python
korean  = ['태양', '수성', '금성']
english = ['Sun', 'Mercury', 'Venus']
print(dict(zip(korean, english)))
# {'태양': 'Sun', '수성': 'Mercury', '금성': 'Venus'}
```

### 재고 관리: 추가, 변경, 삭제

```python
inventory = {
    'P001': {'name': '노트북', 'quantity': 10, 'price': 1500000},
    'P002': {'name': '모니터', 'quantity': 5,  'price': 300000},
}

def add_product(code, name, quantity, price):
    if code in inventory:
        raise ValueError(f"이미 있는 상품 코드입니다: {code}")
    inventory[code] = {'name': name, 'quantity': quantity, 'price': price}

def update_stock(code, quantity):
    if code not in inventory:
        raise KeyError(f"상품이 존재하지 않습니다: {code}")
    inventory[code]['quantity'] = quantity

def delete_product(code):
    return inventory.pop(code, None)      # 없으면 None

add_product('P003', '마우스', 10, 30000)
update_stock('P001', 8)
delete_product('P002')
print(list(inventory))                    # ['P001', 'P003']
```

처음 코드는 같은 코드로 추가하면 기존 상품을 조용히 덮어썼다. 데이터를 바꾸는 함수는 예상 밖의 상황에서 **조용히 넘어가지 않고 알려야** 한다.
