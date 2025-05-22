# 🚀 CD(지속적 배포) 파이프라인 구축 설계

---
## CI/CD 아키텍쳐

![아키텍쳐](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/SpecRanking_Arch_CI%3ACD.png)
![ChatGPT Image 2025년 4월 22일 오후 02_44_39](https://github.com/user-attachments/assets/e78c504b-cb21-4123-a529-cf9507199950)

<h2>🔧 CD 도구 선택 및 필요성</h2>
<h3>선택 도구: GitHub Actions</h3>
<p>💡 GitHub Actions를 선택한 이유</p>
<ul>
<li>
<p>CI와 동일한 GitHub 기반 환경에서 CD까지 통합 관리 가능</p>
</li>
<li>
<p>AWS 및 GCP 서비스와의 연동이 용이하며, 간단한 YAML 문법으로 빠른 설정 가능</p>
</li>
<li>
<p>인프라 구축 없이 GitHub 레포지토리만으로 즉시 적용 가능</p>
</li>
</ul>
<p>🚀 도입 효과<br>
자동화된 배포 파이프라인을 통해 빠른 피드백 루프 확보 → 사용자 피드백 즉각 반영 가능</p>
<hr>
<h2>🧩 CD 적용 범위 및 배포 전략</h2>
<h3>✅ 배포 방식 1: 이중 EC2 Blue-Green 전략</h3>
<ul>
<li>
<p><strong>구성</strong>: EC2 인스턴스 2대 사용 (기존 운영용 + 신규 테스트용)</p>
</li>
<li>
<p><strong>배포 절차</strong>:</p>
<ol>
<li>
<p>신규 EC2에 코드 배포 및 통합 테스트 수행</p>
</li>
<li>
<p>테스트 통과 시:</p>
<ul>
<li>
<p>트래픽 <strong>일시 중단</strong></p>
</li>
<li>
<p>기존 EC2의 <strong>EBS Detach</strong></p>
</li>
<li>
<p>신규 EC2에 <strong>EBS Attach 및 마운트</strong></p>
</li>
<li>
<p>Route 53을 통해 <strong>트래픽 신규 EC2로 전환</strong></p>
</li>
</ul>
</li>
<li>
<p><strong>롤백 대응</strong>:</p>
<ul>
<li>
<p>기존 EC2는 <strong>30분간 유지 후 중지</strong></p>
</li>
<li>
<p><strong>1일 후 자동 삭제</strong></p>
</li>
</ul>
</li>
</ol>
</li>
<li>
<p><strong>비고</strong>:</p>
<ul>
<li>
<p>다운타임 없이 배포하는 것이 목표였으나,<br>
<code inline="">EBS Detach/Attach 과정, 마운트, DNS 전환 시점에서 서비스 중단은 불가피</code></p>
</li>
<li>
<p>수작업 단계가 많고 작업자 개입으로 인해 실제 다운타임이 발생할 수 있음</p>
</li>
</ul>
</li>
<li>
<p><strong>현실적인 예상 다운타임</strong>:</p>
<ul>
<li>
<p>EBS Detach + Attach + Mount: <strong>2~3분</strong></p>
</li>
<li>
<p>Route53 TTL 전파 지연 및 수동 전환 시간: <strong>1~2분</strong></p>
</li>
<li>
<p>예외 및 인프라 처리 지연 고려: <strong>1~2분</strong></p>
</li>
<li>
<p><strong>총 예상 다운타임</strong>: <code inline="">약 4~7분</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>✅ 배포 방식 2: Stage/Prod 구분 전략</h3>
<ul>
<li>
<p><strong>구성</strong>: Stage용 EC2 (낮은 사양) + Prod EC2</p>
</li>
<li>
<p><strong>배포 절차</strong>:</p>
<ol>
<li>
<p>Stage EC2에 새로운 코드 배포 및 테스트 수행</p>
</li>
<li>
<p>테스트 통과 시:</p>
<ul>
<li>
<p>트래픽 <strong>일시 중단</strong></p>
</li>
<li>
<p>Prod EC2에서 기존 앱 종료</p>
</li>
<li>
<p>백업 저장 후, 새로운 코드 실행</p>
</li>
</ul>
</li>
<li>
<p><strong>롤백 대응</strong>:</p>
<ul>
<li>
<p>백업된 실행 파일로 즉시 롤백 가능</p>
</li>
</ul>
</li>
</ol>
</li>
<li>
<p><strong>선정 이유</strong>:</p>
<ul>
<li>
<p>1번 방식은 이론상 무중단 배포가 가능하나, DB 문제로 인해<br>
<code inline="">현실적으로 다운타임이 발생하고 수작업도 많음</code></p>
</li>
<li>
<p>두 방식 모두 다운타임이 존재하며,<br>
<strong>2번 방식이 더 단순하고 안전하게 관리 가능</strong>하다고 판단하여 채택</p>
</li>
</ul>
</li>
<li>
<p><strong>현실적인 예상 다운타임</strong>:</p>
<ul>
<li>
<p>기존 앱 종료 및 새 코드 실행: <strong>30초 ~ 1분</strong></p>
</li>
<li>
<p>예외 처리 및 간단한 점검 시간 포함: <strong>1~2분</strong></p>
</li>
<li>
<p><strong>총 예상 다운타임</strong>: <code inline="">약 1.5~3분</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🧪 Stage EC2 선정 및 구성</h2>
<h3>✅ 목적</h3>
<ul>
<li>
<p>통합 테스트 및 사전 검증을 위한 중간 환경</p>
</li>
<li>
<p>실 서비스 운영에 영향을 주지 않으며, <code inline="">main</code> 배포 전 통합 안정성 확보 목적</p>
</li>
</ul>
<h3>✅ 요구사항</h3>
<ul>
<li>
<p><strong>간단한 통합 테스트 전용 환경</strong></p>
<ul>
<li>
<p>프론트엔드, 백엔드, 데이터베이스 연결 확인</p>
</li>
<li>
<p>외부 API(AI측) 연동 여부 및 CORS 등 네트워크 설정 확인</p>
</li>
</ul>
</li>
<li>
<p><strong>비용 효율성 고려</strong></p>
<ul>
<li>
<p>실서비스만큼의 성능은 필요 없음</p>
</li>
<li>
<p>리소스는 최소화하고, 필요 시만 기동 가능하도록 설정</p>
</li>
</ul>
</li>
</ul>
<h3>✅ 추천 인스턴스</h3>

인스턴스 유형 | vCPU | 메모리 | 특징 | 월간 비용 (On-Demand 기준)
-- | -- | -- | -- | --
t3.small | 2 | 2 GiB | 테스트 용도로 적합 | 약 $15.18
t3.micro | 2 | 1 GiB | 매우 가벼운 테스트 환경 | 약 $7.59


<ul>
<li>
<p>비용 최적화를 위해 <strong><code inline="">t3.micro</code></strong> 또는 <strong><code inline="">t3.small</code></strong> 사용</p>
</li>
</ul>
<hr>
<h2>🛠️ CD 파이프라인 설계</h2>
<h3>파이프라인 흐름</h3>
<ol>
<li>
<p>개발자가 dev 브랜치에 커밋</p>
</li>
<li>
<p>GitHub Actions가 다음을 수행</p>
<ul>
<li>
<p>Lint + Build + Test 수행</p>
</li>
<li>
<p>성공 시 Stage EC2에 배포</p>
</li>
</ul>
</li>
<li>
<p>Stage EC2에서 기능 테스트 진행<br>
✅ 기본 smoke test 또는 수동 QA</p>
</li>
<li>
<p>문제가 없다면 개발자가 main 브랜치에 머지(또는 커밋)</p>
</li>
<li>
<p>GitHub Actions가 다음을 수행</p>
<ul>
<li>
<p>다시 Lint + Build + Test 수행</p>
</li>
<li>
<p>성공 시 Prod EC2 또는 GCP Cloud Run에 배포</p>
</li>
</ul>
</li>
<li>
<p>Prod 환경에서 다음 테스트 수행<br>
✅ 정상 기동 여부 확인<br>
✅ <strong>JMeter로 부하 테스트 실행</strong></p>
<ul>
<li>
<p>동시 사용자 10 / 50 / 100명</p>
</li>
<li>
<p>오류율 &lt; 1%, p95 &lt; 500ms 조건 만족 여부 확인</p>
</li>
</ul>
</li>
<li>
<p>모든 항목 통과 시 완료</p>
</li>
</ol>

---

## 🛠️ EC2 인스턴스 초기화 스크립트 적용 방법

### ✅ 목적

* 백엔드 실행을 위한 MySQL, Java, Node.js 등의 패키지를 EC2 생성 시 자동 설치
* 수동 설치 없이 모든 환경을 **부팅 직후 자동 구성**

```bash
#!/bin/bash

set -e

exec > /var/log/user-data.log 2>&1

echo "📦 Installing MySQL 8.0"

# 1. 저장소 등록
dnf install -y https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm

# 2. GPG 체크 없이 설치
dnf install -y mysql-community-server --nogpgcheck

# 3. MySQL 서비스 시작
systemctl start mysqld
systemctl enable mysqld

# 4. 초기 비밀번호 추출
TEMP_PASSWORD=$(grep 'temporary password' /var/log/mysqld.log | awk '{print $NF}')
echo "📌 초기 루트 비밀번호: ${TEMP_PASSWORD}"

# 5. 사용자 정보
NEW_ROOT_PASSWORD='<YOUR_ROOT_PASSWORD>'
DB_NAME='spec_ranking'
DB_USER='sr_user'
DB_PASSWORD='<YOUR_DB_PASSWORD>'

# 6. 초기 SQL 실행
cat <<EOF > /tmp/init.sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '${NEW_ROOT_PASSWORD}';
CREATE DATABASE IF NOT EXISTS \`${DB_NAME}\` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS '${DB_USER}'@'localhost' IDENTIFIED BY '${DB_PASSWORD}';
GRANT ALL PRIVILEGES ON \`${DB_NAME}\`.* TO '${DB_USER}'@'localhost';
FLUSH PRIVILEGES;
EOF

mysql -u root -p"${TEMP_PASSWORD}" --connect-expired-password < /tmp/init.sql
rm /tmp/init.sql

echo "✅ MySQL 설치 및 초기화 완료"


# OpenJDK 21 설치
sudo dnf install java-21-amazon-corretto-devel -y

# Java 버전 확인
java -version

# JAVA_HOME 환경 변수 설정
echo "export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto" | sudo tee /etc/profile.d/java.sh
echo "export PATH=\$JAVA_HOME/bin:\$PATH" | sudo tee -a /etc/profile.d/java.sh

# 변경사항 적용
source /etc/profile.d/java.sh

# JAVA_HOME 확인
echo "JAVA_HOME is set to: $JAVA_HOME"

# 1. Node.js 18 설치 (Amazon Linux 2023 공식 지원 버전)
sudo dnf install -y nodejs

# 2. 설치 확인
node -v
npm -v

# Nginx 설치
sudo yum install -y nginx

# Git 설치
sudo yum install -y git
```

### ✅ 적용 위치

* **AWS 콘솔 > EC2 > 인스턴스 시작 > 고급 세부 정보 > 사용자 데이터**에 아래 스크립트 전체를 **붙여넣기**

### ✅ 적용 절차

1. AWS EC2 인스턴스 생성 화면에서
   `3단계: 구성 인스턴스 세부 정보`로 이동
2. 아래로 스크롤하여 **\[고급 세부 정보]** 클릭
3. **\[사용자 데이터]** 입력란에 스크립트 전체 복사하여 붙여넣기

   * 반드시 \*\*`#!/bin/bash`\*\*부터 포함되어야 함
4. 인스턴스를 시작하면, 최초 부팅 시 다음이 자동 실행됨:

   * MySQL 8.0 설치 및 초기화
   * Java 21, Node.js 18 설치
   * Git 설치 및 기본 CLI 환경 구성

> ✅ **주의**: Nginx 설정은 IP 정보를 알 수 없는 상태에서는 적용할 수 없기 때문에,
> 이 초기화 스크립트에는 **포함되지 않으며**, EC2 인스턴스 생성 후 수동으로 설정해야 함

---

## 🌐 Nginx 설정 자동 적용 (setup.sh 사용)

`setup.sh` 스크립트를 사용하면, 인증서 발급부터 Nginx HTTPS 프록시 설정까지 자동으로 처리됩니다.

### ✅ 전체 스크립트 예시

```bash
#!/bin/bash
set -e  # 오류 발생 시 즉시 중단

# 사용자 정의 변수
DOMAIN="stage.specranking.net"
EMAIL="sample@email.com"
REACT_PORT=3000
BACKEND_PORT=8080
FE_BUILD_DIR="/home/ec2-user/19-Respec-FE/build"
WEBROOT="/var/www/html"
NGINX_CONF_DIR="/etc/nginx/conf.d"

echo "✅ STEP 1: Certbot & 디렉토리 설치"
sudo yum install -y certbot python3-certbot-nginx
sudo mkdir -p "$WEBROOT"

echo "✅ STEP 2: 초기 Nginx 설정 (HTTP only, 인증용)"
sudo bash -c "cat > $NGINX_CONF_DIR/$DOMAIN.conf" <<EOF
server {
    listen 80;
    server_name $DOMAIN;

    root $WEBROOT;

    location /.well-known/acme-challenge/ {
        allow all;
    }

    location / {
        return 200 'certbot pre-check ok';
    }
}
EOF

echo "✅ Nginx 상태 확인 및 실행"
sudo systemctl start nginx || true
sudo nginx -t && sudo systemctl reload nginx

echo "✅ STEP 3: 인증서 발급 (Let's Encrypt)"
sudo certbot certonly --webroot -w "$WEBROOT" -d "$DOMAIN" --agree-tos --email "$EMAIL" --non-interactive

echo "✅ STEP 4: Nginx 설정 (HTTPS + 프록시 설정)"
SSL_CERT_PATH="/etc/letsencrypt/live/$DOMAIN"
sudo bash -c "cat > $NGINX_CONF_DIR/$DOMAIN.conf" <<EOF
# 80 → 443 리디렉션
server {
    listen 80;
    server_name $DOMAIN;
    return 301 https://\$host\$request_uri;
}

# 443 SSL + 정적 파일 + 백엔드 프록시
server {
    listen 443 ssl;
    server_name $DOMAIN;

    ssl_certificate $SSL_CERT_PATH/fullchain.pem;
    ssl_certificate_key $SSL_CERT_PATH/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root $FE_BUILD_DIR;
    index index.html;

    location / {
        try_files \$uri \$uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:$BACKEND_PORT;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }

    location /oauth2/ {
        proxy_pass http://127.0.0.1:$BACKEND_PORT;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }

    location /login/oauth2/ {
        proxy_pass http://127.0.0.1:$BACKEND_PORT;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }
}
EOF

echo "✅ STEP 5: FE 파일 권한 설정"
sudo chmod -R o+rX "$FE_BUILD_DIR"
sudo chmod o+x "$(dirname \"$FE_BUILD_DIR\")"
sudo chmod o+x "$FE_BUILD_DIR"

echo "✅ STEP 6: Nginx 재시작"
sudo nginx -t && sudo systemctl reload nginx

echo "🎉 완료!"
```


### ✅ 실행 방법

```bash
chmod +x setup.sh
sudo ./setup.sh
````

> 💡 EC2에 React 빌드 및 백엔드가 준비된 상태에서 실행해야 정상 작동합니다.

---
## 📂 프론트엔드 파이프라인 구성 명세

**파일경로**
.github/workflows/Frontend/cicd-pipeline.yml

**YAML 구성**

```yaml
name: Deploy Frontend to EC2

on:
  push:
    branches:
      - stage
          
jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Deploy to EC2 via SSH
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ec2-user
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            if [ ! -d "19-Respec-FE" ]; then
              git clone https://github.com/100-hours-a-week/19-Respec-FE.git
            fi

            cd 19-Respec-FE
            git checkout stage
            git pull origin stage

            npm install
            npm run build

            echo "🔍 기존 serve 프로세스 종료 시도..."
            PORT_PID=$(lsof -i:3000 -t || true)
            if [ -n "$PORT_PID" ]; then
              echo "🔴 포트 3000 사용 중, 프로세스 종료 (PID: $PORT_PID)"
              kill -9 $PORT_PID
            else
              echo "✅ 종료할 프로세스 없음"
            fi

            echo "🚀 serve 실행 시작 (build)..."
            nohup npx serve -s build -l 3000 > frontend.log 2>&1 &
            echo "✅ serve 백그라운드 실행 완료"
```


<h3>🔐 필요한 Secrets 목록</h3>

Secret 이름 | 설명
-- | --
FE_EC2_HOST | 프론트엔드 EC2 퍼블릭 IP
FE_EC2_USER | EC2 로그인 계정
FE_EC2_SSH_KEY | EC2에 접속할 수 있는 개인 키 (pem 내용)


## 📂 백엔드 파이프라인 구성 명세

**파일 경로**
.github/workflows/Backend/cicd-pipeline.yml


**YAML 구성**

```yaml
name: Deploy Backend to EC2

on:
  push:
    branches:
      - stage

jobs:
  deploy:
    runs-on: ubuntu-latest

    env:
      SPRING_DATASOURCE_URL: ${{ secrets.DB_URL }}
      SPRING_DATASOURCE_USERNAME: ${{ secrets.DB_USERNAME }}
      SPRING_DATASOURCE_PASSWORD: ${{ secrets.DB_PASSWORD }}
      SPRING_JWT_SECRET: ${{ secrets.JWT_SECRET }}
      KAKAO_CLIENT_ID: ${{ secrets.KAKAO_CLIENT_ID }}
      KAKAO_CLIENT_SECRET: ${{ secrets.KAKAO_CLIENT_SECRET }}
      BACKEND_BASE_URL: ${{ secrets.BACKEND_BASE_URL }}
      FRONTEND_BASE_URL: ${{ secrets.FRONTEND_BASE_URL }}
      AI_SERVER_URL: ${{ secrets.AI_SERVER_URL }}
      AWS_S3_BUCKET: ${{ secrets.AWS_S3_BUCKET }}
      AWS_REGION: ${{ secrets.AWS_REGION }}
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Deploy to EC2 via SSH
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ec2-user
          key: ${{ secrets.EC2_SSH_KEY }}
          envs: SPRING_DATASOURCE_URL,SPRING_DATASOURCE_USERNAME,SPRING_DATASOURCE_PASSWORD,SPRING_JWT_SECRET,KAKAO_CLIENT_ID,KAKAO_CLIENT_SECRET,BACKEND_BASE_URL,FRONTEND_BASE_URL,AI_SERVER_URL,AWS_S3_BUCKET,AWS_REGION,AWS_ACCESS_KEY_ID,AWS_SECRET_ACCESS_KEY
          script: |
            REPO_DIR=19-Respec-BE
            LOG_FILE=/home/ec2-user/backend.log
            CONFIG_PATH=src/main/resources/application.properties

            echo "📁 코드 클론 또는 진입"
            if [ ! -d "$REPO_DIR" ]; then
              git clone https://github.com/100-hours-a-week/19-Respec-BE.git
            fi
            cd $REPO_DIR
            git fetch origin
            git checkout stage
            git reset --hard origin/stage

            echo "📦 application.properties 생성 시작..."
            cat <<EOF > $CONFIG_PATH
            spring.datasource.url=$SPRING_DATASOURCE_URL
            spring.datasource.username=$SPRING_DATASOURCE_USERNAME
            spring.datasource.password=$SPRING_DATASOURCE_PASSWORD
            spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

            spring.jpa.hibernate.ddl-auto=create
            spring.jpa.show-sql=false
            spring.jpa.properties.hibernate.format_sql=false
            server.port=8080
            spring.profiles.active=auth, ai, no-spec-initialize, no-user-initialize, s3

            spring.jwt.secret=$SPRING_JWT_SECRET

            spring.security.oauth2.client.registration.kakao.client-name=kakao
            spring.security.oauth2.client.registration.kakao.client-id=$KAKAO_CLIENT_ID
            spring.security.oauth2.client.registration.kakao.client-secret=$KAKAO_CLIENT_SECRET
            spring.security.oauth2.client.registration.kakao.redirect-uri=\${backend.base-url}/login/oauth2/code/kakao
            spring.security.oauth2.client.registration.kakao.authorization-grant-type=authorization_code
            spring.security.oauth2.client.registration.kakao.client-authentication-method=client_secret_post

            spring.security.oauth2.client.provider.kakao.authorization-uri=https://kauth.kakao.com/oauth/authorize
            spring.security.oauth2.client.provider.kakao.token-uri=https://kauth.kakao.com/oauth/token
            spring.security.oauth2.client.provider.kakao.user-info-uri=https://kapi.kakao.com/v2/user/me
            spring.security.oauth2.client.provider.kakao.user-name-attribute=id

            spring.cloud.aws.s3.enabled=true
            spring.cloud.aws.stack.auto=false
            cloud.aws.s3.bucket=$AWS_S3_BUCKET
            cloud.aws.region.static=$AWS_REGION
            cloud.aws.credentials.access-key=$AWS_ACCESS_KEY_ID
            cloud.aws.credentials.secret-key=$AWS_SECRET_ACCESS_KEY

            logging.level.org.springframework.security.oauth2.client=DEBUG
            logging.level.org.springframework.web.client.RestTemplate=DEBUG
            mock.login.user=false

            backend.base-url=$BACKEND_BASE_URL
            frontend.base-url=$FRONTEND_BASE_URL
            frontend.redirect-url=\${frontend.base-url}/oauth-redirect
            spring.graphql.cors.allowed-origins=\${frontend.base-url}
            ai.server.url=http://34.22.82.133:8000
            ai.server.url.path=/spec/v1/post
            EOF

            echo "✅ application.properties 생성 완료"

            export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which javac))))
            export PATH=$JAVA_HOME/bin:$PATH

            echo "🚀 Spring Boot 빌드 시작..."
            ./gradlew clean build -x test || { echo "❌ 빌드 실패"; exit 1; }

            echo "📦 실행 가능한 JAR 선택 중..."
            JAR_FILE=$(find build/libs -name "*.jar" ! -name "*plain*" | head -n 1)
            if [ -z "$JAR_FILE" ]; then
              echo "❌ 실행 가능한 JAR 파일을 찾을 수 없습니다."
              exit 1
            fi

            echo "🛑 기존 프로세스 종료 (있다면)..."
            sudo fuser -k -n tcp 8080 || true
            sleep 2

            echo "🚀 새로운 백엔드 실행 (nohup)..."
            echo "START: $(date)" >> "$LOG_FILE"
            nohup java -jar "$JAR_FILE" --server.port=8080 >> "$LOG_FILE" 2>&1 &


            echo "⏳ 실행 대기 중..."
            for i in {1..10}; do
              BACKEND_PID=$(pgrep -f 'java -jar')
              if [ -n "$BACKEND_PID" ]; then
                echo "✅ 백엔드 실행 성공 (PID: $BACKEND_PID)"
                echo "📄 로그 미리보기:"
                [ -f "$LOG_FILE" ] && tail -n 20 "$LOG_FILE" || echo "❌ backend.log 없음"
                exit 0
              fi
              sleep 1
            done

            echo "❌ Spring Boot 실행 실패. 로그 확인:"
            echo "📄 backend.log"
            [ -f "$LOG_FILE" ] && tail -n 50 "$LOG_FILE" || echo "❌ backend.log 없음"

            echo "📄 nohup.out"
            [ -f ~/nohup.out ] && tail -n 50 ~/nohup.out || echo "❌ nohup.out 없음"

            exit 1

```

<h3>🔐 필요한 Secrets 목록 (백엔드용)</h3>


Secret 이름 | 설명
-- | --
AI_SERVER_URL | AI 서버의 엔드포인트 주소
AWS_ACCESS_KEY_ID | AWS 접근용 Access Key ID
AWS_REGION | AWS 리전 (예: ap-northeast-2)
AWS_S3_BUCKET | 사용할 S3 버킷 이름
AWS_SECRET_ACCESS_KEY | AWS 접근용 Secret Access Key
BACKEND_BASE_URL | 백엔드 서버의 기본 URL
DB_PASSWORD | DB 비밀번호
DB_URL | DB 접속 URL (예: jdbc:mysql://...)
DB_USERNAME | DB 사용자 이름
EC2_HOST | 백엔드 EC2 퍼블릭 IP 또는 도메인
EC2_INSTANCE_ID | EC2 인스턴스 ID
EC2_SSH_KEY | EC2에 접속할 수 있는 개인 키 (pem 내용)
FRONTEND_BASE_URL | 프론트엔드 기본 URL
JWT_SECRET | JWT 서명용 비밀 키
KAKAO_CLIENT_ID | 카카오 OAuth 클라이언트 ID
KAKAO_CLIENT_SECRET | 카카오 OAuth 클라이언트 시크릿

## 📂 AI 파이프라인 구성 명세

**파일 경로**
.github/workflows/AI/cicd-pipeline.yml


**YAML 구성**

```yaml
name: SpecRanking AI (FastAPI) CI/CD

on:
  push:
    paths: ['fastapi/**']
    branches: [main, dev, hotfix, feature]
  pull_request:
    paths: ['fastapi/**']
    branches: [main, dev, hotfix, feature]

env:
  DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
  GCP_PROJECT: specranking
  GCP_REGION: asia-northeast3
  SERVICE_NAME: specranking-ai

jobs:
  fastapi-test:
    name: FastAPI Lint &amp; Unit Test
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: fastapi
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install flake8 pytest

      - name: Run Lint
        run: flake8 .

      - name: Run Unit Tests
        run: pytest

  deploy-cloud-run:
    name: Deploy to GCP Cloud Run
    runs-on: ubuntu-latest
    needs: fastapi-test
    if: ${{ success() &amp;&amp; github.ref == 'refs/heads/main' }}
    steps:
      - uses: actions/checkout@v3

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v1
        with:
          credentials_json: '${{ secrets.GCP_SA_KEY }}'

      - name: Set up gcloud CLI
        uses: google-github-actions/setup-gcloud@v1
        with:
          project_id: ${{ env.GCP_PROJECT }}

      - name: Build &amp; Deploy to Cloud Run
        run: |
          gcloud builds submit --tag gcr.io/${{ env.GCP_PROJECT }}/${{ env.SERVICE_NAME }} ./fastapi
          gcloud run deploy ${{ env.SERVICE_NAME }} \
            --image gcr.io/${{ env.GCP_PROJECT }}/${{ env.SERVICE_NAME }} \
            --platform managed \
            --region ${{ env.GCP_REGION }} \
            --allow-unauthenticated

  discord-notify:
    name: Notify Discord - AI
    needs: [deploy-cloud-run]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ env.DISCORD_WEBHOOK }}
          message: |
            🟨 **[AI (FastAPI) CI/CD 결과]**
            ✅ 브랜치: `${{ github.ref_name }}`
            📝 커밋: `${{ github.event.head_commit.message }}`
            🔗 [결과 보기](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }})



```

<h3>🔐 필요한 Secrets 목록</h3>

Secret 이름 | 설명
-- | --
GCP_SA_KEY | GCP 서비스 계정의 JSON 키 (Cloud Run 배포 권한 포함)

