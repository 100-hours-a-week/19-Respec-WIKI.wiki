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
<h3>새로운 버전 배포 시 시나리오</h3>
<ul>
<li>
<p><strong>시점:</strong> 오후 1시</p>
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
<h2>4. 시스템 구성도 및 명세</h2>
<ul>
<li>
<p><strong>프론트엔드:</strong> React</p>
</li>
<li>
<p><strong>백엔드:</strong> Spring Boot</p>
</li>
<li>
<p><strong>DB:</strong> MySQL</p>
</li>
<li>
<p><strong>모두 하나의 서버에서 구동</strong></p>
</li>
</ul>
<h3>배포 전/중/후 상태</h3>
<ul>
<li>
<p>배포 전: 앱 서버 정상, 트래픽 유입</p>
</li>
<li>
<p>배포 중: 전체 중단 발생 가능</p>
</li>
<li>
<p>배포 후: 최신 코드 반영된 앱이 실행 중</p>
</li>
</ul>
<hr>
<h2>5. 제출 항목</h2>
<h3>✅ 수작업 배포 아키텍처 다이어그램</h3>

![빅뱅배포 drawio](https://github.com/user-attachments/assets/4984cfb0-9a6a-472d-a582-07a70fd0a780)


</code></pre>
<ul>
<li>
<p>모든 구성 요소 단일 서버에 탑재</p>
</li>
</ul>
<h3>✅ 배포 절차 설명서 (체크리스트 포함)</h3>

단계 | 담당자 | 작업 내용 | 사용 도구 | 예상 소요 시간
-- | -- | -- | -- | --
1 | 클라우드 팀 | 최신 커밋 확인 | GitHub | 1분
2 | 클라우드 팀 | 서버 접속 | SSH | 1분
3 | 클라우드 팀 | 앱 중지 | systemctl stop app | 1분
4 | 클라우드 팀 | 코드 업데이트 | git pull origin main | 2분
5 | 클라우드 팀 | 의존성 설치 | npm install | 2분
6 | 클라우드 팀 | 마이그레이션/빌드 | npm run build | 2분
7 | 클라우드 팀 | 앱 시작 | systemctl start app | 1분


<ul>
<li>
<p><strong>총 소요 시간:</strong> 약 10분</p>
</li>
<li>
<p><strong>다운타임:</strong> 약 5~7분 예상</p>
</li>
</ul>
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
<li>
<p>팀원 전원이 접근 가능</p>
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


## 2단계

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

---

## 📝 커밋 메시지 양식

<타입>: <커밋 내용 요약>

[본문(선택사항)]

[꼬리말(선택사항)]

markdown
복사
편집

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

yaml
복사
편집

---

## 📂 파이프라인 구성 명세

**파일 경로**
.github/workflows/ci-pipeline.yml

yaml
복사
편집

**YAML 구성**

```yaml
name: SpecRanking CI Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: 코드 체크아웃
        uses: actions/checkout@v4

      - name: Java 및 Gradle 설정
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: 종속성 설치 및 빌드
        run: ./gradlew clean build

      - name: 정적 코드 분석 (SonarCloud)
        uses: SonarSource/sonarcloud-github-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

      - name: 단위 및 통합 테스트 실행
        run: ./gradlew test

      - name: 아티팩트 저장
        uses: actions/upload-artifact@v4
        with:
          name: mvp-build-artifact
          path: build/libs/*.jar
```
주요 설정 설명
테스트 성공 기준: 모든 JUnit 테스트 통과

정적 분석: SonarCloud로 코드 품질 관리

산출물 경로: build/libs/*.jar 파일 GitHub Actions 아티팩트로 저장



## 3단계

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



## 4단계

## 5단계

## 6단계

## 7단계