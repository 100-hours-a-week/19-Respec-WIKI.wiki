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

## CI 구성도

![구성도](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Ci%20Flow_Chart.png)



## Unit Test / Lint Test 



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




