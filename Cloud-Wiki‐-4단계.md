# 🐳 Docker 컨테이너화 배포
---
### ✅ 도입 배경

기존 수작업 배포 방식에서는 다음과 같은 문제가 반복적으로 발생

- **개발 환경과 운영 환경 불일치**
  - "내 로컬에서는 되는데 서버에서는 안 돼요" 문제 빈번
- **배포 자동화 미비**
  - 매 배포마다 빌드 → 전송 → 실행 과정을 수동으로 수행
- **의존성 충돌**
  - 동일 서버 내 여러 서비스 간 라이브러리 충돌 가능성

---

### ✅ Docker 도입 목적

Docker를 도입한 핵심 목적은 **환경 일관성 확보**와 **CI/CD 자동화 기반 배포 효율화

| 목적 | 설명 |
|------|------|
| 환경 일관성 | 컨테이너 내부 환경을 코드로 정의하여, 어디서든 동일한 실행 환경 제공 |
| 배포 자동화 연계 | GitHub Actions와 연동하여 빌드 → 이미지화 → 배포를 자동화 |
| 빠른 확장성 | 컨테이너 수평 복제만으로 서비스 확장이 용이 |
| 테스트 효율화 | 테스트 환경도 Docker 기반으로 빠르게 구성 가능 |

---

### ✅ 서비스 맥락에서의 필요성

스펙랭킹 서비스는 **웹 서버(AWS)**와 **AI 서버(GCP GPU)**로 분리되어 있으며, 각 컴포넌트는 서로 다른 기술 스택(Spring Boot, React, Python 등)을 사용 
따라서 Docker는 다음과 같은 문제 해결에 뛰어난 성능을 보임

- 다양한 언어/런타임 환경을 가진 구성요소를 독립 실행 가능하게 분리
- AI 추론 서버의 복잡한 의존성(Python 라이브러리 등)을 하나의 이미지로 관리
- AWS, GCP 등 서로 다른 클라우드 환경에서도 동일한 이미지로 재사용 가능

---

### ✅ 도입 효과 (정량적 지표)

***차후 구현 예정***

---

### 🖼️ 배포 아키텍쳐 

![arch](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Cloud/SpecRanking_step4.png)

--- 

### 도커를 이용한 배포 전략

EC2에 도커 이미지 생성 후 배포 
---
### 🐳 Docker compose 배포 스크립트

```

# 1. EC2 접속
ssh -i your-key.pem ec2-user@your-ec2-public-ip

# 2. 시스템 업데이트
sudo yum update -y

# 3. Docker 설치
sudo yum install docker -y
sudo service docker start
sudo usermod -aG docker ec2-user

# 4. Docker Compose 설치
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# 5. 버전 확인
docker -v
docker-compose -v

```



