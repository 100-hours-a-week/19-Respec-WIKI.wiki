# 📦 SpecRanking 인프라 단계별 배포 전략에 따른 요금 추산 (2025년 5월~7월)

## 📈 기본 정보
- 최대 예상 트래픽: **1,000명**
- 총 인프라 예산: **100만원 (약 $725 USD)**
- 초기: AWS EC2 기반 수동 배포 → Docker + CI/CD → kubeadm → EKS
- GPU 인스턴스: **5~6월은 GCP(크레딧 사용)**, **7월부터 AWS로 이전**
- 기술 스택: Spring Boot (BE) + React (FE) + MySQL (DB) + AI 모델 (GPU)

---

## 🔹 1단계: 수동 배포 (5/9 ~ 5/11)

- **배포 방식**: EC2 단일 인스턴스, 수동 배포
- **구성**:
  - EC2 `t3.medium` (Spring + React + MySQL 통합 실행)
- **특징**:
  - Docker 미사용
  - 트래픽 소규모 테스트 목적
- **예상 비용**: 약 **$10 ~ $15**

---

## 🔹 2단계: CI/CD 자동화 구축 (5/12 ~ 5/25)

- **배포 방식**: GitHub Actions + Docker 기반 CI/CD 구축
- **구성**:
  - Backend / Frontend Docker 이미지 자동 빌드 & 배포
  - S3에 정적 파일 자동 업로드
  - MySQL: EC2 내 Docker or RDS (`db.t3.micro`)
- **환경 구분**:
  - `dev`, `prod` 브랜치 → 각 환경 자동 배포
- **목표**:
  - 2주 내 CI/CD 환경 구축 및 운영 안정화
- **예상 비용**: 약 **$40 ~ $60**

---

## 🔹 3단계: Docker 기반 통합 운영 (5/26 ~ 5/31)

- **배포 방식**: CI/CD + Docker 기반 안정화 완료
- **구성**:
  - Spring Boot / React / MySQL 모두 Docker 컨테이너 운영
  - `dev`, `prod` 인스턴스 분리 운영 지속
- **성과**:
  - 수동 배포 → 자동화 전환 완료
  - 운영 안정성 확보
- **예상 비용**: 약 **$25**

---

## 🔹 4단계: kubeadm 기반 K8s 클러스터 도입 (6월)

- **배포 방식**: AWS EC2 기반 직접 Kubernetes 구축
- **구성**:
  - kubeadm 이용, 3노드 클러스터 (1 Control + 2 Worker)
  - Ingress, Metrics Server, Cert Manager 포함
  - GPU는 GCP에서 크레딧으로 on-demand 사용
- **목표**:
  - EKS 이전 전 쿠버네티스 구조 학습 및 검증
- **예상 비용**: 약 **$120**

---

## 🔹 5단계: EKS + GPU AWS 이전 (7월)

- **배포 방식**: AWS EKS (관리형 Kubernetes)
- **구성**:
  - EKS 클러스터 + ALB Ingress + Auto Scaling
  - GCP → AWS GPU 이전 (예: `g4dn.xlarge`)
- **운영**:
  - 전체 서비스 AWS 통합
  - GPU 작업 포함 완전 통합 운영
- **예상 비용**: 약 **$200 ~ 220**

---

## 💰 월별 누적 예산 요약

| 월 | 주요 단계 | 누적 비용 (USD) |
|----|-----------|-----------------|
| 5월 | 수동 배포 → Docker + CI/CD 완성 | **$80 ~ $100** |
| 6월 | kubeadm 클러스터 테스트 운영 | **$200 ~ $220** |
| 7월 | EKS 전환 + GPU AWS 이전 | **$420 ~ $450** |
| **남은 예산** | 약 $275+ | 예비비 / 트래픽 증가 대응 |

---

## 🧠 요약

| 항목 | 내용 |
|------|------|
| 트래픽 | 최대 1,000명 대응 |
| 5월 | 수동 배포 → Docker + CI/CD 전환 완료 |
| 6월 | Kubeadm 기반 K8s 클러스터 실습 및 운영 |
| 7월 | EKS + GPU 이전 → 최종 프로덕션 구조 |
| 예산 | 100만원 내 충분히 커버 가능 |

