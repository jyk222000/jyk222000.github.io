---
title: "[Python 6] pandas와 시각화"
date: 2026-11-25 20:00:00 +0900
categories: [Python, 데이터 분석]
tags: [python, pandas, matplotlib, visualization]
description: "DataFrame으로 다시 하는 집계, 미국 아기 이름 데이터, 분석을 설명하는 순서"
render_with_liquid: false
---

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

### 자주 쓰는 동작과 SQL 비교

| 하고 싶은 일 | SQL | pandas |
| --- | --- | --- |
| 열 고르기 | `SELECT a, b` | `df[["a", "b"]]` |
| 조건 | `WHERE a > 10` | `df[df["a"] > 10]` |
| 정렬 | `ORDER BY a DESC` | `df.sort_values("a", ascending=False)` |
| 집계 | `GROUP BY a` | `df.groupby("a")["b"].sum()` |
| 결측치 | `NVL(a, 0)` | `df["a"].fillna(0)` |
| 연결 | `JOIN` | `df1.merge(df2, on="id")` |

데이터를 처음 받으면 `df.head()`, `df.info()`, `df.describe()`로 모양과 타입, 분포부터 본다. 숫자여야 할 열이 `object`로 나오면 쉼표나 "원"이 섞여 있다는 뜻이다.

## 상품 가격 비교 그래프

[Python 2편](/posts/python-02-control-flow/)에서 정제한 상품 데이터를 표로 바꾸고, 판매가와 배송비를 더한 실결제 금액을 나란히 비교했다.

```python
import pandas as pd

df = pd.DataFrame([
    {"name": "무선 키보드",   "price": 50000,  "delivery": 0},
    {"name": "게이밍 마우스", "price": 35000,  "delivery": 3000},
    {"name": "웹캠",         "price": 120000, "delivery": 0},
    {"name": "마우스패드",   "price": 15000,  "delivery": 2500},
    {"name": "노트북 스탠드", "price": 70000,  "delivery": 0},
])
df["total"] = df["price"] + df["delivery"]
print(df.loc[df["price"] < df["price"].mean(), "name"].tolist())
# ['무선 키보드', '게이밍 마우스', '마우스패드']
```

![상품 다섯 개의 판매가와 실결제 금액을 나란히 비교한 막대그래프](/assets/img/posts/price-compare.svg){: w="800" h="330" }
_배송비는 싼 상품일수록 비중이 크다_

마우스패드는 배송비가 상품 가격의 17%다. 금액만 보면 2,500원이라 작아 보이지만 비율로 보면 다르게 읽힌다. 그래프를 그린 다음 이렇게 **한 문장으로 말할 수 있는 것**이 있어야 한다.

```python
import matplotlib.pyplot as plt

plt.rcParams["font.family"] = "Malgun Gothic"      # Windows 한글 폰트
plt.rcParams["axes.unicode_minus"] = False
df.plot.bar(x="name", y=["price", "total"], rot=0, figsize=(12, 6))
plt.ylabel("금액 (원)")
plt.tight_layout()
plt.savefig("price.png")
```

## 미국 아기 이름 데이터

1880–2015년 출생 신고 자료로, 연도마다 `이름,성별,인원` 형식의 파일이 하나씩 있다. 파일 136개를 한 표로 합치는 것이 핵심이다.

```python
frames = []
for year in range(1880, 2016):
    frame = pd.read_csv(f"names/yob{year}.txt", names=["name", "gender", "births"])
    frame["year"] = year                 # 파일 이름에만 있던 연도를 열로 추가
    frames.append(frame)
names = pd.concat(frames, ignore_index=True)

by_gender = names.pivot_table("births", index="year", columns="gender", aggfunc="sum")
by_gender.plot(title="Total births by gender and year")
```

반복할 때마다 큰 표에 이어 붙이지 않고 리스트에 모았다가 **마지막에 한 번만** `concat`한 것이 중요하다. 매번 붙이면 그때마다 전체를 복사해 점점 느려진다.

처음에는 pandas 없이 파일을 열고 쉼표로 나눠 직접 더했다. 40줄 가까이 되던 코드가 위처럼 줄었다. 하지만 직접 만들어 본 덕분에 `pivot_table`이 안에서 무엇을 하는지 이해할 수 있었다.

이런 자료에서는 유행하는 이름의 변화, 이름의 다양성, 시대별 출생아 수 같은 사회적 흐름을 읽을 수 있다. 다만 이 자료에는 신고 인원이 적은 이름이 빠져 있어 전체 출생아 수와 정확히 같지는 않다.

## 분석할 때 지킬 순서

1. 가설을 세운다.
2. 데이터의 출처와 의미를 설명한다.
3. 목적에 맞는 분석 방법과 차트를 고른다.
4. 결과가 가설과 맞는지, 우연은 아닌지 확인한다.
5. 그래서 무엇을 하면 좋을지 제안한다.

차트를 그리는 것은 3번일 뿐이다. 5번까지 가야 분석이 끝난다.

### 차트 고르기

| 보여 주려는 것 | 차트 |
| --- | --- |
| 항목 사이의 비교 | 막대 |
| 시간에 따른 변화 | 선 |
| 두 값의 관계 | 산점도 |
| 값의 분포 | 히스토그램, 박스플롯 |
| 전체 중 비율 (항목이 적을 때) | 원, 누적 막대 |

- **정량적** 분석은 숫자로 재고 비교하는 것, **정성적** 분석은 내용과 의미를 해석하는 것이다.
- **KPI**는 목표를 이뤘는지 확인하는 핵심 숫자다. 무엇을 KPI로 정하느냐가 분석의 방향을 정한다.
