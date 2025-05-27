## ✅ 구성 개요

* **Log Server**: Node Exporter 설치 → 서버 지표 수집
* **Collector Server**: Prometheus + Grafana 설치 → 지표 수집 및 시각화

---

## 🖥️ 1. Log Server (Node Exporter 설치 및 서비스 등록)

### 📦 1. Node Exporter 설치

```bash
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-amd64.tar.gz
tar -xzf node_exporter-1.8.1.linux-amd64.tar.gz
cd node_exporter-1.8.1.linux-amd64
sudo cp node_exporter /usr/local/bin/
```

### 👤 2. 실행 사용자 생성

```bash
sudo useradd -rs /bin/false node_exporter
```

### ⚙️ 3. systemd 서비스 등록

```bash
sudo tee /etc/systemd/system/node_exporter.service > /dev/null <<EOF
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF
```

### 🚀 4. 서비스 시작

```bash
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
sudo systemctl status node_exporter
```

### 🌐 5. 9100 포트 개방 (보안 그룹 또는 방화벽 설정)

* AWS 보안 그룹에서 9100 포트 허용 (Collector EC2에서 접근 가능해야 함)

---

## 🖥️ 2. Collector Server (Prometheus + Grafana 설치 및 서비스 등록)

### 📦 1. Prometheus 설치

```bash
curl -LO https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-amd64.tar.gz
tar -xzf prometheus-2.52.0.linux-amd64.tar.gz
cd prometheus-2.52.0.linux-amd64
sudo cp prometheus promtool /usr/local/bin/
sudo mkdir -p /etc/prometheus /var/lib/prometheus
sudo cp -r consoles/ console_libraries/ /etc/prometheus/
```

### ⚙️ 2. prometheus.yml 설정

```bash
sudo tee /etc/prometheus/prometheus.yml > /dev/null <<EOF
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'log-ec2-node-exporter'
    static_configs:
      - targets: ['<LOG_SERVER_PRIVATE_IP>:9100']
EOF
```

> `<LOG_SERVER_PRIVATE_IP>`는 Log Server의 실제 내부 IP로 변경

### 🧩 3. Prometheus systemd 등록

```bash
sudo tee /etc/systemd/system/prometheus.service > /dev/null <<EOF
[Unit]
Description=Prometheus
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
EOF
```

### 🚀 4. Prometheus 실행

```bash
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
sudo systemctl status prometheus
```

### 🌐 5. Prometheus 확인

* 브라우저: `http://<COLLECTOR_PUBLIC_IP>:9090`
* Status → Targets → `log-ec2-node-exporter` 가 UP 상태 확인

---

## 📊 3. Grafana 설치 및 Prometheus 연동

### 📦 1. Grafana 설치 (Amazon Linux 2023 기준)

```bash
sudo yum install -y https://dl.grafana.com/oss/release/grafana-10.2.3-1.x86_64.rpm
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

### 🌐 2. 웹 UI 접속

* `http://<COLLECTOR_PUBLIC_IP>:3000`
* 기본 계정: `admin / admin`

### 🔗 3. Prometheus 연동

* Grafana → ⚙️ Settings → Data Sources → Add data source → Prometheus
* URL: `http://localhost:9090`
* Save & Test

## 📈 4. 대시보드 추가
### 🛠️ 어떻게 사용하는가?

1. Grafana에 접속
2. 좌측 메뉴 → **Dashboards → Import**
3. 입력란에 `1860` 입력 → \[Load]
4. 데이터 소스 선택 (`Prometheus`) → \[Import]

그럼 **풀 구성된 시스템 대시보드**가 바로 생성됩니다.

### 📊 Dashboard ID 1860 (Node Exporter Full)의 기능

이 대시보드는 Node Exporter가 수집한 다음과 같은 리소스를 **정리된 패널로 시각화**해줍니다:

| 카테고리                      | 설명                          |
| ------------------------- | --------------------------- |
| CPU                       | 사용률, 부하(load), 시간당 사용 시간    |
| Memory                    | 전체, 사용 가능, 캐시 등             |
| Filesystem                | 디스크 사용률 및 용량                |
| Network                   | 초당 송수신 바이트, 에러 등            |
| Processes                 | 총 프로세스 수, context switching |
| System                    | OS, 커널, 부팅 시간, Uptime       |
| Temperature, Interrupts 등 | (환경에 따라)                    |

---

## ✅ 결과

* Log Server에서 시스템 지표를 Node Exporter가 9100 포트로 노출
* Collector Server의 Prometheus가 해당 지표를 15초마다 수집
* Grafana에서 실시간으로 시각화
