# 🚀 CD(지속적 배포) 파이프라인 구축 설계

---
## CI/CD 아키텍쳐

![아키텍쳐](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/SpecRanking_Arch_CI%3ACD.png)
![ChatGPT Image 2025년 4월 22일 오후 02_44_39](https://github.com/user-attachments/assets/e78c504b-cb21-4123-a529-cf9507199950)

## 🔧 CD 도구 선택 및 필요성

### 선택 도구: GitHub Actions

💡 GitHub Actions를 선택한 이유
- CI와 동일한 GitHub 기반 환경에서 CD까지 통합 관리 가능

- AWS 및 GCP 서비스와의 연동이 용이하며, 간단한 YAML 문법으로 빠른 설정 가능

- 인프라 구축 없이 GitHub 레포지토리만으로 즉시 적용 가능

🚀 도입 효과
자동화된 배포 파이프라인을 통해 빠른 피드백 루프 확보 → 사용자 피드백 즉각 반영 가능

---

물론입니다. 아래처럼 가독성 높고 명확하게 정리해볼 수 있습니다:

---

## 🧩 CD 적용 범위 및 배포 전략

# 🧩 CD 적용 범위 및 배포 전략

## ✅ 배포 방식 1: 이중 EC2 Blue-Green 전략

- **구성**: EC2 인스턴스 2대 사용 (기존 운영용 + 신규 테스트용)
- **배포 절차**:
  1. 신규 EC2에 코드 배포 및 통합 테스트 수행
  2. 테스트 통과 시:
     - 트래픽 **일시 중단**
     - 기존 EC2의 **EBS Detach**
     - 신규 EC2에 **EBS Attach 및 마운트**
     - Route 53을 통해 **트래픽 신규 EC2로 전환**
  3. **롤백 대응**:
     - 기존 EC2는 **30분간 유지 후 중지**
     - **1일 후 자동 삭제**

- **비고**:
  - 다운타임 없이 배포하는 것이 목표였으나,  
    `EBS Detach/Attach 과정, 마운트, DNS 전환 시점에서 서비스 중단은 불가피`
  - 수작업 단계가 많고 작업자 개입으로 인해 실제 다운타임이 발생할 수 있음

- **현실적인 예상 다운타임**:
  - EBS Detach + Attach + Mount: **2~3분**
  - Route53 TTL 전파 지연 및 수동 전환 시간: **1~2분**
  - 예외 및 인프라 처리 지연 고려: **1~2분**
  - **총 예상 다운타임**: `약 4~7분`

---

## ✅ 배포 방식 2: Stage/Prod 구분 전략

- **구성**: Stage용 EC2 (낮은 사양) + Prod EC2
- **배포 절차**:
  1. Stage EC2에 새로운 코드 배포 및 테스트 수행
  2. 테스트 통과 시:
     - 트래픽 **일시 중단**
     - Prod EC2에서 기존 앱 종료
     - 백업 저장 후, 새로운 코드 실행
  3. **롤백 대응**:
     - 백업된 실행 파일로 즉시 롤백 가능

- **선정 이유**:
  - 1번 방식은 이론상 무중단 배포가 가능하나,  
    `현실적으로 다운타임이 발생하고 수작업도 많음`
  - 두 방식 모두 다운타임이 존재하며,  
    **2번 방식이 더 단순하고 안전하게 관리 가능**하다고 판단하여 채택

- **현실적인 예상 다운타임**:
  - 기존 앱 종료 및 새 코드 실행: **30초 ~ 1분**
  - 예외 처리 및 간단한 점검 시간 포함: **1~2분**
  - **총 예상 다운타임**: `약 1.5~3분`

---

## 🧪 Stage EC2 선정 및 구성

### ✅ 목적

- 통합 테스트 및 사전 검증을 위한 중간 환경
- 실 서비스 운영에 영향을 주지 않으며, `main` 배포 전 통합 안정성 확보 목적

### ✅ 요구사항

- **간단한 통합 테스트 전용 환경**
  - 프론트엔드, 백엔드, 데이터베이스 연결 확인
  - 외부 API(AI측) 연동 여부 및 CORS 등 네트워크 설정 확인
- **비용 효율성 고려**
  - 실서비스만큼의 성능은 필요 없음
  - 리소스는 최소화하고, 필요 시만 기동 가능하도록 설정

### ✅ 추천 인스턴스

| 인스턴스 유형 | vCPU | 메모리 | 특징 | 월간 비용 (On-Demand 기준) |
|---------------|------|--------|------|-----------------------------|
| t3.small      | 2    | 2 GiB  | 테스트 용도로 적합 | 약 $15.18                  |
| t3.micro      | 2    | 1 GiB  | 매우 가벼운 테스트 환경 | 약 $7.59                   |

- 비용 최적화를 위해 **`t3.micro` 또는 `t3.small`** 사용
---

## 🛠️ CD 파이프라인 설계

### 파이프라인 흐름
1. 개발자가 dev 브랜치에 커밋
2. GitHub Actions가 다음을 수행
   - Lint + Build + Test 수행
   - 성공 시 Stage EC2에 배포

3. Stage EC2에서 기능 테스트 진행
   ✅ 기본 smoke test 또는 수동 QA

4. 문제가 없다면 개발자가 main 브랜치에 머지(또는 커밋)

5. GitHub Actions가 다음을 수행
   - 다시 Lint + Build + Test 수행
   - 성공 시 Prod EC2 또는 GCP Cloud Run에 배포

6. Prod 환경에서 다음 테스트 수행
   ✅ 정상 기동 여부 확인
   ✅ **JMeter로 부하 테스트 실행**
      - 동시 사용자 10 / 50 / 100명
      - 오류율 < 1%, p95 < 500ms 조건 만족 여부 확인

7. 모든 항목 통과 시 완료


### JMeter 부하 테스트 계획

- `.jmx` 테스트 플랜으로 GitHub에 보관
- **10 / 50 / 100 동시 사용자** 시나리오 실행
- 기준:
  - 오류율 < 1%
  - 응답 시간 p95 < 500ms

---

## 📂 프론트엔드 파이프라인 구성 명세

**파일경로**
.github/workflows/Frontend/cicd-pipeline.yml

**YAML 구성**

```yaml
name: SpecRanking Frontend CI/CD

on:
  push:
    paths: ['frontend/**']
    branches: [main, dev]
  pull_request:
    paths: ['frontend/**']
    branches: [main, dev]

env:
  DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}

jobs:
  react-ci:
    name: React Lint &amp; Build Test
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v3

      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run Lint
        run: npm run lint

      - name: Run Build
        run: npm run build

  deploy-to-ec2:
    name: Deploy to AWS EC2
    runs-on: ubuntu-latest
    needs: react-ci
    if: ${{ success() &amp;&amp; github.ref == 'refs/heads/main' }}
    steps:
      - uses: actions/checkout@v3

      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Build frontend again
        run: |
          npm install
          npm run build
        working-directory: frontend

      - name: Copy build files to EC2
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.FE_EC2_HOST }}
          username: ${{ secrets.FE_EC2_USER }}
          key: ${{ secrets.FE_EC2_SSH_KEY }}
          source: "frontend/build/*"
          target: "/home/${{ secrets.FE_EC2_USER }}/frontend/build/"

      - name: Reload frontend on EC2 (if needed)
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.FE_EC2_HOST }}
          username: ${{ secrets.FE_EC2_USER }}
          key: ${{ secrets.FE_EC2_SSH_KEY }}
          script: |
            echo "✅ 배포 완료 - 프론트엔드 빌드 파일 반영됨"
            # 예: Nginx 재시작 등 필요 시 여기에 추가
            # sudo systemctl reload nginx

  discord-notify:
    name: Notify Discord
    runs-on: ubuntu-latest
    needs: [deploy-to-ec2]
    if: always()
    steps:
      - name: Send Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ env.DISCORD_WEBHOOK }}
          message: |
            🟩 **[프론트엔드 CI/CD 결과]**
            ✅ 브랜치: `${{ github.ref_name }}`
            📝 커밋: `${{ github.event.head_commit.message }}`
            🔗 [결과 보기](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }})

```


<h3>🔐 필요한 Secrets 목록</h3>

Secret 이름 | 설명
-- | --
DISCORD_WEBHOOK | 디스코드 웹훅 URL
FE_EC2_HOST | 프론트엔드 EC2 퍼블릭 IP
FE_EC2_USER | EC2 로그인 계정
FE_EC2_SSH_KEY | EC2에 접속할 수 있는 개인 키 (pem 내용)


## 📂 백엔드 파이프라인 구성 명세

**파일 경로**
.github/workflows/Backend/cicd-pipeline.yml


**YAML 구성**

```yaml
name: SpecRanking Backend CI/CD

on:
  push:
    paths: ['backend/**']
    branches: [main, dev]
  pull_request:
    paths: ['backend/**']
    branches: [main, dev]

env:
  DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}

jobs:
  spring-ci:
    name: Spring Boot Build &amp; Test
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build &amp; Test
        run: ./gradlew build

  deploy-to-ec2:
    name: Deploy to AWS EC2
    runs-on: ubuntu-latest
    needs: spring-ci
    if: ${{ success() &amp;&amp; github.ref == 'refs/heads/main' }}
    steps:
      - uses: actions/checkout@v3

      - name: Copy jar to EC2
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.BE_EC2_HOST }}
          username: ${{ secrets.BE_EC2_USER }}
          key: ${{ secrets.BE_EC2_SSH_KEY }}
          source: "backend/build/libs/*.jar"
          target: "/home/${{ secrets.BE_EC2_USER }}/backend/"

      - name: Restart Spring Boot app on EC2
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.BE_EC2_HOST }}
          username: ${{ secrets.BE_EC2_USER }}
          key: ${{ secrets.BE_EC2_SSH_KEY }}
          script: |
            pkill -f 'java.*\.jar' || true
            nohup java -jar /home/${{ secrets.BE_EC2_USER }}/backend/*.jar &gt; backend.log 2&gt;&amp;1 &amp;

  discord-notify:
    name: Notify Discord
    needs: [deploy-to-ec2]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Send Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ env.DISCORD_WEBHOOK }}
          message: |
            🟦 **[백엔드 CI/CD 결과]**
            ✅ 브랜치: `${{ github.ref_name }}`
            📝 커밋: `${{ github.event.head_commit.message }}`
            🔗 [결과 보기](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }})

```

<h3>🔐 필요한 Secrets 목록 (백엔드용)</h3>

Secret 이름 | 설명
-- | --
DISCORD_WEBHOOK | 디스코드 알림용 웹훅
BE_EC2_HOST | 백엔드 EC2 퍼블릭 IP
BE_EC2_USER | EC2 로그인 계정
BE_EC2_SSH_KEY | EC2에 접속할 수 있는 개인 키 (pem 내용)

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
DISCORD_WEBHOOK | 디스코드 알림 웹훅
GCP_SA_KEY | GCP 서비스 계정의 JSON 키 (Cloud Run 배포 권한 포함)

