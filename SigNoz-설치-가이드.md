<h1> SigNoz 설치 가이드 (Amazon Linux 2 기준)</h1>
<p>이 문서는 AWS EC2 (Amazon Linux 2)에 SigNoz를 설치하고, 다른 인스턴스의 Spring Boot 애플리케이션과 연동하는 방법을 안내합니다.</p>
<hr>
<h2> 시스템 요구사항</h2>

항목 | 권장 사양
-- | --
OS | Amazon Linux 2
메모리 | 최소 2GB (4GB 이상 권장)
디스크 | 10GB 이상 여유 공간
오픈 포트 | 4317 (gRPC), 3301 (UI)


<hr>
<h2> 아키텍처 구성도</h2>
<pre><code>[ Spring Boot 인스턴스 ]
  └── Java Agent (OpenTelemetry)
        ↓
        gRPC (port 4317)
        ↓
[ SigNoz Collector EC2 (Amazon Linux 2) ]
  ├── Otel Collector
  ├── ClickHouse
  └── SigNoz UI (port 3301)
</code></pre>
<hr>

<!-- notionvc: 056c160d-6f7e-4a47-910c-b56713492948 --># 📈 SigNoz 설치 가이드 (Amazon Linux 2 기준)

이 문서는 AWS EC2 (Amazon Linux 2)에 SigNoz를 설치하고, 다른 인스턴스의 Spring Boot 애플리케이션과 연동하는 방법을 안내합니다.

---

## 📋 시스템 요구사항

| 항목 | 권장 사양 |
| --- | --- |
| OS | Amazon Linux 2 |
| 메모리 | 최소 2GB (4GB 이상 권장) |
| 디스크 | 10GB 이상 여유 공간 |
| 오픈 포트 | `4317` (gRPC), `3301` (UI) |

---

##  Docker & Docker Compose 설치

```bash
# Docker 설치
sudo yum update -y
sudo yum install -y docker
sudo systemctl start docker
sudo systemctl enable docker

# Docker Compose 설치
sudo curl -L "<https://github.com/docker/compose/releases/download/v2.24.1/docker-compose-linux-x86_64>" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose version  # 설치 확인

```

```bash
cd ~
git clone -b main https://github.com/SigNoz/signoz.git
cd signoz/deploy/docker
```

```markdown

# SigNoz 설치 가이드 (Amazon Linux 2 기준)

이 문서는 AWS EC2 (Amazon Linux 2)에 SigNoz를 설치하고, 
다른 인스턴스의 Spring Boot 애플리케이션과 연동하는 방법을 안내합니다.

---

## 시스템 요구사항

| 항목        | 권장 사양               |
|-------------|--------------------------|
| OS          | Amazon Linux 2           |
| 메모리      | 최소 2GB (4GB 이상 권장) |
| 디스크      | 10GB 이상 여유 공간       |
| 오픈 포트   | `4317` (gRPC), `3301` (UI) |

---

## Docker & Docker Compose 설치

```bash
# Docker 설치
sudo yum update -y
sudo yum install -y docker
sudo systemctl start docker
sudo systemctl enable docker

# Docker Compose 설치
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.1/docker-compose-linux-x86_64" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose version  # 설치 확인
```

---

## SigNoz 설치

```bash
cd ~
git clone -b main https://github.com/SigNoz/signoz.git
cd signoz/deploy/docker
```

> 설치 시 메모리 부족 오류가 발생할 경우 swap 설정을 고려하세요.

---

## 포트 설정 (Spring Boot와 충돌 방지)

`docker-compose.yaml`에서 SigNoz UI 포트를 수정합니다.

```yaml
services:
  signoz:
    ports:
      - "3301:8080"  # 외부에서는 3301 포트로 접속
```

---

## SigNoz 실행

```bash
docker-compose up -d
```

컨테이너 상태 확인:

```bash
docker ps
```

---

##  SigNoz 웹 UI 접속

```text
http://<EC2 퍼블릭 IP>:3301
```

초기 접속 시 이메일 및 비밀번호 등록 후 로그인합니다.

---

##  AWS 보안 그룹 설정

| 포트   | 설명                          |
|--------|-------------------------------|
| `3301` | SigNoz UI 포트 (웹 접속용)    |
| `4317` | OTLP gRPC 포트 (Agent 전송용) |

---

##  Spring Boot 애플리케이션 연동

###  OTEL Agent 다운로드

```bash
curl -L https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar -o ~/opentelemetry-javaagent.jar
```

### 🛠️ 애플리케이션 실행 시 Agent 붙이기

```bash
java   -javaagent:~/opentelemetry-javaagent.jar   -Dotel.service.name=spring-backend   -Dotel.exporter.otlp.endpoint=http://<COLLECTOR_PRIVATE_IP>:4317   -Dotel.exporter.otlp.protocol=grpc   -Dotel.resource.attributes=deployment.environment=prod   -jar build/libs/app.jar
```

> `COLLECTOR_PRIVATE_IP`는 SigNoz Collector가 설치된 EC2의 **프라이빗 IP**입니다.

---

## 정상 확인 체크리스트

| 항목                  | 확인 방법                                          |
|-----------------------|----------------------------------------------------|
| 컨테이너 실행 여부     | `docker ps`로 SigNoz, ClickHouse 등 상태 확인     |
| SigNoz 접속 가능 여부 | `http://<EC2-IP>:3301`                            |
| 서비스 표시 여부      | SigNoz UI > Services 탭에 서비스 이름이 떠야 함    |
| Agent 로그 확인       | `cat ~/backend.log | grep otel`                   |
| 포트 연결 확인        | `telnet <collector-ip> 4317` 또는 `nc` 명령 사용  |

---

## 아키텍처 구성도

```
[ Spring Boot 인스턴스 ]
  └── Java Agent (OpenTelemetry)
        ↓
        gRPC (port 4317)
        ↓
[ SigNoz Collector EC2 (Amazon Linux 2) ]
  ├── Otel Collector
  ├── ClickHouse
  └── SigNoz UI (port 3301)
```

---


##  참고 자료

- [[SigNoz 공식 GitHub](https://github.com/SigNoz/signoz)](https://github.com/SigNoz/signoz)
- [[OpenTelemetry Java Agent](https://github.com/open-telemetry/opentelemetry-java-instrumentation)](https://github.com/open-telemetry/opentelemetry-java-instrumentation)
- [[SigNoz Docs](https://signoz.io/docs/)](https://signoz.io/docs/)

---

```