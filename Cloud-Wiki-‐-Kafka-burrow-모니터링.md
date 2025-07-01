# 🛠 Kafka Consumer Lag 모니터링 시스템 구축

## 📌 구성도

Kafka → Burrow → Burrow Exporter → Prometheus → Grafana

Burrow 와 Burrow Exporter 간의 버전이 맞지 않아 burrow_exporter.py로 따로 추출해서 연동

## 🔧 사용 기술 스택

| 구성 요소 | 설명 |
|-----------|------|
| **Kafka** | 메시지 브로커 |
| **Burrow** | Kafka Consumer Group의 Lag 체크 도구 |
| **Burrow Exporter** | Burrow 데이터를 Prometheus 형식으로 노출 |
| **Prometheus** | 시계열 모니터링 수집 시스템 |
| **Grafana** | 시각화 대시보드 툴 |

---

## ⚙️ 설치 및 설정

### 1. Kafka 설치

- Kafka 및 Zookeeper 설치
- 브로커, zookeeper 기본 설정

### 2. Burrow 설정 (`burrow.toml`)

```toml

[general]
logconfig = ""
pidfile = "burrow.pid"

[zookeeper.default]
servers = ["10.0.11.196:2181"]
timeout = 6
root-path = "/burrow"

[kafka.local]
broker = ["10.0.11.196:9092"]
zookeeper = "default"
offsets.topic = "__consumer_offsets"
group-blacklist = "^console-consumer.*"


[cluster.local]
class-name = "kafka"
servers = ["10.0.11.196:9092"]
client-id = "burrow-local"
topic-refresh = 60
offset-refresh = 30

[consumer.local]
class-name = "kafka"
cluster = "local"
servers = ["10.0.11.196:9092"]
client-id = "burrow-local"

[httpserver.default]
address = "0.0.0.0:8000"
timeout = 300


```

### 3. Burrow Exporter 실행

```
./burrow_exporter --burrow.http.uri=http://localhost:8000
--burrow.http.uri는 Burrow HTTP API 주소
```
### 4. Prometheus 설정 (prometheus.yml)

```
scrape_configs:
  - job_name: 'burrow_exporter'
    static_configs:
      - targets: ['<BURROW_EXPORTER_IP>:9119']

```
### 5. burrow_exporter.py 파일 

```
from flask import Flask, Response
import requests

app = Flask(__name__)
BURROW_ADDR = "http://localhost:8000"
CLUSTER = "local"

@app.route("/metrics")
def metrics():
    res = requests.get(f"{BURROW_ADDR}/v3/kafka/{CLUSTER}/consumer")
    groups = res.json().get("consumers", [])

    lines = []
    for group in groups:
        url = f"{BURROW_ADDR}/v3/kafka/{CLUSTER}/consumer/{group}/status"
        status = requests.get(url).json().get("status", {})
        maxlag = status.get("maxlag", {})
        topic = maxlag.get("topic")
        partition = maxlag.get("partition")
        current_lag = maxlag.get("current_lag")

        if topic and partition is not None and current_lag is not None:
            lines.append(
                f'burrow_consumer_lag{{group="{group}",topic="{topic}",partition="{partition}"}} {current_lag}'
            )

    return Response("\n".join(lines), mimetype="text/plain")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=9119)

```
### 6. Grafana 설정

Prometheus를 데이터 소스로 등록

Grafana Dashboard Import:

ID: 11169 → Grafana Dashboard 링크
