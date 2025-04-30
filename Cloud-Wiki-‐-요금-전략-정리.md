# 📦 SpecRanking 인프라 단계별 요금 전략 (2025년 5월~7월)

## 📈 기본 정보
- 최대 예상 트래픽: **1,000명**
- 총 인프라 예산: **100만원 (약 $725 USD)**
- 인프라 구성 고도화 흐름:
  - **5월**: EC2 기반 수동 배포 → GitHub Actions CI/CD → Docker 통합 운영
  - **6월**: AWS EC2 위에 kubeadm 기반 K8s 클러스터 구축
  - **7월**: AWS EKS 전환 + GCP GPU → AWS GPU 이전
- 데이터베이스:
  - **5/9~5/25까지**: EC2에 직접 설치된 MySQL 사용
  - **5/26 이후**: Docker 기반 MySQL (또는 RDS) 사용

---

## 🔹 1단계: 수동 배포 (5/9 ~ 5/11)

- **배포 방식**: EC2 단일 인스턴스, 수동 배포
- **구성**:
  - EC2 `t3.medium` 1대
  - Spring Boot + React + MySQL (직접 설치) 통합 운영
- **특징**:
  - Docker 미사용
  - 테스트 목적 초기 배포
- **예상 비용**: 약 **$10 ~ $15**

---

## 🔹 2단계 / 3단계: CI/CD 자동화 구축 (5/12 ~ 5/25)

- **배포 방식**: GitHub Actions 기반 CI/CD 구축
- **구성**:
  - Spring Boot / React 앱 → Docker 빌드 & GitHub Actions 배포
  - 정적 프론트: S3 + CloudFront
  - DB: EC2에 **직접 설치된 MySQL** 사용 (Docker 아님)
- **환경 구분**:
  - `dev`, `prod` 브랜치 기반 자동 배포
- **성과**:
  - 자동화된 CI/CD 파이프라인 확보
  - 데이터베이스는 로컬 방식 유지
- **예상 비용**: 약 **$40 ~ $60**

---

## 🔹 3단계: Docker 기반 통합 운영 (5/26 ~ 5/31)

- **배포 방식**: Docker Compose 기반 완전 통합 운영
- **구성**:
  - Spring Boot, React, MySQL 모두 Docker 컨테이너화
  - CI/CD와 연동하여 자동 배포
- **DB 전환**:
  - EC2 내부 Docker 기반 MySQL로 전환하거나
  - 필요시 RDS (`db.t3.micro`, 월 $15 미만)로 대체
- **성과**:
  - 완전한 컨테이너 운영 환경 확보
  - 운영 효율성, 확장성 향상
- **예상 비용**: 약 **$25**

---

## 🔹 5단계: kubeadm 기반 K8s 클러스터 도입 (6월)

- **배포 방식**: AWS EC2 기반 직접 Kubernetes 구축
- **구성**:
  - kubeadm 클러스터 (1 Control + 2 Worker)
  - Ingress + Cert Manager + Metrics Server 운영
  - MySQL 컨테이너 or RDS 사용
  - GCP GPU 인스턴스: 크레딧 기반 필요 시만 운영
- **예상 비용**: 약 **$120**

---

## 🔹 6단계: EKS + GPU AWS 이전 (7월)

- **배포 방식**: AWS EKS로 완전 이전
- **구성**:
  - EKS + ALB Ingress + Auto Scaling + Multi-env 구조
  - GPU: GCP → AWS `g4dn.xlarge` 등으로 이전
- **성과**:
  - 고가용성, 클라우드 네이티브 인프라 완성
- **예상 비용**: 약 **$200 ~ $220**

---

## 💰 월별 누적 예산 요약

| 월 | 주요 단계 | 누적 비용 (USD) |
|----|-----------|-----------------|
| 5월 | 수동 배포 → CI/CD + Docker 완성 | **$80 ~ $100** |
| 6월 | kubeadm 클러스터 구축 및 운영 | **$200 ~ $220** |
| 7월 | EKS 전환 + GPU AWS 이전 | **$420 ~ $450** |
| **남은 예산** | 약 $275+ | 예비비 / GPU 장시간 가동 대응 |

---

## 🧠 요약

| 항목 | 내용 |
|------|------|
| 트래픽 | 최대 1,000명 대응 |
| 5월 | 수동 배포 → CI/CD 구축 → Docker 통합 완료 |
| 6월 | Kubeadm 기반 K8s 클러스터 실습 및 운영 |
| 7월 | EKS 전환 + GCP GPU → AWS 이전 |
| DB 사용 전략 | 수동 & CI/CD까지 EC2 직접설치 → 이후 Docker/RDS 전환 |
| 예산 | 100만원 내 충분히 커버 가능 |

