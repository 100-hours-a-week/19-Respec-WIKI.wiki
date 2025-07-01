# 🛠 Kafka Consumer Lag 모니터링 시스템 구축

## 📌 구성도

Kafka → Burrow → Burrow Exporter → Prometheus → Grafana

pgsql
복사
편집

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
[zookeeper.default]
servers = ["<ZK_IP>:2181"]
timeout = 6
root-path = "/burrow"

[kafka.local]
broker = ["<KAFKA_IP>:9092"]
zookeeper = "default"
offsets.topic = "__consumer_offsets"

[consumer.local]
class-name = "kafka"
cluster = "local"
servers = ["<KAFKA_IP>:9092"]
group-blacklist = "^console-consumer.*"

[httpserver.default]
address = ":8000"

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
### 5. Grafana 설정

Prometheus를 데이터 소스로 등록

Grafana Dashboard Import:

ID: 11169 → Grafana Dashboard 링크
