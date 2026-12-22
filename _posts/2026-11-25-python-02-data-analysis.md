---
title: "[Python 2] 파일, 웹 로그 분석, OCR, 데이터 흐름"
date: 2026-11-25 20:00:00 +0900
categories: [Python, 데이터 분석]
tags: [python, pandas, access-log, ocr, etl]
description: "파일 입출력에서 시작해 access_log 분석, 영수증 OCR, 데이터 파이프라인까지"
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

## 웹 서버 로그 분석

Apache `access_log` 한 줄을 공백으로 나누면 0번이 IP, 8번이 상태 코드, 9번이 전송 바이트다.

```python
from collections import Counter

pageviews, visitors, traffic = 0, set(), Counter()

with open("access_log.txt", encoding="utf-8") as f:
    for line in f:
        parts = line.split()
        if len(parts) < 10:
            continue
        ip, status, size = parts[0], parts[8], parts[9]
        visitors.add(ip)
        if status == "200":
            pageviews += 1
        traffic[ip] += int(size) if size.isdigit() else 0   # 크기가 '-'인 줄도 있다

print(f"페이지뷰 {pageviews}, 고유 방문자 {len(visitors)}")
print(f"총 전송량 {sum(traffic.values()) / 1024:,.0f} KB")
for ip, size in traffic.most_common(10):
    print(f"{ip:<16} {size / 1024:>10,.0f} KB")
```

방문자 IP를 리스트에 모으고 `if ip not in list`로 확인하면 로그가 길어질수록 점점 느려진다. 중복 제거에는 `set`이 맞다.

이 분석을 매일 정해진 시간에 실행해 HTML 리포트로 남기는 것까지 해 봤다. `schedule` 라이브러리를 쓰면 프로그램이 계속 떠 있어야 하므로, 서버에서는 [cron](/posts/linux-04-permission-process-cron/)에 등록하는 편이 단순하다.

## 영수증 OCR

이미지 속 글자를 텍스트로 바꾸는 기술이 OCR이다. Tesseract로 영수증을 읽어 DB에 저장하고 차트로 그렸다.

![영수증 이미지가 전처리, OCR, MongoDB, 정규식 파싱을 거쳐 차트가 되는 흐름](/assets/img/posts/ocr-pipeline.svg){: w="800" h="160" }
_비정형 데이터를 표로 바꾸는 과정_

원본 이미지를 그대로 넣었을 때는 결과가 좋지 않아서 전처리를 추가했다.

```python
import pytesseract
from PIL import Image, ImageEnhance

def preprocess(img):
    gray = img.convert("L")                                       # 흑백
    w, h = gray.size
    big = gray.resize((w * 2, h * 2), Image.Resampling.LANCZOS)   # 작은 글씨 확대
    high = ImageEnhance.Contrast(big).enhance(2.0)                # 대비 강화
    return high.point(lambda x: 0 if x < 170 else 255, "1")       # 배경 무늬 제거

img = preprocess(Image.open("receipt.jpg"))
text = pytesseract.image_to_string(
    img, lang="kor+eng", config="--oem 3 --psm 6 -c preserve_interword_spaces=1")
```

추출한 원문은 MongoDB에 그대로 저장하고, 분석할 때 정규식으로 필요한 값을 꺼냈다.

```python
import re

total = re.search(r"(?:결제금액|합계)[^\d]*([\d,]+)", text)
amount = int(total.group(1).replace(",", "")) if total else None
```

원문을 남겨 두면 정규식을 고친 뒤 다시 파싱할 수 있다. 금액을 찾지 못했을 때 0을 넣으면 평균이 왜곡되므로 `None`으로 구분한다.

## 데이터는 어디에 쌓이는가

![정형 데이터가 웨어하우스로 가는 흐름과, 모든 데이터가 레이크에서 브론즈, 실버, 골드로 정제되는 흐름](/assets/img/posts/data-architecture.svg){: w="800" h="290" }
_위는 데이터 웨어하우스, 아래는 메달리온 구조의 데이터 레이크_

- **데이터 웨어하우스(DW)**: 정제한 정형 데이터를 분석용으로 모은 곳
- **데이터 레이크(DL)**: 형식을 가리지 않고 원본까지 모두 모은 곳
- **메달리온 구조**: 원본(Bronze) → 정제(Silver) → 집계(Gold)로 단계를 나누는 방식

처리 방식은 두 가지다.

| | 배치 | 스트리밍 |
| --- | --- | --- |
| 시점 | 정해진 주기 | 들어오는 즉시 |
| 예 | 일일 매출 리포트 | 클릭 기록, 이상 거래 탐지 |
| 도구 | Airflow | Kafka |

앞의 OCR 실습도 작은 메달리온이다. 원문이 Bronze, 파싱한 표가 Silver, 메뉴별 합계가 Gold다.

## 분석할 때 지킬 순서

1. 가설을 세운다.
2. 데이터의 출처와 의미를 설명한다.
3. 목적에 맞는 분석 방법과 차트를 고른다.
4. 결과가 가설과 맞는지, 우연은 아닌지 확인한다.
5. 그래서 무엇을 하면 좋을지 제안한다.

차트를 그리는 것은 3번일 뿐이다. 5번까지 가야 분석이 끝난다.

## pandas 첫걸음

`Series`는 열 하나, `DataFrame`은 `Series`를 모은 표다.

```python
import pandas as pd

df = pd.read_csv("orders.csv")
df["금액"] = pd.to_numeric(df["매출금액"].str.replace(",", "", regex=False))
df["도메인"] = df["고객이메일"].str.split("@").str[1]
print(df.groupby("도메인")["금액"].sum().sort_values(ascending=False))
```

SQL의 `GROUP BY`와 `ORDER BY`를 그대로 떠올리면 된다.
