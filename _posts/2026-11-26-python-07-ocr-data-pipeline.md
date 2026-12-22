---
title: "[Python 7] 영수증 OCR과 데이터 파이프라인"
date: 2026-11-26 20:00:00 +0900
categories: [Python, 데이터 분석]
tags: [python, ocr, tesseract, mongodb, etl, medallion]
description: "이미지에서 글자를 꺼내 저장하고 정제하는 과정, 데이터가 쌓이는 구조"
render_with_liquid: false
---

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

### 메뉴별 금액 꺼내기

```python
import re

text = """아메리카노   2   5,000
카페라떼     1   3,000
합계             8,000"""

ITEM = re.compile(r"^(?P<name>[가-힣A-Za-z ]+?)\s+(?P<qty>\d+)\s+(?P<amount>[\d,]+)$")
items = []
for line in text.splitlines():
    if m := ITEM.match(line.strip()):
        items.append({"name": m["name"], "qty": int(m["qty"]),
                      "amount": int(m["amount"].replace(",", ""))})

total = int(re.search(r"합계[^\d]*([\d,]+)", text).group(1).replace(",", ""))
print(items[0])                                       # {'name': '아메리카노', 'qty': 2, 'amount': 5000}
print(sum(i["amount"] for i in items) == total)       # True
```

마지막 줄이 중요하다. 항목의 합과 영수증의 합계를 비교하면 OCR이 숫자를 잘못 읽었는지 **스스로 검사**할 수 있다. 맞지 않는 영수증만 사람이 확인하면 된다.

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

### 배치와 스트리밍을 고르는 기준

"이 데이터를 한 시간 늦게 보면 무슨 일이 생기는가?"를 물어본다. 일일 매출 보고서는 늦어도 괜찮지만 이상 거래는 늦으면 피해가 생긴다. 스트리밍은 구성과 운영이 훨씬 복잡하므로 꼭 필요한 곳에만 쓴다.

### ETL과 ELT

- **ETL**: 추출(Extract) → 변환(Transform) → 적재(Load). 정제한 것만 저장한다. 웨어하우스에 맞는다.
- **ELT**: 추출 → 적재 → 변환. 원본을 먼저 저장하고 나중에 정제한다. 레이크에 맞는다.

앞의 영수증 실습은 원문을 먼저 저장했으니 ELT에 가깝다. 덕분에 정규식을 고칠 때마다 이미지를 다시 읽지 않아도 됐다.
