# 🚀 CD(지속적 배포) 파이프라인 구축 설계

---
## CI/CD 아키텍쳐

![아키텍쳐](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/SpecRanking_Arch_CI%3ACD.png)
![ChatGPT Image 2025년 4월 22일 오후 02_44_39](https://github.com/user-attachments/assets/e78c504b-cb21-4123-a529-cf9507199950)

## 🔧 CD 도구 선택 및 필요성

### 선택 도구: GitHub Actions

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

<h2>🧩 CD 적용 범위 및 배포 전략</h2>
<h3>🎯 적용 방식</h3>
<ul>
<li>
<p><strong>Stage EC2</strong>와 <strong>Prod EC2</strong> 두 인스턴스를 활용한 환경 분리 배포</p>
</li>
<li>
<p><code inline="">dev</code> 브랜치 커밋 시: <strong>Stage EC2</strong>에 배포 후, 다른 인스턴스와의 통합 테스트 진행</p>
</li>
<li>
<p><code inline="">main</code> 브랜치 커밋 시: <strong>Prod EC2</strong>에 자동 배포</p>
</li>
<li>
<p><strong>GPU 서버</strong>의 경우, 비용 문제로 인해 <code inline="">main</code> 브랜치에서 바로 테스트 및 배포 진행</p>
</li>
</ul>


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

