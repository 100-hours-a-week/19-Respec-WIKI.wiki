# 🚀 CD(지속적 배포) 파이프라인 구축 설계

---
## CI/CD 아키텍쳐

![아키텍쳐](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/SpecRanking_Arch_CI%3ACD.png)

## 🔧 CD 도구 선택 및 필요성

### 선택 도구: GitHub Actions + GCP Cloud Run or AWS EC2

1. **프로젝트 특성과 환경 고려**  
   - 4개월 단기 프로젝트로 초기에는 **비용을 고려해 단일 인스턴스(Big Bang 배포)**부터 시작한다.  
   - 점진적으로 **Blue-Green 배포**, **Rolling Update**, **오토스케일링**으로 확장한다.

2. **GitHub Actions 선택 이유**  
   - CI와 동일한 환경에서 통합 관리 가능
   - GCP/AWS와 연동이 쉬우며, 설정이 간단한 YAML 기반 구성  

3. **도입 효과**  
   - 빠른 배포 주기 확보 → 사용자 피드백 반영 속도 증가  
   - **JMeter를 통한 자동 부하 테스트**로 안정성 확보  
   - 무중단 배포 전략 도입 준비 및 확장 기반 마련

---

## 🧩 CD 적용 범위 및 배포 전략

### 적용 방식

- **스테이징은 자동 배포**, 운영 환경은 승인 기반 수동 배포 (Continuous Delivery 방식)

### 배포 전략: **Big Bang → Blue-Green 전환**

| 단계     | 배포 방식      | 설명 |
|----------|----------------|------|
| 초기     | Big Bang 배포  | 단일 Cloud Run/EC2 인스턴스에 통합 배포 |
| 중반     | Blue-Green     | 두 인스턴스 간 트래픽 스위칭 통한 무중단 배포 |
| 확장     | Rolling/Canary | 사용자 그룹별 점진 배포, 부하 분산 |

---

## 🛠️ CD 파이프라인 설계

### 파이프라인 흐름

1. CI 완료 후 빌드 아티팩트 확보
2. GCP Cloud Run 또는 AWS EC2에 Big Bang 방식 배포
3. **JMeter 부하 테스트** 자동 실행
4. 헬스 체크 및 오류 모니터링
5. 승인 후 운영 배포 or 롤백

### JMeter 부하 테스트 계획

- `.jmx` 테스트 플랜으로 GitHub에 보관
- **10 / 50 / 100 동시 사용자** 시나리오 실행
- 기준:
  - 오류율 < 1%
  - 응답 시간 p95 < 500ms

---

## GCP와 AWS 요금 차이 및 전략 


## AI GPU 사용 전력 및 방안 


## 📂 파이프라인 구성 명세

**파일경로**
.github/workflows/cd-pipeline.yml

yaml
복사
편집

**GitHub Actions 예시 (GCP 기준)**

```yaml
name: SpecRanking CD Pipeline

on:
  workflow_run:
    workflows: ["SpecRanking CI Pipeline"]
    types:
      - completed
    branches:
      - main

jobs:
  deploy-to-cloud:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'success'
    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v1
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          service_account_key: ${{ secrets.GCP_SA_KEY }}

      - name: Build Docker image
        run: |
          docker build -t gcr.io/${{ secrets.GCP_PROJECT_ID }}/spec-ranking:$GITHUB_SHA .
          docker push gcr.io/${{ secrets.GCP_PROJECT_ID }}/spec-ranking:$GITHUB_SHA

      - name: Deploy to Cloud Run
        run: |
          gcloud run deploy spec-ranking \
            --image gcr.io/${{ secrets.GCP_PROJECT_ID }}/spec-ranking:$GITHUB_SHA \
            --platform managed \
            --region asia-northeast3 \
            --allow-unauthenticated

      - name: Run JMeter Load Test
        run: |
          sudo apt-get update && sudo apt-get install -y openjdk-17-jre-headless wget unzip
          wget https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-5.5.zip
          unzip apache-jmeter-5.5.zip
          ./apache-jmeter-5.5/bin/jmeter -n -t test-plan/spec-ranking-loadtest.jmx -l result.jtl

```

🔐 보안 및 시크릿 관리
GitHub Secrets를 이용한 GCP 서비스 계정 키 또는 AWS IAM 키 관리

.env 또는 GitHub 환경변수로 환경 정보 주입
