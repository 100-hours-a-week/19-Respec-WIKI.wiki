
## Kubernetes 기반 대규모 운영 환경 확장 (AWS EKS)

### 📌 EKS 도입 배경

* 자체 kubeadm 클러스터 운영 시, 마스터 HA 구성, 업그레이드 및 패치, 노드 증설 등에서 운영 부담이 큼
* AWS EKS는 Kubernetes Control Plane을 완전 관리하여 운영 오버헤드를 줄여줌
* 서버리스 옵션인 **AWS Fargate**를 통해 워커 노드 운영조차 위임 가능

#### 📁 디렉터리 구조

```
k8s/
├── namespace.yaml
├── ai-image/
│   ├── deployment.yaml
│   └── service.yaml
├── backend/
│   ├── deployment.yaml
│   └── service.yaml
├── frontend/
│   ├── deployment.yaml
│   └── service.yaml
└── ingress/
    └── ingress.yaml
```

---

### 🏗️ EKS 기반 아키텍처 개요

* 하나의 VPC 내에 다중 AZ 기반 퍼블릭/프라이빗 서브넷 구성
* 각 AZ마다 EC2 기반 EKS NodeGroup 또는 Fargate로 워커 노드 구성
* 주요 컴포넌트:

  * **ArgoCD**: GitOps 방식의 배포 자동화
  * **Prometheus / Grafana**: 클러스터 메트릭 수집 및 시각화
  * **Fluent Bit / Loki / Grafana**: 로그 수집 및 분석 (로그 + 메트릭 통합 시각화 가능)
  * **Amazon ECR**: Spring, React, Python 기반 이미지 저장소
  * **Ingress + Route53 + ALB**: 도메인 기반 트래픽 라우팅

> ![EKS Architecture](https://github.com/user-attachments/assets/a1d2c577-1af2-4298-a33a-19086f5b157b)
> 출처: [[Velog 게시글 보기](https://velog.io/@jupiter-j/EKS-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84)](https://velog.io/@jupiter-j/EKS-아키텍처-설계)

---

### ✅ 도입 효과

* **운영 부담 감소**: Control Plane 완전 관리, 장애 자동 복구, 클릭 기반 업그레이드 제공
* **고가용성 및 확장성 확보**:

  * Control Plane: 기본적으로 멀티 AZ를 통한 HA 구성
  * 워커 노드: Auto Scaling Group 및 Cluster AutoScaler/Karpenter를 통한 수평 확장
* **AWS 서비스와의 통합 용이**: ALB Ingress Controller, IAM 연동, CloudWatch 로깅, S3/EFS 등 다양한 AWS 리소스 연계 가능
* **멀티클라우드 대비 가능**: Kubernetes 표준 API 및 생태계 활용

---

### 🔧 운영 구성 예시

#### 1. Ingress 리소스 설정

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: spec-rank-ingress
  namespace: spec-rank
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    alb.ingress.kubernetes.io/load-balancer-name: spec-rank-alb
    alb.ingress.kubernetes.io/group.name: spec-rank
    kubernetes.io/ingress.class: alb
spec:
  rules:
    - http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
          - path: /ai
            pathType: Prefix
            backend:
              service:
                name: ai-image-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

#### 2. ConfigMap / Secret 예시

```yaml
kind: ConfigMap
metadata:
  name: ai-config
  namespace: spec-rank
data:
  model-path: "/models/v1"
```

#### 3. GPU 요청 및 Toleration 포함 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-image
  namespace: spec-rank
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ai-image
  template:
    metadata:
      labels:
        app: ai-image
    spec:
      tolerations:
        - key: "gpu"
          operator: "Equal"
          value: "true"
          effect: "NoSchedule"
      nodeSelector:
        gpu: "true"
      containers:
        - name: ai-image
          image: <ECR_URI>/ai-image:latest
          ports:
            - containerPort: 8080
          resources:
            limits:
              nvidia.com/gpu: 1
              cpu: "2000m"
              memory: "4Gi"
            requests:
              cpu: "1000m"
              memory: "2Gi"
```

#### 4. PersistentVolumeClaim 예시

```yaml
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: spec-rank
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
  storageClassName: gp2
```

---

### 📈 모니터링 구성: 메트릭 + 로그 통합

#### ✔️ 핵심 구성

* **Prometheus**: 클러스터의 메트릭 수집 (CPU, Memory, Pod 상태 등)
* **Fluent Bit → Loki → Grafana**: 로그 수집 → 저장 → 검색 및 시각화
* **Grafana**: Prometheus + Loki를 모두 데이터 소스로 연결하여 **로그 + 메트릭 통합 조회** 가능

#### ✔️ 실시간 연동 시나리오

* 특정 파드의 CPU 사용량 급등 → Grafana에서 해당 시점 클릭
* 동일 시간대의 관련 로그를 Loki를 통해 자동 조회 (CrashLoopBackOff, OOMKilled 등 원인 분석 가능)

---

### 🔍 모니터링 대상 항목

| 항목 구분       | 구체적 모니터링 포인트                                 |
| ----------- | -------------------------------------------- |
| **노드 상태**   | Ready 여부, 리소스 사용량 (CPU, Mem, Disk, GPU)      |
| **파드 상태**   | Pending, CrashLoopBackOff, Evicted 등         |
| **컨트롤 플레인** | kube-apiserver, etcd, scheduler 상태           |
| **컨테이너 상태** | OOMKilled, 재시작 횟수                            |
| **스토리지**    | PVC 바운드 상태, 디스크 용량 초과 여부                     |
| **네트워크**    | 서비스/Ingress 오류, DNS 해석 실패 등                  |
| **이벤트 로그**  | `kubectl describe`, `events`, `logs` 로 추적 가능|