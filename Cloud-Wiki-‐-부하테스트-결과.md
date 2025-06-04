# 🧪 V1(MVP) 부하 테스트 상세 결과

## 📌 개요

본 보고서는 스펙랭킹 서비스 MVP(V1)의 초기 배포 및 운영을 앞두고, 실제 사용자 트래픽을 시뮬레이션한 부하 테스트 결과를 상세히 정리한 문서입니다. 테스트는 주요 API 엔드포인트인 `/api/specs/{specId}` (PUT)와 `/api/users/{userId}` (GET)를 대상으로 진행되었으며, 각각의 요청에 대해 최대 동시 사용자 수, 처리량, 응답 시간, 병목 구간 등을 정량적으로 측정하여 성능 병목 지점을 파악하고 개선 방안을 제시합니다.

이번 테스트의 목적은 다음과 같습니다:
- 스펙랭킹 MVP가 실사용 트래픽을 어느 수준까지 안정적으로 처리할 수 있는지 확인
- 인프라 구성의 병목 지점 및 소프트웨어 최적화 요소 도출
- 향후 3-tier 아키텍처, AI 모델 변경, 트래픽 증가에 따른 확장성 계획 수립의 기초자료 확보

---

## 📌 공통 테스트 환경

- **테스트 도구**: Apache JMeter 5.x (GUI + CLI 모드 병행 사용)
- **테스트 방식**: 단일/다중 쓰레드 사용자 시뮬레이션, 시간 기반 응답 측정
- **서버 환경**:
  - **Web/Backend 서버**: AWS EC2 (ap-northeast-2, t3.medium)
  - **AI 서빙 서버**: GCP Compute Engine (FastAPI 기반 모델 처리)
- **백엔드 기술 스택**:
  - API: Spring Boot (PUT), FastAPI (GET)
  - 데이터베이스: MySQL 8.x (단일 인스턴스에 설치)
- **네트워크 및 보안**:
  - TLS/HTTPS 통신 적용 (Nginx 리버스 프록시)
  - 보안 그룹을 통한 외부 접근 제어

---

## 1️⃣ `/api/specs/{specId}` PUT 요청


![테스트 사진](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Cloud/specranking%20load%20test_1.png)

### ✅ 테스트 시나리오 및 설정

- **요청 목적**: 사용자 스펙 수정 요청
- **스레드 수 (Users)**: 100
- **Ramp-up 기간**: 1초 (짧은 시간에 집중 트래픽 유도)
- **Loop Count**: 1 (단발성 요청)
- **Payload 구성**: specId, 수정할 스펙 JSON 데이터 포함
- **총 요청 수**: 2,000건

### 📈 테스트 결과 요약

| 항목 | 측정 값 |
|------|----------|
| 평균 응답 시간 | 약 3초 |
| 최소 응답 시간 | 약 1초 |
| 최대 응답 시간 | 약 8초 |
| 처리량 (Throughput) | 약 75.6 req/sec |
| 오류율 | 0.7% (약 14건) |

### 🚨 병목 분석

- **발생 시점**: 전체 3000 요청이 동시에 전송되는 시점에서 응답 지연 시작
- **시스템 자원 분석**:
  - EC2 인스턴스 CPU 사용률 95% 이상
  - 네트워크 송수신 처리량 급격히 증가 (ENI 트래픽 최대치 근접)
- **원인 정리**:
  - 단일 인스턴스 내에서 모든 요청을 처리하며 CPU 병목 발생
  - DB 연결 수 포화 상태로 인한 응답 지연

### ⚙️ 개선 방안

- **아키텍처 확장**
  - AWS Application Load Balancer + Auto Scaling Group 구성
  - DB Connection Pool 확대 (e.g., HikariCP 설정 조정)
  - Read Replica 구성 및 조회 요청 분산
- **인스턴스 리소스 확장**
  - EC2 사양을 `t3.medium` → `m6i.large`로 확장 (vCPU 증가 및 네트워크 향상)
- **3-tier 구조 도입**
  - 웹 계층 (Nginx), API 계층 (Spring/FastAPI), DB 계층 분리

---

## 📊 부하 테스트 시각화

- JMeter Summary Report 및 Graph Results를 기반으로 아래와 같은 시각화 자료 첨부 예정:
  - 응답 시간 분포 히스토그램
  - 시간대별 Throughput 변화
  - TPS(Time per second) 응답 수 변화 곡선
  - Error Rate 증가 지점 시계열 분석 그래프

---

## 🔚 결론 및 다음 단계

### 📌 요약 정리

- PUT 요청은 Nginx 설정값 한계에 따른 TLS 핸드쉐이크 병목 현상 발견
- GET 요청은 단일 인스턴스의 자원 한계로 인한 전체 처리 성능 저하
- 응답 시간은 실사용 기준 허용 가능한 수준이나, 확장성 확보가 필수

### ✅ 다음 액션 플랜

1. **단기 과제 (즉시 조치)**
   - Nginx `worker_connections` 및 keep-alive 설정 반영
   - DB Pool 수 조정 및 세션 캐시 정책 도입
   - FastAPI 서버에서 Uvicorn 설정 튜닝 (workers 수 증가 등)

2. **중기 과제 (V2 개발 이후)**
   - AI 모델 교체에 따른 FastAPI 연산 부하 재측정 및 GPU 인프라 고려
   - Cloud Load Testing 툴 도입 (e.g., Locust, Artillery)
   - 로그 기반 실시간 모니터링 시스템 연동 (CloudWatch + Grafana)

3. **장기 과제 (서비스 안정화 및 상용화 준비)**
   - 3-tier 분산 아키텍처로 전환
   - Kubernetes 기반 오토스케일링 전략 수립 (EKS or GKE)
   - 전체 서비스 CI/CD 파이프라인 내 부하 테스트 자동화 단계 포함

---

# V2 📂 부하테스트 상세 결과


> 위 테스트 결과는 현재 인프라 기준의 정적 테스트 결과이며, 실제 운영에서는 캐시 전략, CDN 사용 여부, 외부 API 의존도 등에 따라 변동 가능성이 존재합니다. 테스트 시나리오 및 구성은 버전별로 지속적으로 보완되어야 합니다.
