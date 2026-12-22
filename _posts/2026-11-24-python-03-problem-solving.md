---
title: "[Python 3] 문제 풀이로 익히는 파이썬"
date: 2026-11-24 20:00:00 +0900
categories: [Python, 파이썬 기초]
tags: [python, algorithm, prime, caesar-cipher, sort]
description: "소수, 암스트롱 수, IP 변환, 시저 암호, 계산기와 버블 정렬"
render_with_liquid: false
---

수업에서 푼 문제들을 다시 풀고, 처음 코드의 문제점을 함께 정리했다. 결과는 모두 직접 실행해 확인했다.

## 1. 구간 안의 소수 찾기

```python
def is_prime(n):
    if n < 2:
        return False
    for d in range(2, int(n ** 0.5) + 1):
        if n % d == 0:
            return False
    return True

for start, end in [(1, 10), (10, 30), (20, 100)]:
    primes = [n for n in range(start, end + 1) if is_prime(n)]
    print(f"{start}–{end}: {len(primes)}개 {primes[:6]}")
# 1–10: 4개 [2, 3, 5, 7]
# 10–30: 6개 [11, 13, 17, 19, 23, 29]
# 20–100: 17개 [23, 29, 31, 37, 41, 43]
```

처음에는 2부터 n-1까지 모두 나눠 봤다. 하지만 약수는 짝을 이루므로 **제곱근까지만** 확인하면 충분하다. 36의 약수는 (2,18), (3,12), (4,9), (6,6)이고 짝 중 작은 쪽은 항상 6 이하다. 100만 근처의 수라면 100만 번이 아니라 1,000번이면 끝난다.

파이썬에는 `for-else`라는 문법도 있다. `break` 없이 반복이 끝났을 때만 `else`가 실행되어, 처음 풀이에서는 이것으로 소수를 판별했다.

## 2. 암스트롱 수

각 자리 수를 세제곱해 더했을 때 자기 자신이 되는 세 자리 수를 찾는다. 153은 1 + 125 + 27이라 해당한다.

```python
print([n for n in range(100, 1000) if n == sum(int(d) ** 3 for d in str(n))])
# [153, 370, 371, 407]
```

숫자를 문자열로 바꾸면 한 글자씩 꺼낼 수 있다. 몫과 나머지(`n // 100`, `n % 100 // 10`)로 자리를 나누는 방법도 있지만 자릿수가 바뀌면 코드를 고쳐야 한다.

## 3. 합의 제곱과 제곱의 합

```python
def difference(n):
    return sum(range(1, n + 1)) ** 2 - sum(i * i for i in range(1, n + 1))

print(difference(5))      # 170  (225 - 55)
```

## 4. 구구단의 합

1단부터 X단까지 더하되 2×2, 8×8 같은 자기 곱은 뺀다. X는 1–9로 제한한다.

```python
def gugudan_sum(x):
    x = max(1, min(x, 9))
    return sum(a * b for a in range(1, x + 1) for b in range(1, 10) if a != b)

print(gugudan_sum(1), gugudan_sum(2), gugudan_sum(3))   # 44 130 256
print(gugudan_sum(15) == gugudan_sum(9))                # True
```

수업 때 적어 둔 코드는 `range(1, maxDan)`으로 되어 있어 마지막 단이 빠졌다. 3을 넣으면 256이 아니라 130이 나온다. 문제에 있는 실행 결과와 비교하지 않았다면 모르고 지나갔을 버그다.

## 5. 이진수를 IP 주소로

IP 주소는 32비트이고, 8비트씩 끊어 10진수로 읽은 것이 우리가 아는 표기다.

```python
bits = "11001011100001001110010110000000"
octets = [str(int(bits[i:i + 8], 2)) for i in range(0, 32, 8)]
print(".".join(octets))          # 203.132.229.128
```

`int(문자열, 2)`는 문자열을 2진수로 해석한다. 반대 방향은 형식 지정으로 된다.

```python
ip = "192.168.56.101"
print("".join(f"{int(o):08b}" for o in ip.split(".")))
# 11000000101010000011100001100101
```

서브넷의 `/24`는 이 32비트 중 앞의 24비트가 네트워크 부분이라는 뜻이다. 실제 업무에서는 표준 모듈 `ipaddress`를 쓰면 편하다.

## 6. 시저 암호

알파벳을 세 칸씩 밀어 쓰는 암호다. x, y, z는 a, b, c로 돌아온다.

```python
def caesar(text, shift):
    result = []
    for ch in text.lower():
        if 'a' <= ch <= 'z':
            ch = chr((ord(ch) - ord('a') + shift) % 26 + ord('a'))
        result.append(ch)
    return "".join(result)

print(caesar("ZxyHello", 3))         # cabkhoor
print(caesar("Hello, World", 3))     # khoor, zruog
print(caesar("khoor, zruog", -3))    # hello, world
```

나머지 연산(`% 26`)이 끝에서 처음으로 돌아오는 일을 해 준다. 처음 코드는 x–z를 따로 처리했고, 공백과 쉼표까지 세 칸씩 밀어 다른 기호로 바꿔 버렸다. 복호화는 입력값이 아니라 빈 변수를 반복하고 있어서 아무것도 출력하지 않았다. 암호화와 복호화를 한 함수로 합치면 이런 실수가 줄어든다.

이동할 수 있는 경우가 25가지뿐이라 실제 보안에는 쓸 수 없다.

## 7. 파일에서 읽는 계산기

`5 * 5`처럼 적힌 식을 한 줄씩 계산한다. 0으로 나누면 오류 대신 안내 문구를 보여 준다.

```python
import operator

OPS = {
    '+': operator.add, '-': operator.sub, '*': operator.mul, '**': operator.pow,
    '/': operator.truediv, '//': operator.floordiv, '%': operator.mod,
}

def calculate(line):
    left, op, right = line.split()
    if op not in OPS:
        return f"{line} → 알 수 없는 연산자"
    try:
        return f"{line} = {OPS[op](int(left), int(right))}"
    except ZeroDivisionError:
        return f"{line} → 나누는 수가 0이면 처리 불가능"

for line in ["5 * 5", "15 % 2", "22 / 4", "15 // 0", "3 & 4"]:
    print(calculate(line))
# 5 * 5 = 25
# 15 % 2 = 1
# 22 / 4 = 5.5
# 15 // 0 → 나누는 수가 0이면 처리 불가능
# 3 & 4 → 알 수 없는 연산자
```

연산자와 함수를 딕셔너리로 짝지으면 `if-elif`를 일곱 번 쓰지 않아도 된다. `eval("5 * 5")`이 가장 짧지만 파일에 적힌 **아무 코드나 실행**하게 되므로 쓰면 안 된다.

## 8. 단어 찾아 정렬하기

```python
words = ["information", "friends", "apple", "forever"]
found = [w for w in words if "f" in w]
print(sorted(found))     # ['forever', 'friends', 'information']
```

정렬 과정을 이해하려고 버블 정렬도 직접 만들었다. 옆의 값과 비교해 큰 것을 뒤로 보내는 일을 반복한다.

```python
def bubble_sort(items):
    items = list(items)                      # 원본은 바꾸지 않는다
    for i in range(len(items) - 1):
        swapped = False
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
                swapped = True
        if not swapped:                      # 한 번도 안 바꿨다면 이미 정렬됨
            break
    return items

print(bubble_sort([5, 1, 4, 2, 8]))          # [1, 2, 4, 5, 8]
```

원리를 배우기에는 좋지만 데이터가 10배 늘면 시간이 100배 늘어난다. 실제로는 내장 `sorted()`를 쓴다.
