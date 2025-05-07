# 🐳 Docker 컨테이너화 배포 전략

---

## ✅ 도입 배경

기존의 수작업 배포 방식에서는 다음과 같은 문제들이 발생했습니다:

- **환경 불일치**  
  - "내 로컬에서는 되는데 서버에서는 안 돼요" 문제가 자주 발생
- **수동 빌드/배포 반복**
  - 빌드 → 전송 → 실행 과정을 사람이 직접 수행해야 함
- **의존성 충돌**
  - 서버 내 여러 프로젝트 간 종속성 충돌 우려

---

## ✅ Docker 도입 목적

Docker는 다음과 같은 목표를 위해 도입되었습니다:

| 목적             | 설명 |
|------------------|------|
| **환경 일관성**   | Dockerfile로 환경을 코드화 → 어디서나 동일 실행 |
| **배포 자동화**   | GitHub Actions + Terraform으로 CI/CD 구성 |
| **확장성**       | 수평 스케일링이 쉬움 (컨테이너 복제만으로 가능) |
| **이식성**       | AWS/GCP/Local 환경 간 동일 이미지 재사용 가능 |

---

## ✅ 서비스 맥락에서의 필요성

> 스펙랭킹 서비스는 웹(Spring Boot/React)과 AI(FastAPI/GPU) 서버로 분리되어 있고, 기술 스택과 클라우드 환경도 다름

- 이질적인 환경들을 Docker로 통일 → 독립 컨테이너 운영
- Python 기반 AI 서버의 라이브러리 복잡도 → Docker로 해결
- AWS와 GCP에서 동일 이미지로 실행 가능 → 이식성 확보

---

## 🖼️ 배포 아키텍쳐

![arch](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Cloud/SpecRanking_step4.png)

## 🧱 Terraform 기반 배포 구조

```text
Terraform으로 아키텍쳐(ECR, EC2, VPC, ALB 등) 구성
        ↓
GitHub Actions CI/CD → Docker 이미지 빌드 및 푸시
        ↓
EC2에서 docker-compose로 이미지 실행
```
📦 Terraform 코드 예시: ECR
```
resource "aws_ecr_repository" "spec_ranking" {
  name = "spec-ranking"
}
```
🧰 EC2 인스턴스: Docker 설치 명령어

```
# 1. EC2 접속
ssh -i your-key.pem ec2-user@your-ec2-ip

# 2. 시스템 업데이트 및 Docker 설치
sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo usermod -aG docker ec2-user

# 3. Docker Compose 설치
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# 4. 버전 확인
docker -v
docker-compose -v
위 설치 스크립트는 Terraform EC2 인스턴스 user_data로 자동 실행 가능
```
🔁 GitHub Actions 예시: Terraform + Docker ECR 연동

```
name: Specranking-docker-Terraform

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-northeast-2

    - name: Terraform Init & Apply
      run: |
        terraform init
        terraform apply -auto-approve

    - name: Login to Amazon ECR
      uses: aws-actions/amazon-ecr-login@v2

    - name: Build & Push Docker image
      run: |
        docker build -t ${{ secrets.ECR_REGISTRY }}/spec-ranking:${{ github.sha }} .
        docker push ${{ secrets.ECR_REGISTRY }}/spec-ranking:${{ github.sha }}

```

## 디렉토리 구조
```
SpecRanking/
├── frontend/           # React
│   └── Dockerfile
├── backend/            # Spring Boot
│   └── Dockerfile
├── ai/                 # FastAPI
│   └── Dockerfile
└── docker-compose.yml



```
## 프론트엔드 Docker File
```
FROM node:18 as builder
WORKDIR /app
COPY . .
RUN npm install && npm run build

FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html


```

## 백엔드 Docker File
```

FROM openjdk:17
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]


```

## AI Docker File

```
FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]


```
## Docker compose.yml
```
version: "3.8"

services:
  frontend:
    build:
      context: ./frontend
    container_name: frontend
    ports:
      - "3000:80"  # React 개발서버가 아닌 빌드된 정적 파일을 Nginx로 서비스한다면 80
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build:
      context: ./backend
    container_name: backend
    ports:
      - "8000:8000"
    depends_on:
      - ai
    environment:
      - AI_SERVICE_URL=http://ai:8500
    networks:
      - app-network

  ai:
    build:
      context: ./ai
    container_name: ai-service
    ports:
      - "8500:8500"
    networks:
      - app-network

networks:
  app-network:

```