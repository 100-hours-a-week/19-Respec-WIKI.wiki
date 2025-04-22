# ☁️ 클라우드 배포 설계

## 1단계
<html><head></head><body><h1>클라우드 기반 Big Bang 배포 전략 시나리오</h1>
<p>이 문서는 클라우드 기반 서비스에서 초기 단계에 적용되는 <strong>Big Bang 수작업 배포 전략</strong>을 정리한 것입니다. CI/CD 도입 전의 실무적인 선택으로서, 수작업 배포의 한계와 리스크를 파악하고 추후 자동화를 위한 기반을 다지는 목적을 가지고 있습니다.</p>
<hr>
<h2>1. 필요성 (Why)</h2>
<h3>왜 Big Bang 배포를 선택했는가?</h3>
<p>서비스 초기 단계에서 우리는 2주라는 시간동안 <strong>빠르게 MVP를 출시</strong>해야 했습니다. 팀원 수는 한정되어 있었고, 아직까지 배포 자동화 환경을 구축할 여유나 필요성이 명확하지 않았습니다.</p>
<p><strong>단일 서버 구성</strong>과  <strong>적은 트래픽 규모</strong>는 복잡한 CI/CD 파이프라인보다, 빠르게 SSH로 접속해 수동으로 배포하는 방식이 더 적합하다고 판단했습니다.</p>
<p>출시 초기에는 기능이 빠르게 바뀌고 테스트 환경도 동적이기 때문에, 오히려 수작업 배포가 <strong>더욱 직관적인 관리 방법</strong>이라고 생각합니다. 배포 후 문제가 생겼을 때도 직접 서버에 접근해 수정할 수 있어 <strong>더욱 직접적인 제어권</strong>을 가질 수 있도록 합니다.</p>
<p>결론적으로, Big Bang 배포는 우리 서비스의 초기 조건 – <strong>개발 인력의 규모, 트래픽 수준, 릴리즈 빈도</strong> – 에 부합하는 선택입니다. 다만, 서비스가 고도화됨에 따라 이 방식이 장기적으로 가져올 리스크를 인지하고, <strong>점진적인 자동화로의 전환</strong>이 필요하다는 점을 동시에 고려하고 있습니다.</p>
<hr>
<h2>2. 현행 배포 방식 분석</h2>
<ul>
<li>
<p>단일 서버 운영, 직접 SSH 접속 후 수동 배포 수행</p>
</li>
<li>
<p>초기 비용 절감, 구성 단순</p>
</li>
<li>
<p>하지만 전체 서비스 중단, 실수 가능성, 테스트 누락, 롤백 어려움 등의 문제점 존재</p>
</li>
</ul>
<hr>
<h2>3. 배포 프로세스 설계</h2>

<h3>🚀 1단계 수동 빅뱅 배포 프로세스<h3>

---

## 🧱 환경 구성 요약

- **배포 대상**: Amazon EC2 (Amazon Linux 2)
- **배포 방식**: 수동 파일 업로드 → EC2에서 스크립트 실행
- **프로젝트 구성요소**:
  - Frontend: React
  - Backend: Spring Boot
  - AI: FastAPI
  - DB: MySQL 8.0
  - Web Server: Nginx

---

## 📦 EC2 준비 작업

1. Amazon Linux 2 EC2 인스턴스 생성
2. 보안 그룹 인바운드 규칙 설정:

   | 포트 | 설명 |
   |------|------|
   | 22   | SSH 접속 |
   | 80   | Nginx (React 앱) |
   | 8080 | Spring Boot |
   | 8000 | FastAPI |
   | 3306 | MySQL (선택: 외부 접속용) |

3. `.pem` 키 파일로 SSH 접속 가능해야 함
4. FTP 툴 (예: FileZilla) 준비

---

## 📁 디렉토리 구조 (EC2 내부 기준)

```
/home/ec2-user/
├── setup_and_deploy.sh         # 초기 설치 및 실행 스크립트
├── react-app/                  # React 앱 소스
├── spring-app/                 # Spring Boot JAR
│   └── app.jar
├── fastapi-app/                # FastAPI 소스코드
│   ├── main.py
│   ├── requirements.txt
│   └── venv/ (스크립트에서 자동 생성)
```

---

## 🔄 배포 프로세스

### 1️⃣ 코드 업로드

1. 로컬에서 React, Spring Boot, FastAPI 프로젝트 준비
2. `FileZilla` 등으로 EC2 `/home/ec2-user/`에 다음 업로드:
   - `react-app/` 폴더
   - `spring-app/app.jar`
   - `fastapi-app/` 폴더
   - `setup_and_deploy.sh` 스크립트

---

### 2️⃣ EC2 접속 및 배포 실행

<pre><code>
ssh -i "your-key.pem" ec2-user@&lt;EC2-IP&gt;

chmod +x setup_and_deploy.sh
./setup_and_deploy.sh
</code></pre>

스크립트 실행 시 수행 작업:

| 항목 | 작업 내용 |
|------|-----------|
| 패키지 | Node.js, Java, Python, Nginx, MySQL 설치 |
| DB | MySQL 설치 및 `myapp_db`, `myuser` 생성 |
| React | 빌드 후 Nginx에 배포 |
| Spring Boot | 기존 종료 → 새 jar 실행 |
| FastAPI | venv 생성 → 실행 (uvicorn) |

---

### 3️⃣ 배포 결과 확인

| 서비스 | 주소 예시 |
|--------|-----------|
| React | `http://<EC2-IP>` |
| Spring Boot | `http://<EC2-IP>:8080` |
| FastAPI | `http://<EC2-IP>:8000` |
| MySQL | `localhost:3306` (EC2 내부 또는 보안 그룹 허용 시 외부 가능) |

---

## 🔁 코드 업데이트 및 재배포

1. 변경된 코드만 FileZilla로 업로드하여 덮어쓰기
2. EC2 접속 후 `redeploy_all.sh` 실행

<pre><code>
chmod +x redeploy_all.sh
./redeploy_all.sh
</code></pre>

- **MySQL 데이터는 삭제되지 않음**
- React, Spring Boot, FastAPI 앱만 재시작됨

---

## 🔐 기본 설정 요약

| 항목 | 값 |
|------|----|
| MySQL DB | `myapp_db` |
| DB 사용자 | `myuser` |
| DB 비밀번호 | `mypassword123` |
| FastAPI DB URI | `mysql+pymysql://myuser:mypassword123@localhost:3306/myapp_db` |
| Spring Boot JDBC | `jdbc:mysql://localhost:3306/myapp_db` |

---


<h3>새로운 버전 배포 시 시나리오</h3>
<ul>
<li>
<p><strong>시점:</strong> 오후 7시</p>
</li>
<li>
<p><strong>담당자:</strong> 클라우드 팀</p>
</li>
<li>
<p><strong>절차:</strong></p>
<ol>
<li>
<p>GitHub에서 최신 커밋 확인</p>
</li>
<li>
<p>SSH로 서버 접속</p>
</li>
<li>
<p>서비스 중지 (<code inline="">systemctl stop</code>)</p>
</li>
<li>
<p>최신 코드 Pull</p>
</li>
<li>
<p>의존성 설치</p>
</li>
<li>
<p>마이그레이션/빌드</p>
</li>
<li>
<p>서비스 시작 (<code inline="">systemctl start</code>)</p>
</li>
</ol>
</li>
</ul>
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

# 3. Java 설치 (Amazon Corretto 17)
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


<h2>5. 제출 항목</h2>
<h3>✅ 수작업 배포 아키텍처 다이어그램</h3>

![빅뱅배포 drawio](https://github.com/user-attachments/assets/4984cfb0-9a6a-472d-a582-07a70fd0a780)
<img width="731" alt="스크린샷 2025-04-22 오후 1 24 07" src="https://github.com/user-attachments/assets/b28259f2-fb7e-4d18-9cb9-8939e2bcb91d" />

</code></pre>
<ul>
<li>
<p>모든 구성 요소 단일 서버에 탑재</p>
</li>
</ul>

# ✅ 수동 빅뱅 배포 체크리스트

---

## 📦 사전 준비

- [ ] EC2 인스턴스 상태 확인 (정상 실행 중인지)
- [ ] EC2 보안 그룹 인바운드 규칙 확인
  - [ ] 포트 22 (SSH)
  - [ ] 포트 80 (Nginx / React)
  - [ ] 포트 8080 (Spring Boot)
  - [ ] 포트 8000 (FastAPI)
  - [ ] 포트 3306 (MySQL, 외부 접속 필요 시)
- [ ] `.pem` 키 파일 준비 및 SSH 접속 테스트
- [ ] `setup_and_deploy.sh` 최신 버전 준비
- [ ] `redeploy_all.sh` 스크립트도 준비되어 있는지 확인

---

## 🧳 파일 업로드

- [ ] `react-app/` 폴더 업로드
- [ ] `spring-app/app.jar` 업로드
- [ ] `fastapi-app/` 폴더 업로드
- [ ] `setup_and_deploy.sh` 업로드
- [ ] 모든 파일이 `/home/ec2-user/` 경로에 잘 위치해 있는지 확인

---

## 🖥️ EC2 내부에서 확인할 것

- [ ] SSH 접속 성공 (`ssh -i your-key.pem ec2-user@<EC2-IP>`)
- [ ] 스크립트에 실행 권한 부여 (`chmod +x setup_and_deploy.sh`)
- [ ] 스크립트 실행 성공 (`./setup_and_deploy.sh`)
- [ ] 에러 없이 모든 서비스 실행 완료 메시지 확인

---

## 🧪 배포 후 테스트

- [ ] React 프론트엔드 페이지 접속 (`http://<EC2-IP>`)
- [ ] Spring Boot API 정상 작동 여부 확인 (`http://<EC2-IP>:8080/health`, 또는 API 경로)
- [ ] FastAPI 엔드포인트 확인 (`http://<EC2-IP>:8000/docs`)
- [ ] MySQL 접속 가능 여부 (`mysql -u myuser -p -h localhost`)
- [ ] 로그 확인 (`tail -f ~/spring.log`, `fastapi.log` 등)

---

## 🛡️ 보안 확인

- [ ] EC2에 불필요한 포트가 열려 있지 않은지 재확인
- [ ] MySQL 외부 접속 허용 여부 검토 (`bind-address = 0.0.0.0`)
- [ ] 필요한 경우 ufw/firewalld 적용 검토

---

## 📌 기타

- [ ] 필요 시 `redeploy_all.sh`를 사용한 코드 업데이트 가능 여부 확인
- [ ] 초기 비밀번호 및 설정은 `.env` 파일 등으로 백업 또는 별도 관리

---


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






