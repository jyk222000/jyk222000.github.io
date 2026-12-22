---
title: "[Python 4] 파일 입출력과 함수"
date: 2026-11-25 20:00:00 +0900
categories: [Python, 파이썬 기초]
tags: [python, file, function, wordcloud]
description: "파일을 읽고 쓰고, 단어를 세고, 주식 목록 리포트를 만들기"
render_with_liquid: false
---

## 파일 다루기

파일을 연다는 것은 내용을 다룰 수 있도록 운영체제에 통로를 요청하는 일이다. `with`를 쓰면 오류가 나도 자동으로 닫힌다.

```python
with open("todo.txt", "w", encoding="utf-8") as f:    # w: 덮어쓰기, a: 이어 쓰기, r: 읽기
    f.write("1. with문 복습하기\n")

with open("stockcode.txt", encoding="utf-8") as f:
    for no, line in enumerate(f, start=1):            # 한 줄씩 읽어 메모리를 아낀다
        print(no, line.rstrip())
```

`enumerate(f.readline())`이라고 쓰면 첫 줄의 **글자**를 하나씩 반복한다. 여러 줄을 읽으려면 파일 객체를 그대로 반복하거나 `readlines()`를 쓴다.

화면 출력을 파일로 보낼 때 `sys.stdout`을 바꾸는 방법도 배웠는데, 되돌리는 것을 잊으면 이후 출력이 모두 사라진다. `print`의 `file` 옵션이 더 안전하다.

```python
with open("report.txt", "w", encoding="utf-8") as f:
    print("분석 결과", file=f)
```

### 여는 방식

| 모드 | 파일이 있으면 | 없으면 |
| --- | --- | --- |
| `r` | 읽기 | 오류 |
| `w` | **내용을 지우고** 새로 쓰기 | 만들기 |
| `a` | 끝에 이어 쓰기 | 만들기 |
| `x` | 오류 | 만들기 |

`w`로 열기만 해도 기존 내용이 사라진다. 덮어쓰면 안 되는 파일은 `x`로 열면 안전하다. 한글이 깨지는 것을 막으려면 항상 `encoding="utf-8"`을 적는다. Windows의 기본값은 UTF-8이 아닌 경우가 많다.

## 경로 다루기: pathlib

수업에서는 `os.path`와 문자열 더하기로 경로를 만들었다. 끝에 `/`가 있는지 확인하는 코드가 필요했는데, `pathlib`을 쓰면 알아서 처리된다.

```python
from pathlib import Path
import shutil

src = Path("stockcode.txt")
src.write_text("000020 동화약품\n", encoding="utf-8")
print(f"{src.stat().st_size / 1024:.2f} KB")       # 파일 크기

dest = Path("archive")
dest.mkdir(exist_ok=True)
shutil.move(src, dest / src.name)                   # 다른 디스크로도 옮길 수 있다
print((dest / src.name).exists())                   # True
```

`os.rename`은 서로 다른 드라이브 사이에서는 실패하지만 `shutil.move`는 복사한 뒤 지우는 방식으로 처리해 준다.

## 단어와 글자 세기

```python
import re
from collections import Counter

text = "Stay hungry. Stay foolish. And I have always wished that for myself."

words = re.findall(r"[a-z']+", text.lower())
print(len(words))                        # 12
print(Counter(words).most_common(2))     # [('stay', 2), ('hungry', 1)]
print(Counter(text.lower())['a'])        # 7
```

`text.split()`만 쓰면 `hungry.`과 `hungry`가 다른 단어로 세어진다. 또 `text.find("art")`로 세면 `start` 안의 `art`까지 센다. **단어 단위로 나눈 다음** 세야 정확하다.

### 워드클라우드

자주 나온 단어를 크게 그리는 시각화다.

```python
from wordcloud import WordCloud

counts = {w: c for w, c in Counter(words).items() if len(w) >= 2}
cloud = WordCloud(width=800, height=400, background_color="white",
                  font_path="NanumGothic.ttf")      # 한글은 폰트를 꼭 지정한다
cloud.generate_from_frequencies(counts).to_file("wordcloud.png")
```

눈에 잘 띄지만 정확한 비교는 어렵다. 순위를 보여 줘야 한다면 막대그래프가 낫다. `plt.show()` **뒤에** `savefig()`를 부르면 빈 그림이 저장되는 것도 이때 알았다. 화면을 닫으면 그림이 비워지기 때문에 저장을 먼저 한다.

## 주식 목록 리포트

`종목코드 종목명` 형식의 파일을 읽어 우선주를 분류하고 리포트를 만들었다.

```python
from collections import Counter

raw = """000020 동화약품
005930 삼성전자
005935 삼성전자우

00088K 한화3우B
"""

records = []
for line in raw.splitlines():
    parts = line.split(maxsplit=1)
    if len(parts) != 2:            # 빈 줄이나 형식이 다른 줄은 건너뛴다
        continue
    code, name = parts
    records.append({"code": code, "name": name.strip(),
                    "preferred": name.strip().endswith(("우", "우B"))})

preferred = [r for r in records if r["preferred"]]
prefixes = Counter(r["code"][:3] for r in records)

print(f"전체 {len(records)}개, 우선주 {len(preferred)}개 "
      f"({len(preferred) / len(records):.1%})")
# 전체 4개, 우선주 2개 (50.0%)
for prefix, count in sorted(prefixes.items()):
    print(f"  {prefix}xxx: {count}개")
```

`endswith`에 튜플을 주면 여러 끝말을 한 번에 확인한다. 이름이 우연히 "우"로 끝나는 보통주도 우선주로 셀 수 있으니 리포트에는 **"추정"**이라고 적었다. 규칙의 한계를 결과에 함께 밝히는 것이 중요하다.

## 함수로 나누기

BMI 계산 실습의 목표는 계산이 아니라 **코딩 → 검증 → 함수 → 파일 출력** 순서를 익히는 것이었다.

```python
def bmi(weight_kg, height_cm):
    if weight_kg <= 0 or height_cm <= 0:
        raise ValueError("몸무게와 키는 0보다 커야 합니다.")
    return weight_kg / (height_cm / 100) ** 2

value = bmi(70, 175)
print(f"{value:.1f}")          # 22.9

with open("bmi.txt", "w", encoding="utf-8") as f:
    print(f"체중 70kg, 키 175cm, BMI {value:.1f}", file=f)
```

- 함수는 한 가지 일만 한다. 계산과 출력을 나누면 계산만 따로 시험할 수 있다.
- 잘못된 입력은 함수 입구에서 막는다. 키가 0이면 계산하다가 `ZeroDivisionError`가 나는데, 이보다 "0보다 커야 합니다"가 훨씬 알아보기 쉽다.

처음에는 `sys.stdout = f`로 출력을 파일로 돌리고 `sys.stdout = sys.stdout`으로 되돌리려 했다. 이미 바뀐 값을 자기 자신에 넣는 것이라 아무 일도 일어나지 않는다. 원래 값은 `sys.__stdout__`에 있지만, 위처럼 `print(..., file=f)`를 쓰면 되돌릴 필요 자체가 없다.
