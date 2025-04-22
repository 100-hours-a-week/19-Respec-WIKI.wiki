# Kubeadm 오케스트레이션
---
## 1. Kubeadm 도입 필요성 평가

### 서비스 개요
스펙랭킹 프로젝트는 Spring Boot 기반 백엔드, React 프론트엔드, FastAPI 기반 AI 서버로 구성된 웹 애플리케이션이다. 초기에는 단일 VM에 도커 컨테이너로 배포했으나, 사용자 증가와 AI 연산 부하 증가로 인해 트래픽 분산 및 고가용성 확보가 필요한 상황이다.

### kubeadm 도입 필요성
- **수평 확장성 확보:** 워커 노드를 손쉽게 추가할 수 있어 부하 분산이 용이
- **장애 대응력 강화:** Pod 자동 재생성 등 self-healing 기능 제공
- **유지보수의 일관성:** 선언형 리소스 관리 + GitOps 기반 배포로 운영 효율화
- **자동화 시스템과의 통합:** Argo CD 및 Helm Chart 연동으로 CI/CD 강화

### 해결되는 문제
- 컨테이너 장애 시 수동 재배포 부담 감소
- 수작업 중심의 배포 환경 → 자동화된 Git 중심 운영으로 개선
- 단일 서버 운영 → 분산형 인프라로 신뢰성 확보

---

## 2. Kubeadm 클러스터 설계

### 클러스터 구성
- **Master Node**: 1대 (API Server, Scheduler, Controller, etcd)
- **Worker Node**: 2대 (서비스 컨테이너 배포)
- **CNI 플러그인**: Flannel 사용 (Pod 네트워크 `10.244.0.0/16`)

### 서비스 배포 방식
- Helm Chart를 통해 각 서비스 배포 (frontend, backend, ai)
- Argo CD에서 GitOps 기반 자동화 관리

### 스케일 전략
- **HPA (Horizontal Pod Autoscaler)** 적용
  - backend, ai 서비스는 CPU 기준 HPA 활성화
  - frontend는 고정 리플리카셋 사용 (예: 2개)
- **리플리카셋 관리**: 서비스마다 최소 2개의 파드로 구성
- **롤링 업데이트**: Deployment 오브젝트로 무중단 배포 구현

### 운영 전략
- `readinessProbe`, `livenessProbe` 설정으로 헬스 체크
- 장애 시 자동 재시작 정책 (`restartPolicy: Always`)
- 노드 간 `affinity`, `antiAffinity` 설정으로 분산 배치
- ArgoCD Sync 옵션: `prune: true`, `selfHeal: true` 사용

---

## 3. 클러스터 구성도 및 기술 명세

### 아키텍처 다이어그램

┌────────────┐ ┌────────────┐ ┌────────────┐ │ Master Node│◀──────▶│ Worker #1 │◀──────▶│ Worker #2 │ └─────┬──────┘ └────┬───────┘ └────┬───────┘ │ │ │ ▼ ▼ ▼ API Server backend / ai frontend / db Scheduler pod(HPA 적용) pod(고정 리플리카) Controller etcd

yaml
복사
편집

### 주요 설정 명세

| 항목 | 설정 |
|------|------|
| `kubeadm init` | `kubeadm init --pod-network-cidr=10.244.0.0/16` |
| `kubeadm join` | `kubeadm join <MASTER_IP>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>` |
| Helm Chart 경로 | `./charts/frontend`, `./charts/backend`, `./charts/ai` |
| Namespace | `default`, `ai-namespace` (AI만 별도 관리) |
| LoadBalancer | nginx ingress controller + external IP |
| 모니터링 | Prometheus + Grafana 설치 예정 |

### 예시 deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: registry/backend:latest
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10

```
4. 추가 시나리오 예시
노드 장애 시
Worker #1 다운 → backend/ai 파드 소멸

Scheduler가 Worker #2에 재배치

HPA가 자동으로 새로운 노드에 pod 복구

롤링 업데이트 시나리오
backend 서비스에 새 버전 Push

Argo CD가 Git 변경 감지 → diff 발생

자동 Sync 수행 → 기존 파드를 순차 교체

readinessProbe로 헬스 체크 완료 후 다음 파드 교체 진행

서비스 중단 없이 배포 완료

이 설계는 kubeadm 기반 멀티노드 Kubernetes 클러스터를 구성하여, 너희 프로젝트의 안정성, 확장성, 운영 자동화를 달성하는 데 목적이 있다. Argo CD + Helm 연동으로 기존 Docker 배포를 고도화하고, 서비스 장애에 강한 구조로 발전시킨다.

yaml
복사
편집

