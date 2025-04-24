<html><head></head><body><h2>Kubernetes (AWS EKS/ECS 기반): 대규모 운영 환경으로의 확장</h2>
<h3>📌 EKS 도입 배경</h3>
<ul>
<li>
<p>자체 kubeadm 클러스터 운영은 마스터 HA 구성, 업그레이드/패치, 노드 증설 등에서 운영 부담이 큼</p>
</li>
<li>
<p>AWS EKS는 Kubernetes Control Plane을 완전 관리하여 오버헤드를 줄여줌</p>
</li>
<li>
<p>서버리스 옵션인 <strong>AWS Fargate</strong>를 통해 워커 노드 운영조차 위임 가능</p>
</li>
</ul>
<h3>🏗️ EKS 기반 아키텍처 개요</h3>
<ul>
<li>
<p>하나의 VPC에 다중 AZ 기반 퍼블릭/프라이빗 서브넷 구성</p>
</li>
<li>
<p>각 AZ마다 EC2 기반 EKS NodeGroup 또는 Fargate로 워커 노드 구성</p>
</li>

<img width="768" alt="스크린샷 2025-04-24 오전 10 10 36" src="https://github.com/user-attachments/assets/a1d2c577-1af2-4298-a33a-19086f5b157b" />
<p>출처 : https://velog.io/@jupiter-j/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%A7%84%ED%96%89-EKS-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EC%84%A4%EA%B3%84-EKS-%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85</p>
<li>
<p>주요 컴포넌트:</p>
<ul>
<li>
<p><strong>ArgoCD</strong>: GitOps 배포 자동화</p>
</li>
<li>
<p><strong>Prometheus/Grafana</strong>: 클러스터 모니터링</p>
</li>
<li>
<p><strong>Amazon ECR</strong>: Spring/React/Python 이미지 저장소</p>
</li>
<li>
<p><strong>Ingress + Route53 + ALB</strong>: 도메인 기반 트래픽 라우팅</p>
</li>
</ul>
</li>
</ul>
<h3>✅ 도입 효과</h3>
<ul>
<li>
<p><strong>운영 부담 감소</strong>: Control Plane 완전 관리, 장애 자동 복구, 클릭 기반 업그레이드</p>
</li>
<li>
<p><strong>고가용성/확장성 확보</strong>:</p>
<ul>
<li>
<p>마스터: 기본 HA 구성 (Multi-AZ)</p>
</li>
<li>
<p>워커 노드: Auto Scaling Group, Cluster AutoScaler/Karpenter로 자동 확장</p>
</li>
</ul>
</li>
<li>
<p><strong>AWS 서비스 통합 용이</strong>:</p>
<ul>
<li>
<p>ALB Ingress Controller, IAM 연동, CloudWatch 로깅, S3/EFS 연계 등 지원</p>
</li>
</ul>
</li>
<li>
<p><strong>멀티클라우드 대비 가능</strong>: Kubernetes 표준 API와 생태계 활용</p>
</li>
</ul>
<h3>🔧 운영 구성 예시</h3>
<h4>1. Ingress 리소스 설정</h4>
<pre><code class="language-yaml">apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ranking-ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80,"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: &lt;ACM ARN&gt;
spec:
  rules:
  - host: "api.ranking.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: spring-backend-service
            port:
              number: 8080
  - host: "ai.ranking.com"
    http:
      paths:
      - path: /
        backend:
          service:
            name: ai-service
            port:
              number: 8000
</code></pre>
<h4>2. ConfigMap / Secret 예시</h4>
<ul>
<li>
<p>설정 파일 및 키 값을 컨테이너 외부에서 주입</p>
</li>
</ul>
<pre><code class="language-yaml">kind: ConfigMap
metadata:
  name: ai-config
  namespace: default
data:
  model-path: "/models/v1"
</code></pre>
<h4>3. 리소스 요청/제한</h4>
<pre><code class="language-yaml">resources:
  requests:
    cpu: "2"
    memory: "4Gi"
  limits:
    cpu: "4"
    memory: "8Gi"
</code></pre>
<h4>4. PersistentVolumeClaim</h4>
<pre><code class="language-yaml">kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
  storageClassName: gp2
</code></pre>
<h4>5. 모니터링 도구</h4>
<ul>
<li>
<p>Prometheus + Grafana, CloudWatch Container Insights 사용</p>
</li>
<li>
<p>Fluentd/FluentBit 통해 로그 수집 및 CloudWatch 전송</p>
</li>
</ul>

<h3>🔚 결론</h3>
<p>EKS는 랭킹닷컴 서비스처럼 다양한 구성 요소(Spring, React, AI, DB)를 <strong>통합 운영</strong>하면서도 AWS 기반의 <strong>고가용성 인프라</strong>를 유지할 수 있는 강력한 선택지입니다. Kubernetes의 자동화, AWS의 관리형 서비스, GitOps 등의 도구들을 조합하여 <strong>대규모 확장성</strong>과 <strong>운영 효율성</strong>을 모두 확보할 수 있습니다.</p></body></html>