---
title: "[Python 5] 웹 서버 로그 분석과 자동 리포트"
date: 2026-11-25 20:00:00 +0900
categories: [Python, 데이터 분석]
tags: [python, access-log, plotly, scheduler, report]
description: "access_log에서 방문자와 트래픽을 집계하고 매일 HTML 리포트로 남기기"
render_with_liquid: false
---

## 로그 한 줄의 구조

```text
192.168.56.1 - - [27/Oct/2026:10:52:39 +0900] "GET /index.html HTTP/1.1" 200 1024
```

| 번호 | 값 | 의미 |
| --- | --- | --- |
| 0 | `192.168.56.1` | 접속한 IP |
| 3, 4 | `[27/Oct/2026:10:52:39 +0900]` | 시각과 시간대 |
| 5, 6, 7 | `"GET /index.html HTTP/1.1"` | 메서드, 경로, 프로토콜 |
| 8 | `200` | 상태 코드 |
| 9 | `1024` | 보낸 바이트. 없으면 `-` |

상태 코드는 앞자리만 봐도 성격을 알 수 있다. 2xx 성공, 3xx 이동, 4xx 요청 쪽 문제, 5xx 서버 쪽 문제다. 5xx가 늘면 서버를, 404가 특정 IP에서 몰리면 취약점을 찾는 스캔을 의심한다.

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

이 분석을 매일 정해진 시간에 실행해 HTML 리포트로 남기는 것까지 해 봤다. `schedule` 라이브러리를 쓰면 프로그램이 계속 떠 있어야 하므로, 서버에서는 [cron](/posts/linux-10-cron-automation/)에 등록하는 편이 단순하다.

### 정규식으로 더 튼튼하게

공백으로 나누는 방법은 요청 경로에 공백이 있거나 형식이 깨진 줄에서 칸이 밀린다. 정규식은 형식에 맞지 않는 줄을 걸러 낸다.

```python
import re

PATTERN = re.compile(
    r'(?P<ip>\S+) \S+ \S+ \[(?P<time>[^\]]+)\] '
    r'"(?P<request>[^"]*)" (?P<status>\d{3}) (?P<size>\d+|-)')

line = '192.168.56.1 - - [27/Oct/2026:10:52:39 +0900] "GET /my page.html HTTP/1.1" 404 -'
m = PATTERN.match(line)
print(m["ip"], m["status"], m["request"])
# 192.168.56.1 404 GET /my page.html HTTP/1.1
```

### 시간대별 접속 수

```python
from collections import Counter
from datetime import datetime

times = ["27/Oct/2026:10:52:39 +0900", "27/Oct/2026:10:58:01 +0900", "27/Oct/2026:14:03:22 +0900"]
by_hour = Counter(datetime.strptime(t, "%d/%b/%Y:%H:%M:%S %z").hour for t in times)
for hour, count in sorted(by_hour.items()):
    print(f"{hour:02d}시 {'#' * count} {count}")
# 10시 ## 2
# 14시 # 1
```

## 대시보드로 만들기

매일 아침 전날 로그를 분석해 HTML 파일로 남기는 실습이다. Plotly는 마우스를 올리면 값이 보이는 그래프를 HTML 하나로 저장할 수 있다.

```python
from collections import Counter
from datetime import date
import plotly.graph_objects as go
from plotly.subplots import make_subplots

def build_report(traffic: Counter, top_n=10):
    top = traffic.most_common(top_n)
    others = sum(traffic.values()) - sum(size for _, size in top)
    labels = [ip for ip, _ in top]
    values = [size for _, size in top]

    fig = make_subplots(rows=1, cols=2, specs=[[{"type": "bar"}, {"type": "pie"}]],
                        subplot_titles=(f"Top {top_n} 트래픽", "전체 대비 비율"))
    fig.add_trace(go.Bar(x=labels, y=values, showlegend=False), row=1, col=1)
    fig.add_trace(go.Pie(labels=labels + (["기타"] if others else []),
                         values=values + ([others] if others else []), hole=0.3), row=1, col=2)
    fig.update_layout(title=f"서버 트래픽 리포트 ({date.today():%Y-%m-%d})", height=600)
    path = f"dashboard_{date.today():%Y%m%d}.html"
    fig.write_html(path)
    return path
```

상위 10개만 그리고 나머지를 버리면 원그래프의 비율이 틀린다. 남은 양을 "기타"로 묶어야 전체 대비 비율이 맞다.

처음 코드는 방문한 IP가 10개 이하인 날에 오류가 났다. `if` 안에서만 만든 변수를 밖에서 쓰고 있었기 때문이다. 데이터가 적은 날, 하나도 없는 날도 시험해 봐야 한다.

## 매일 자동으로 실행하기

수업에서는 `schedule` 라이브러리를 썼다.

```python
import schedule, time

schedule.every().day.at("08:00").do(run_daily_analysis)
while True:
    schedule.run_pending()
    time.sleep(60)
```

간단하지만 프로그램이 계속 켜져 있어야 하고, 서버가 재부팅되면 다시 실행해야 한다. 서버에서는 cron이 단순하고 확실하다.

```text
0 8 * * * /usr/bin/python3 /opt/report/daily.py >> /var/log/report.log 2>&1
```

| 방법 | 어울리는 상황 |
| --- | --- |
| `schedule` | 한 프로그램 안에서 여러 작업을 가볍게 |
| cron | 서버에서 정해진 시각에 한 번씩 |
| Airflow | 작업 사이에 순서가 있고 재시도와 이력이 필요할 때 |
