# 📊 JMeter 부하 테스트 시나리오 (SpecRanking)

## 🎯 테스트 목적

- 최대 **1,000명 예상 동시 사용자** 기준으로 API 성능 검증
- 주요 기능(API)의 응답 속도, 안정성 확인
- CI/CD 이후 Docker 운영 환경에서 **최대 트래픽 처리 능력 측정**
- **EKS 이전 전 성능 임계점 파악**

---

## 🧪 테스트 환경

| 항목 | 내용 |
|------|------|
| 테스트 도구 | Apache JMeter 5.6.3 |
| 대상 서버 | Docker 기반 Spring Boot API 서버 |
| 테스트 위치 | 동일 VPC 내 EC2 or 로컬 |
| 테스트 시점 | CI/CD 안정화 이후 (5/26~5/31 중) |
| 네트워크 조건 | 평균 RTT 10ms 내외 (VPC 내부) |

---

## 🧱 시나리오 구조

### 1. 가정 조건 및 시나리오

- 로그인, 회원가입 없이도 접근 가능한 공개 API 존재
- JSON 기반 REST API
- 트래픽 분포는 평시 100명, 피크 시 1,000명
- 스펙랭킹은 취업 정보 시스템이므로 취업 공채시즌에 가장 많은 트래픽이 몰린다
- 인턴 및 상시 모집은 항상 채용 공고가 올라오는 경우가 많다 

---

### 2. 주요 타겟 API

| API 경로 | 설명 | 요청 타입 | 중요도 |
|----------|------|-----------|--------|
| `/api/specs/rank` | 전체 스펙 랭킹 조회 | GET | ★★★ |
| `/api/specs` | 개인 스펙 저장 | POST | ★★★ |
| `/api/users/{id}` | 사용자 정보 조회 | GET | ★★☆ |
| `/api/users/login` | 로그인 요청 | POST | ★★☆ |

---

### 3. Thread Group 구성

| 항목 | 설정 값 |
|------|----------|
| Number of Threads (Users) | 100, 300, 500, 1,000 (점진적 증가) |
| Ramp-Up Period | 60 seconds |
| Loop Count | 1 (혹은 3회 반복) |
| Duration | 최대 5분 내외 |

---

## 🛠 테스트 단계

### ✅ 1단계: 기본 API 가용성 확인
- 50명 동시 접속
- 주요 GET/POST API 모두 호출
- 응답 코드 200 / 평균 응답시간 100ms 이하 목표

### ✅ 2단계: 정상 부하 테스트 (100~500 유저)
- 순차적으로 100 → 300 → 500으로 증가
- 비즈니스 로직 포함 API (POST /api/specs 등) 중심
- TPS (Transactions Per Second), 오류율 기록

### ✅ 3단계: 최대 부하 시뮬레이션 (1,000 유저)
- 1,000 유저, 60초 Ramp-up
- 시스템 안정성, 병목 여부 확인

---

## 📈 주요 모니터링 지표

| 지표 | 설명 | 목표 |
|------|------|------|
| 평균 응답 시간 | 전체 요청 평균 응답시간 | 200ms 이하 |
| 95% 응답 시간 | 상위 95% 응답시간 | 500ms 이하 |
| 오류율 | HTTP 오류 발생 비율 | 1% 이하 |
| TPS | 초당 처리 요청 수 | 50~100 TPS 이상 |

---

## 📂 결과 기록

- JTL 파일로 저장 후 그래프 플러그인으로 시각화
- HTML 리포트 생성
- CPU, Memory 사용량은 EC2 CloudWatch 또는 `docker stats`로 병행 측정

---

## 📋 예제 JMeter 설정 요약

```plaintext
Thread Group:
- Users: 500
- Ramp-Up: 60s
- Loop Count: 1

HTTP Request Sampler:
- Method: GET
- Path: /api/specs/rank
- Header: Content-Type: application/json
