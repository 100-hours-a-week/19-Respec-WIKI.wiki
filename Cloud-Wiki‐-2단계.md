# 🚀 CI(지속적 통합) 파이프라인 구축 설계

---

## 🔧 CI 도구 선택 및 필요성

### **GitHub Actions 선택 이유**

1. **통합 관리의 편의성**  
   프로젝트의 코드와 일정 관리가 모두 GitHub를 통해 이루어져 혼선을 줄이고 생산성을 높일 수 있다.

2. **GitHub와의 완벽한 통합**  
   코드가 푸시되자마자 즉각적인 빌드 및 배포가 가능하다.

3. **짧은 주기의 빠른 개발에 적합**  
   2주 단위의 빠른 개발 주기에서 빠른 피드백과 즉시 대응이 가능하다

4. **쉬운 설정과 관리**  
   간단한 YAML 파일로 직관적이고 빠르게 설정 및 수정 가능하다.

5. **다양한 외부 서비스 연계**  
   AWS, GCP, Azure, Docker, Kubernetes, Terraform 등 다양한 도구와 쉽게 연동된다.

6. **강력한 커뮤니티 지원**  
   GitHub Actions Marketplace의 다양한 액션을 활용하여 문제를 쉽게 해결할 수 있다.

---

## 📈 스펙랭킹 CI 도입 효과

- **코드 버전 관리 용이**
  - 명확한 버전 관리를 통해 머지 단계 오류를 예방이 가능하다.

- **환경 및 버전별 테스트 강화**
  - 다양한 환경에서 사전 테스트로 실제 서비스에서 발생할 수 있는 문제를 예방한다.

- **서비스 안정성 강화**
  - 서비스의 신뢰성을 높이기 위해 예외 상황을 사전 발견하여 대응한다.

- **애자일 개발과 빠른 대응**
  - 2주간 개발과 유지보수 주기를 통해 빠르고 안정적인 코드 개발 및 통합이 가능하다.

---

## CI 성능 개선 및 효과 검증

***차후 구현 반영 예정입니다***

## 🛠️ CI 파이프라인 단계

1. **소스 코드 Checkout**
2. **빌드 단계** (`gradle clean build`)
3. **테스트 단계** (JUnit 단위 및 통합 테스트)
4. **정적 분석 단계** (SonarCloud 코드 품질 검사)
5. **산출물 저장 단계** (GitHub Actions 아티팩트 저장)

---

## 🌳 브랜치 전략

- **main**: 배포 가능한 안정적인 코드 유지
- **develop**: 개발자들이 작업 후 기능 테스트 진행
- **feature**: 기능 개발 브랜치 (develop에서 생성, 병합)
- **hotfix**: 긴급 수정사항 처리 (main에서 생성, develop과 main에 병합)

### Unit/Lint Test
| 브랜치        | Lint 설정                             | Unit Test 범위                            | 설명                         |
|---------------|----------------------------------------|-------------------------------------------|------------------------------|
| `feature/*`   | ✅ 기본 룰 (일반적인 Lint만)           | ✅ **빠른 단위 테스트만** (ex. `tests/unit_only/`) | 기능 개발 중, 빠른 피드백 중심 |
| `dev`         | ✅ 전체 룰 적용                        | ✅ **전체 유닛 테스트 실행**               | 통합 테스트 전 단계             |
| `hotfix/*`   | ✅ **더 엄격하게** (ex. max-len 제한 강화) | ✅ **전체 테스트 + 통합 테스트**           | 급한 오류 수정 배포 검증 단계             |
| `main`        | ✅ 전체 린트                           | ✅ 전체 테스트                             | 운영 환경으로 진입 전 최종 검증  |


---

## 📃 CI 구성도

![구성도](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Ci%20Flow_Chart.png)




## 📝 커밋 메시지 양식

<타입>: <커밋 내용 요약>

[본문(선택사항)]

[꼬리말(선택사항)]


### 타입 종류

- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 작업
- `style`: 코드 스타일 변경
- `refactor`: 리팩토링
- `test`: 테스트 추가 및 수정
- `chore`: 기타 작업 (빌드 도구 등)

### 예시

feat: 사용자 로그인 기능 추가

devise 기반 인증 로직 구현 및 단위 테스트 완료


---

## 📂 프론트엔드 파이프라인 구성 명세

**파일 경로**
.github/workflows/Frontend/ci-pipeline.yml


**YAML 구성**

```yaml

name: SpecRanking Frontend CI

on:
  push:
    paths:
      - 'frontend/**'
    branches: [main, dev, hotfix, feature]
  pull_request:
    paths:
      - 'frontend/**'
    branches: [main, dev, hotfix, feature]

env:
  DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}

jobs:
  react-test:
    name: React Lint & Build Test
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

  discord-notify:
    name: Notify Discord - Frontend
    needs: [react-test]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ env.DISCORD_WEBHOOK }}
          message: |
            🟩 **[프론트엔드 CI 결과]**
            ✅ 워크플로우: `${{ github.workflow }}`
            📦 브랜치: `${{ github.ref_name }}`
            📝 커밋: `${{ github.event.head_commit.message }}`
            🔗 [결과 보기](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }})


```

## 📂 백엔드 파이프라인 구성 명세

**파일 경로**
.github/workflows/Backend/ci-pipeline.yml


**YAML 구성**

```yaml

name: SpecRanking Backend CI

on:
  push:
    paths:
      - 'backend/**'
    branches: [main, dev, hotfix, feature]
  pull_request:
    paths:
      - 'backend/**'
    branches: [main, dev, hotfix, feature]

env:
  DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}

jobs:
  springboot-test:
    name: Spring Boot Test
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

      - name: Build with Gradle
        run: ./gradlew build

  discord-notify:
    name: Notify Discord - Backend
    needs: [springboot-test]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ env.DISCORD_WEBHOOK }}
          message: |
            🟦 **[백엔드 CI 결과]**
            ✅ 워크플로우: `${{ github.workflow }}`
            📦 브랜치: `${{ github.ref_name }}`
            📝 커밋: `${{ github.event.head_commit.message }}`
            🔗 [결과 보기](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }})


```


## 📂 AI 파이프라인 구성 명세

**파일 경로**
.github/workflows/AI/ci-pipeline.yml


**YAML 구성**

```yaml
name: SpecRanking AI (FastAPI) CI

on:
  push:
    paths:
      - 'fastapi/**'
    branches: [main, dev, hotfix, feature]
  pull_request:
    paths:
      - 'fastapi/**'
    branches: [main, dev, hotfix, feature]

env:
  DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}

jobs:
  fastapi-test:
    name: FastAPI Lint & Unit Test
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

  discord-notify:
    name: Notify Discord - AI
    needs: [fastapi-test]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ env.DISCORD_WEBHOOK }}
          message: |
            🟨 **[AI (FastAPI) CI 결과]**
            ✅ 워크플로우: `${{ github.workflow }}`
            📦 브랜치: `${{ github.ref_name }}`
            📝 커밋: `${{ github.event.head_commit.message }}`
            🔗 [결과 보기](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }})


```



