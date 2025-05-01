# 📂 Kubeadm 오케스트레이션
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

# kubeadm 설치 및 워커노드 설정

## 📌 마스터 노드 인스턴스 사양 (GCP 기준)

| 항목 | 설정값 |
| --- | --- |
| 머신 유형 | e2-medium (2 vCPU, 4 GB RAM) |
| 디스크 | 30 GB (표준 영구 디스크) |
| 부팅 이미지 | **Ubuntu 22.04 LTS** (권장) |
| 외부 IP | 고정 IP 할당 권장 |
| 방화벽 설정 | 포트 22, 6443, 10250 열기 |

❗ **Ubuntu 24.04 LTS**는 아직 kubeadm 저장소 호환 문제가 있으므로 **22.04 LTS** 사용 권장

🚀 마스터 노드 초기화 스크립트 (부팅 후 실행)

```hcl
#!/bin/bash

set -e

echo "[1/9] 스왑 비활성화 중..."
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

echo "[2/9] 커널 모듈 설정..."
cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

echo "[3/9] sysctl 파라미터 설정..."
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

echo "[4/9] containerd 설치 중..."
sudo apt-get update
sudo apt-get install -y containerd

echo "[5/9] containerd 설정 및 systemd cgroup 적용..."
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

echo "[6/9] 기존 Kubernetes 저장소 제거..."
sudo rm -f /etc/apt/sources.list.d/kubernetes.list

echo "[7/9] 새로운 Kubernetes GPG 키 및 저장소 등록..."
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

echo "[8/9] Kubernetes 구성 요소 설치 중..."
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

echo "[9/9] 설치 완료 ✅"
kubeadm version
kubectl version --client

```

```hcl
kubeadm token create --print-join-command
```

출력예시

```hcl
kubeadm join 10.128.0.7:6443 --token 8dk19t.3p0jh980uonurmv2 \
        --discovery-token-ca-cert-hash sha256:e6ca16f03a705f9d237a863d808e8bca8498c0f3601814a05aae945c24671208 
```

토큰 재생성

```hcl
# 토큰 재생성
kubeadm token create --print-join-command

```

CA 인증서 해시가 필요한 경우 (수동 구성 시):

```hcl
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | \
    openssl rsa -pubin -outform der 2>/dev/null | \
    sha256sum | awk '{print $1}'

```

## 워커노드

```hcl
#!/bin/bash

# 1. Swap 비활성화
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# 2. 네트워크 관련 커널 파라미터 설정
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# 3. Containerd 설치 및 설정
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo systemctl restart containerd
sudo systemctl enable containerd

# 4. Kubernetes 설치
sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates curl gpg

sudo curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/trusted.gpg.d/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# 5. 시스템 재시작 (선택)
# sudo reboot

# 6. → 아래 명령어는 마스터 노드에서 복사한 join 명령어로 대체해야 합니다
# 예시:
# sudo kubeadm join 10.128.0.2:6443 --token abcdef.0123456789abcdef \
#   --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

워커노드 등록 확인 (마스터 노드에서 실행 )

```hcl
kubectl get nodes
```



# 📊 Kubernetes Horizontal Pod Autoscaler(HPA)

---


- **목표**: Kubernetes에서 HPA를 활용하여 `nginx` Deployment가 CPU 부하에 따라 자동으로 스케일되도록 구성
- **환경**:
  - 클러스터: GCP Compute Engine + kubeadm
  - CNI: Calico
  - 메트릭 수집: metrics-server
  - 대상 리소스: `nginx-deploy` (CPU 요청 명시)

---

## 🔧 구성 및 설정

### ✅ 1. metrics-server 설치 및 패치

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

#### 📌 커스터마이징 패치:

```bash
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/hostNetwork",
    "value": true
  },
  {
    "op": "replace",
    "path": "/spec/template/spec/containers/0/args",
    "value": [
      "--cert-dir=/tmp",
      "--secure-port=4443",
      "--kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname",
      "--kubelet-use-node-status-port",
      "--metric-resolution=15s",
      "--kubelet-insecure-tls"
    ]
  },
  {
    "op": "replace",
    "path": "/spec/template/spec/containers/0/ports/0/containerPort",
    "value": 4443
  }
]'
```

---

### ✅ 2. nginx Deployment에 CPU 리소스 요청 추가

```yaml
resources:
  requests:
    cpu: 100m
  limits:
    cpu: 200m
```

📌 적용 방법:

```bash
kubectl edit deployment nginx-deploy
```

→ 해당 컨테이너의 `resources:` 블럭에 위 YAML 추가

---

### ✅ 3. HPA 리소스 생성

```bash
kubectl autoscale deployment nginx-deploy   --cpu-percent=50   --min=1   --max=5
```

HPA 확인:

```bash
kubectl get hpa
```

---

## 🧪 테스트 및 검증

### 🔸 부하 생성 Pod 실행 (curl 기반)

```bash
kubectl run -i --tty load-generator --rm --image=appropriate/curl --namespace=default -- sh
```

### 🔸 셸 내부에서 부하 루프 실행

```sh
for i in {1..10}; do while true; do curl -s http://nginx-svc > /dev/null; done & done
```

---

## 🔍 상태 확인 명령어

```bash
watch kubectl get hpa
kubectl top pod
kubectl get pods -l app=nginx
```

---

## ✅ 기대 결과 예시

```text
NAME           REFERENCE                 TARGETS     MINPODS   MAXPODS   REPLICAS   AGE
nginx-deploy   Deployment/nginx-deploy   74%/50%     1         5         3          18m
```

→ `TARGETS` 값이 올라가고 `REPLICAS`가 늘어나야 정상 작동 중

---

## 🛠 트러블슈팅 정리

| 문제 | 원인 | 해결 방법 |
|------|------|------------|
| `cpu: <unknown>/50%` | metrics-server가 kubelet과 통신 불가 | insecure-tls, hostNetwork 설정 추가 |
| `Metrics API not available` | metrics-server 미작동 or TLS 설정 오류 | 로그 확인 + 패치 적용 |
| `wget: bad address 'nginx-svc'` | BusyBox Pod의 DNS 실패 | default 네임스페이스에서 실행 or FQDN 사용 |
| `cpu: 0%` 상태 지속 | 부하가 너무 약함 | `curl` 병렬 실행 또는 load-generator Pod 여러 개 생성 |

---

## ✅ 최종 요약

- HPA는 설정 외에도 아래 요건이 반드시 충족되어야 함:
  - metrics-server 정상 작동
  - 대상 Pod에 `cpu` 요청량 설정
  - 실제 CPU 부하가 들어와야 반응함
- 실습을 통해 K8s 운영에서 자주 마주칠 수 있는:
  - 리소스 요청 설정 누락
  - metrics-server 통신 이슈
  - Pod 간 DNS 문제
  - 부하 측정 오차
  까지 직접 경험하며 해결할 수 있었음

---

## 🔗 부가 참고 명령어

```bash
kubectl get svc
kubectl logs <pod-name>
kubectl get endpoints nginx-svc
kubectl describe deployment nginx-deploy
kubectl describe hpa
```

---
