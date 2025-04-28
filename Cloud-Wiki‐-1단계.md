# ☁️ 1단계 클라우드 기반 Big Bang 배포 전략

---

## 🧠 도입 배경 및 필요성 (Why)

### ✅ 왜 Big Bang 수작업 배포를 선택했는가?

- 초기 2주 MVP 런칭 목표, 빠른 실행 필요
- 팀원 수가 적고 CI/CD 구축 시간 부족
- 단일 서버 & 적은 트래픽 → SSH 기반 수동 배포가 더 직관적
- 기능이 자주 바뀌는 시점에서 수작업 배포는 직접적인 제어에 유리
- 장기적으로는 자동화로의 점진적 전환을 고려

---

## 🧰 현행 배포 방식 분석

- 단일 서버 운영, SSH 접속 후 수동 배포
- 인프라 구성 간단, 초기 비용 절감
- 전체 서비스 중단 발생 가능
- 수동 실수, 테스트 누락, 롤백 어려움 등의 리스크 존재

---

## 🔧 배포 프로세스 설계


수작업으로 코드를 EC2에 배포해야 하는 환경에서, 안정적이고 반복 가능한 배포를 위한 전략을 정리합니다.

---

## 🎯 전략 목표

- Git 없이도 안정적으로 버전/상태 관리
- 수작업 배포 중 실수 최소화
- 모든 구성요소에 대해 롤백 가능성 확보
- 추후 CI/CD로 확장 가능하도록 구성

---

## 🏗️ 기본 구성

| 구성요소 | 방식 |
|----------|------|
| 배포 대상 | React, Spring Boot, FastAPI, MySQL |
| 인프라 | 단일 EC2 (Amazon Linux 2) |
| 코드 이동 | FileZilla, SCP 등 수동 전송 |
| 실행 | `setup_and_deploy.sh`, `redeploy_all.sh` 스크립트 |
| 버전 추적 | 디렉토리/파일명으로 직접 관리 |

---
## EC2 인스턴스 선택 및 비용 분석

### 1. 시스템 요구사항(예상)

- **최대 동시 접속자 수**: 150명
- **구성 요소**: MySQL, Spring, React
- **운영 환경**: 단일 EC2 인스턴스

### 2. 예상 인스턴스 유형

| 인스턴스 유형 | vCPU | 메모리 | 네트워크 성능 | 시간당 요금 (서울 리전) | 월간 요금 (약 730시간 기준) |
|---------------|------|--------|----------------|---------------------------|------------------------------|
| t3.medium     | 2    | 4 GiB  | 최대 5 Gbps    | 약 $0.0416                | 약 $30.37                    |
| t3.large      | 2    | 8 GiB  | 최대 5 Gbps    | 약 $0.0832                | 약 $60.74                    |
| t3.xlarge     | 4    | 16 GiB | 최대 5 Gbps    | 약 $0.1664                | 약 $121.47                   |

### 3. 선정 방법

✅ 부하 테스트 도구: JMeter

- **테스트 목적**: 150명의 동시 접속자가 Spring 기반 API에 요청을 보낼 때, 서버의 응답 시간 및 오류율을 측정
- **테스트 환경 구성**:
  - EC2 인스턴스에 MySQL, Spring Backend, React Frontend 구성
  - `/api/*` 등 주요 엔드포인트에 대해 GET/POST/PUT/DELETE 테스트 시나리오 작성
  - 부하 인가 시나리오:
    - 사용자 수: 150명
    - Ramp-up 시간: 60초
    - 지속 시간: 5분 이상
- **측정 지표**:
  - 평균 응답 시간
  - 95th percentile 응답 시간
  - 오류율 (Error %)
  - CPU/Memory 사용률 (CloudWatch 지표 참고)

---

## 부하테스트 

### 부하테스트시 고려사항
항목 | 설명
-- | --
테스트 목적 | (성능 확인/한계점 찾기/최대 처리량 측정/스케일아웃 전제 검증 등)
주요 경로 선정 | 유저가 가장 많이 사용하는 API / 페이지 / 기능 위주로 선정
유저 행동 시뮬레이션 | 유저가 실제 사용하는 순서대로 시나리오를 구성 (ex: 로그인 → 게시글 조회 → 댓글 작성)
부하량 설정 | 동시 사용자 수(Concurrent User), 초당 요청 수(RPS), 목표 부하량 설정
Ramp-Up 전략 | 점진적으로 부하를 늘릴지, 한 번에 걸지 결정 (ex: 10초 안에 100명 투입)
에러 핸들링 | 에러 발생 시 중단할지 계속 진행할지 결정
데이터 준비 | 부하테스트용 계정/게시글/상품 데이터 미리 준비


### 부하테스트 기준


항목 | 목표
-- | --
평균 응답시간 | 200ms 이내 (최대 500ms 이하)
99th Percentile 응답시간 | 1초 이하
에러율 | 1% 이하 (ex: 500, 504 에러)
서버 CPU 사용량 | 70% 이내 유지
서버 메모리 사용량 | 80% 이내 유지
Throughput (처리량) | 1000 RPS 이상 유지 가능
장애 발생 시 복구 시간 | 1분 이내



---



## 📦 버전 관리 전략 (Git 없이)

### React (정적 파일)
- `build_YYYYMMDD/` 형식으로 보관
- `/usr/share/nginx/html`에 최신 빌드 덮어쓰기
- 이전 버전 보관용 디렉토리 유지

### Spring Boot (JAR)
- `app-v1.0.0.jar`, `app-v1.0.1.jar` 파일로 저장
- 현재 사용 중인 JAR은 `app.jar`로 symlink 또는 복사
- `/home/ec2-user/spring-app/` 아래 버전별로 보관

### FastAPI
- `fastapi-v1.0.0/`, `fastapi-v1.0.1/` 등 버전 디렉토리로 관리
- 현재 실행 중인 폴더를 symlink (`~/fastapi-app`)로 연결

---

## 🔁 코드 배포 플로우

### 📤 업로드

- 변경된 파일 또는 디렉토리 수동 업로드
- 버전 디렉토리로 정리 (`spring-app-v1.0.2/`, `build_20250422/` 등)

### 🛠 배포 실행

```bash
ssh -i "your-key.pem" ec2-user@<EC2-IP>
chmod +x setup_and_deploy.sh
./setup_and_deploy.sh
```

> 또는 업데이트 시 `redeploy_all.sh` 실행

---

## 📁 버전 디렉토리 예시 구조

```
/home/ec2-user/
├── react-builds/
│   ├── build_20250422/
│   └── build_20250419/
├── spring-app/
│   ├── app-v1.0.0.jar
│   ├── app-v1.0.1.jar
│   └── app.jar -> app-v1.0.1.jar
├── fastapi-versions/
│   ├── fastapi-v1.0.0/
│   └── fastapi-v1.0.1/
└── fastapi-app -> fastapi-v1.0.1/
```

---

## 🔁 롤백 전략 (파일/폴더 교체로 수행)

- React: `/usr/share/nginx/html/`에 이전 빌드 복사
- Spring Boot: `app.jar` → 이전 버전 JAR로 덮어쓰기
- FastAPI: symlink를 이전 버전 폴더로 전환
- MySQL: `mysqldump`로 수동 복원

---

## 📋 배포 이력 관리 (수동)

```bash
echo "[2025-04-22] Spring Boot v1.0.1, React 20250422, FastAPI v1.0.1 배포 완료" >> ~/deploy-history.log
```

> 또는 Notion, Excel, 텍스트 파일로 수동 관리

---


### 🚀 1단계 수동 빅뱅 배포 프로세스

---

### 🧱 환경 구성 요약

- **대상**: Amazon EC2 (Amazon Linux 2)
- **방식**: 수동 파일 업로드 → EC2 스크립트 실행
- **구성 요소**:
  - React (Frontend)
  - Spring Boot (Backend)
  - FastAPI (AI)
  - MySQL (DB)
  - Nginx (정적 파일 서빙)



---

### 🔄 수동 배포 순서

#### 1️⃣ 파일 업로드 (FileZilla 등 사용)

- react-app/, spring-app/app.jar, fastapi-app/ 업로드
- setup_and_deploy.sh 업로드

#### 2️⃣ EC2 접속 및 초기 설치 스크립트 실행

```bash
ssh -i "your-key.pem" ec2-user@<EC2-IP>
chmod +x setup_and_deploy.sh
./setup_and_deploy.sh
```

- 패키지 설치: Node.js, Java, Python, Nginx, MySQL
- DB 초기화: myapp_db / myuser / mypassword123
- React 빌드 & Nginx 배포
- Spring Boot 실행
- FastAPI 실행 (uvicorn)

---

#### 3️⃣ 배포 확인

| 서비스 | 주소 |
|--------|------|
| React | http://<EC2-IP> |
| Spring Boot | http://<EC2-IP>:8080 |
| FastAPI | http://<EC2-IP>:8000 |
| MySQL | localhost:3306 |

---

#### 4️⃣ 코드 업데이트 및 재배포

```bash
chmod +x redeploy_all.sh
./redeploy_all.sh
```

- 기존 프로세스 중단 후 새 버전 실행
- MySQL 데이터는 보존됨

---

## 📋 수동 배포 체크리스트

### 🧰 사전 준비

- [ ] EC2 인스턴스 상태 확인
- [ ] 보안 그룹 포트 열림 확인 (22, 80, 8000, 8080, 3306)
- [ ] `.pem` 키 준비
- [ ] SSH 접속 가능 여부 확인

### 📂 파일 업로드

- [ ] 모든 프로젝트 디렉토리 업로드 완료
- [ ] `setup_and_deploy.sh` 업로드 및 권한 설정

### 🚀 실행 및 검증

- [ ] 스크립트 실행 에러 없이 완료
- [ ] React, Spring, FastAPI 정상 기동 확인
- [ ] MySQL 접속 확인
- [ ] 로그 상태 확인

---
<p>✔ 수동 체크리스트와 명령어 스크립트 포함하여 배포 절차 정리</p>
<hr>
<h2>3.1 배포 스크립트</h2>
<h3>초기 배포 시 스크립트</h3>
# 🚀 EC2 초기 설정 및 React + Spring Boot + FastAPI 앱 실행 스크립트

이 스크립트는 Amazon Linux 2 기반의 EC2 인스턴스에 다음 환경을 자동으로 설정하고 실행합니다:

- ✅ Node.js 및 React 앱 빌드 (Nginx로 서빙)
- ✅ Java 17 (Spring Boot `.jar` 실행)
- ✅ Python 3 + FastAPI (`uvicorn`으로 실행)
- ✅ Nginx 설치 및 구성
- ✅ 모든 앱 실행 로그 저장

---

## 📜 스크립트 내용

```bash
#!/bin/bash

set -e  # 실패 시 중단
echo "🔧 Starting full environment setup..."

# 변수 설정
REACT_DIR="/home/ec2-user/react-app"
SPRING_JAR="/home/ec2-user/spring-app/app.jar"
FASTAPI_DIR="/home/ec2-user/fastapi-app"
NGINX_WEBROOT="/usr/share/nginx/html"

# 1. 시스템 업데이트 및 유틸리티 설치
sudo yum update -y
sudo yum install -y git unzip gcc gcc-c++ make

# 2. Node.js 설치 (Amazon Linux 2용 Node 18.x)
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

# 3. Java 설치 (Amazon Corretto 21)
sudo yum install -y java-17-amazon-corretto

# 4. Python 3.9 설치
sudo amazon-linux-extras enable python3.9
sudo yum install -y python3 python3-pip python3-venv

# 5. Nginx 설치 및 시작
sudo amazon-linux-extras enable nginx1
sudo yum install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx

# 6. React 앱 빌드 및 Nginx 배포
echo "⚙️ Installing and building React app..."
cd "$REACT_DIR"
npm install
npm run build
sudo rm -rf "$NGINX_WEBROOT"/*
sudo cp -r build/* "$NGINX_WEBROOT"/

# 7. Spring Boot 앱 실행
echo "🚀 Running Spring Boot app..."
SPRING_PID=$(pgrep -f 'app.jar')
if [ -n "$SPRING_PID" ]; then
  kill -9 "$SPRING_PID"
fi
nohup java -jar "$SPRING_JAR" > /home/ec2-user/spring.log 2>&1 &

# 8. FastAPI 실행
echo "🧬 Running FastAPI app..."
cd "$FASTAPI_DIR"
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt  # requirements.txt 파일 필요
FASTAPI_PID=$(pgrep -f 'uvicorn')
if [ -n "$FASTAPI_PID" ]; then
  kill -9 "$FASTAPI_PID"
fi
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > /home/ec2-user/fastapi.log 2>&1 &

echo "✅ Environment setup and app deployment complete!"


```

## 📜 MySQL 설치

```bash

# MySQL 설치
echo "🐬 Installing MySQL..."
sudo yum install -y https://dev.mysql.com/get/mysql80-community-release-el7-5.noarch.rpm
sudo yum install -y mysql-server
sudo systemctl enable mysqld
sudo systemctl start mysqld

# 초기 루트 비밀번호 가져오기
TEMP_PASSWORD=$(sudo grep 'temporary password' /var/log/mysqld.log | awk '{print $NF}')
echo "⏳ Waiting 10s for MySQL to stabilize..."
sleep 10

# 루트 비번 자동 변경
NEW_ROOT_PASSWORD="StrongRootPass123!"  # 👉 수정 가능
echo "🔐 Updating MySQL root password..."

mysql --connect-expired-password -u root -p"$TEMP_PASSWORD" <<EOF
ALTER USER 'root'@'localhost' IDENTIFIED BY '$NEW_ROOT_PASSWORD';
UNINSTALL COMPONENT 'file://component_validate_password';
EOF

# 애플리케이션용 DB/사용자 생성
APP_DB_NAME="myapp_db"
APP_DB_USER="myuser"
APP_DB_PASS="mypassword123"

echo "🛠 Creating application DB and user..."
mysql -u root -p"$NEW_ROOT_PASSWORD" <<EOF
CREATE DATABASE IF NOT EXISTS $APP_DB_NAME CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS '$APP_DB_USER'@'%' IDENTIFIED BY '$APP_DB_PASS';
GRANT ALL PRIVILEGES ON $APP_DB_NAME.* TO '$APP_DB_USER'@'%';
FLUSH PRIVILEGES;
EOF

# 외부 접속 허용 (bind-address 설정)
echo "🌍 Enabling external access to MySQL..."
sudo sed -i 's/^bind-address.*/bind-address = 0.0.0.0/' /etc/my.cnf || echo "bind-address = 0.0.0.0" | sudo tee -a /etc/my.cnf
sudo systemctl restart mysqld


```
<h3>재배포 시 스크립트</h3>

```bash

#!/bin/bash

set -e
echo "🧨 Starting full redeploy (big bang)..."

# 디렉토리 변수
REACT_DIR="/home/ec2-user/react-app"
SPRING_JAR="/home/ec2-user/spring-app/app.jar"
FASTAPI_DIR="/home/ec2-user/fastapi-app"
NGINX_WEBROOT="/usr/share/nginx/html"

# 1. 모든 앱 중단
echo "🛑 Stopping existing apps..."

SPRING_PID=$(pgrep -f 'app.jar')
if [ -n "$SPRING_PID" ]; then
  echo "🔌 Killing Spring Boot (PID: $SPRING_PID)"
  kill -9 "$SPRING_PID"
fi

FASTAPI_PID=$(pgrep -f 'uvicorn')
if [ -n "$FASTAPI_PID" ]; then
  echo "🔌 Killing FastAPI (PID: $FASTAPI_PID)"
  kill -9 "$FASTAPI_PID"
fi

echo "🧹 Cleaning Nginx webroot..."
sudo rm -rf "$NGINX_WEBROOT"/*

# 2. React 앱 빌드 및 배포
echo "🚧 Building and deploying React app..."
cd "$REACT_DIR"
npm install
npm run build
sudo cp -r build/* "$NGINX_WEBROOT"/

# 3. Spring Boot 재시작
echo "🚀 Starting Spring Boot..."
nohup java -jar "$SPRING_JAR" > /home/ec2-user/spring.log 2>&1 &

# 4. FastAPI 재시작
echo "🔥 Starting FastAPI..."
cd "$FASTAPI_DIR"
source venv/bin/activate
pip install -r requirements.txt
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > /home/ec2-user/fastapi.log 2>&1 &

echo "✅ Big bang deployment completed successfully!"

```


<h2> 제출 항목</h2>
<h3>✅ 수작업 배포 아키텍처 다이어그램</h3>

![빅뱅배포 drawio](https://github.com/user-attachments/assets/4984cfb0-9a6a-472d-a582-07a70fd0a780)
<img width="731" alt="스크린샷 2025-04-22 오후 1 24 07" src="https://github.com/user-attachments/assets/b28259f2-fb7e-4d18-9cb9-8939e2bcb91d" />

</code></pre>
<ul>
<li>
<p>모든 구성 요소 단일 서버에 탑재</p>
</li>
</ul>

## 📌 한계와 전환 고려사항

### ⚠️ 한계

- 수동 작업 → 실수 가능성 높음
- 배포 중 서비스 전체 중단
- 스케일링 및 테스트 자동화 어려움

### 🌱 향후 계획

- GitHub Actions 기반 CI 자동화 도입
- Stage/Prod 분리된 배포 환경 구축
- Discord, Slack 알림 및 테스트 연동

<h3>✅ 도입 배경 및 한계 분석</h3>
<ul>
<li>
<p><strong>도입 배경:</strong></p>
<ul>
<li>
<p>빠른 MVP 출시 필요</p>
</li>
<li>
<p>단일 서버로 구성 관리 용이</p>
</li>
</ul>
</li>
<li>
<p><strong>한계:</strong></p>
<ul>
<li>
<p>배포 중 전체 서비스 중단</p>
</li>
<li>
<p>수동 작업으로 인한 실수 가능성</p>
</li>
<li>
<p>트래픽 증가 시 장애 위험 확대</p>
</li>
</ul>
</li>
</ul>
<hr></body></html>
