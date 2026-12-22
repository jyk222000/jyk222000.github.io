---
title: "[Python 2] 조건문, 반복문, 예외 처리"
date: 2026-11-23 20:00:00 +0900
categories: [Python, 파이썬 기초]
tags: [python, if, while, for, exception]
description: "할인 계산기부터 주문 프로그램까지, 입력을 받는 프로그램을 튼튼하게 만들기"
render_with_liquid: false
---

## 조건문

등급 할인과 금액 할인을 함께 적용하는 계산기다.

```python
GRADE_RATE = {"VIP": 0.15, "Gold": 0.10, "Silver": 0.05}

def final_price(grade, price):
    rate = GRADE_RATE.get(grade, 0)
    if price >= 100_000:
        rate += 0.05
    elif price >= 50_000:
        rate += 0.02
    return round(price * (1 - rate))

print(final_price("VIP", 100_000))     # 80000
print(final_price("Gold", 60_000))     # 52800
```

등급별 `if-elif`를 딕셔너리로 바꾸면 등급이 늘어도 조건문이 길어지지 않는다. 금액 조건은 **큰 값부터** 확인해야 한다. 50,000을 먼저 확인하면 100,000원짜리도 2%만 할인된다.

### 버스 요금: 중첩 딕셔너리 조회

버스 종류 → 결제 수단 → 연령대로 세 번 들어가는 요금표를 조회했다.

```python
fares = {
    "간선버스": {
        "교통카드": {"일반": 1500, "청소년": 900, "어린이": 550},
        "현금":     {"일반": None, "청소년": 1000, "어린이": 550},
    },
    "마을버스": {
        "교통카드": {"일반": 1200, "청소년": 600, "어린이": 400},
    },
}

def age_group(age):
    if age >= 19: return "일반"
    if age >= 13: return "청소년"
    if age >= 6:  return "어린이"
    return "무료"

def fare(bus, pay, age):
    group = age_group(age)
    if group == "무료":
        return 0
    if bus not in fares:
        raise ValueError("잘못된 버스 종류입니다.")
    if pay not in fares[bus]:
        raise ValueError("잘못된 요금 종류입니다.")
    price = fares[bus][pay][group]
    if price is None:
        raise ValueError("해당 조건의 요금 정보가 없습니다.")
    return price

print(fare("간선버스", "교통카드", 15))    # 900
```

처음에는 `if` 안에 `if`를 네 번 겹쳐 썼다. **문제가 있으면 먼저 돌려보내는** 방식으로 바꾸니 들여쓰기가 사라지고, 마지막 줄까지 왔다면 정상이라는 것이 분명해졌다. 요금이 0원인 것과 정보가 없는 것(`None`)을 구분한 점도 중요하다.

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

### while로 메뉴 주문받기

```python
menu = {'아메리카노': 2500, '밀크티': 5500, '카페라떼': 3000}
order = {}

while True:
    item = input(f"{' / '.join(menu)} 중 고르세요 (종료: 주문완료) ").strip()
    if item == '주문완료':
        break
    if item not in menu:
        print("메뉴에 없는 상품입니다.")
        continue
    try:
        count = int(input(f"{item} 몇 잔? "))
    except ValueError:
        print("숫자를 입력해 주세요.")
        continue
    if count <= 0:
        print("1잔 이상 입력해 주세요.")
        continue
    order[item] = order.get(item, 0) + count

for item, count in order.items():
    print(f"{item} {count}잔")
print(f"총액 {sum(menu[i] * c for i, c in order.items()):,}원")
```

처음 코드에는 버그가 두 개 있었다.

- 같은 메뉴를 두 번 주문하면 `order[item] = count`가 앞의 수량을 덮어써서 **내역은 줄고 총액은 그대로**였다. `get`으로 더하고 총액을 마지막에 계산해 해결했다.
- `-3`잔을 입력하면 총액이 줄었다. 숫자인지뿐 아니라 **말이 되는 값인지**도 확인해야 한다.

### 커피 자판기

```python
def vend(coffee, money, price=300):
    """(남은 커피, 거스름돈, 메시지)를 돌려준다."""
    if coffee <= 0:
        return coffee, money, "품절입니다."
    if money < price:
        return coffee, money, "금액이 부족합니다."
    return coffee - 1, money - price, "커피가 나왔습니다."

print(vend(10, 500))    # (9, 200, '커피가 나왔습니다.')
print(vend(10, 200))    # (10, 200, '금액이 부족합니다.')
print(vend(0, 500))     # (0, 500, '품절입니다.')
```

입력을 받는 부분과 계산하는 부분을 나누면 `input()` 없이도 함수만 불러 여러 상황을 시험할 수 있다.

## for문 연습

```python
print(sum(range(1, 11)))                                   # 55
print(sum(range(501, 1000, 2)))                            # 187500 (500–1000 사이 홀수)
print(round(sum(1 / i for i in range(1, 101)), 4))         # 5.1874
print(round(sum((-1) ** (i + 1) / i for i in range(1, 101)), 4))   # 0.6882
```

`range(a, b)`는 b를 포함하지 않는다. 가장 자주 틀리는 부분이다.

`break`는 반복을 끝내고, `continue`는 이번 차례만 건너뛴다.

```python
orders = [45000, 0, 82000, 120000, 90000]
for amount in orders:
    if amount == 0:
        continue                       # 취소된 주문은 건너뛰기
    if amount >= 100_000:
        print(f"고액 주문 발견: {amount:,}")
        break                          # 찾았으니 멈추기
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

정제하고 나면 분석은 간단하다.

```python
for p in cleaned:
    print(f"{p['name']}: {p['price'] + p['delivery']:,}원")   # 배송비 포함

average = sum(p['price'] for p in cleaned) / len(cleaned)
print([p['name'] for p in cleaned if p['price'] < average])   # 평균보다 싼 상품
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
