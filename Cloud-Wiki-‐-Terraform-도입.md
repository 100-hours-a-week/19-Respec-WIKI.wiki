# 🛠 Terraform 

## ✅ 도입 배경 및 이유

스팩랭킹 서비스는 AI 기능이 탑재된 서비스이기 때문에 많은 리소스를 요구하는 아키텍쳐를 설계했습니다. 그러다보니 콘솔로 리소스들을 하나하나 관리하는 것에 부담이 있었고 차후 k8S 도입과 EKS 도입시 더 많은 리소스들이 생성 될 예정입니다. 따라서 계속해서 확장되는 아키텍쳐에 대응하기 위해 지속적으로 Terraform으로 apply 하며 리소스 관리 및 확장을 위해 도입하게 되었습니다.

### ✔ 도입 목적

- **일관된 인프라 재현**: 개발/운영 환경 간 구성 차이를 제거
- **Git 기반 관리**: 인프라 변경 이력을 코드로 추적 (IaC)
- **자동화와 반복성 확보**: 신규 배포/확장/삭제 시 수작업 최소화
- **모듈화 및 팀 협업**: 공통 인프라 구성 단위를 모듈로 재사용 가능
- **클라우드 간 통합 관리**: AWS 리소스를 하나의 코드베이스에서 관리

---

## 📦 Terraform 디렉토리 구조 및 구성

스펙랭킹 서비스에서는 환경 분리(dev/stage/prod)와 모듈화를 고려하여 다음과 같은 구조를 채택했습니다.

```
├── infra/
│   ├── bootstrap/                         # 원격 상태 저장소(S3, DynamoDB) 생성용
│   │   ├── main.tf
│   │   ├── terraform.tfstate
│   │   ├── terraform.tfvars
│   │   └── variables.tf
│   └── *prod/dev/stage/                              # 운영 환경 인프라 구성
│       ├── backend.tf
│       ├── main.tf
│       ├── providers.tf
│       ├── terraform.tfvars
│       └── variables.tf
├── modules/                               # 모듈화된 리소스 정의
│   ├── alb/                               # AWS Application Load Balancer
│   ├── cloudfront/                        # 정적 리소스 전송용 CDN
│   ├── codedeploy/                        # 배포 단계 자동화 구성
│   ├── ec2/                               # EC2 인스턴스 및 Auto Scaling Group
│   ├── ecr/                               # Docker 이미지 저장소 (Elastic Container Registry)
│   ├── eks/                               # Kubernetes 클러스터 (Amazon EKS)
│   ├── rds/                               # MySQL RDS 인스턴스
│   ├── s3/                                # 정적 파일 호스팅 버킷
│   └── vpc/                               # 네트워크 구성 (VPC, Subnet 등)
```



## 📌 디렉토리별 역할 설명

### `infra/bootstrap/`

- Terraform 상태 파일을 저장할 **S3 버킷**, **DynamoDB Lock Table** 등을 생성합니다.
- 초기 1회만 실행하며, `terraform backend` 구성을 위한 선행 작업입니다.
- 실행 후 `terraform.tfstate`는 S3로 이전되며 `.terraform` 디렉토리는 공유 백엔드와 연결됩니다.

### `infra/prod/`

- **운영 환경 인프라 구성**의 진입점입니다.
- `main.tf`에서 `modules/`의 리소스를 불러와 전체 인프라를 조합합니다.
- `backend.tf`는 S3 원격 상태 저장 설정을 포함합니다.
- `terraform.tfvars`는 환경별 변수 파일로, 리전, 네트워크 CIDR, DB 설정 등을 지정합니다.

### `modules/`

- 모든 Terraform 리소스를 **모듈 단위로 분리**하여 재사용성과 유지보수성을 향상시킵니다.
- 예: `alb`, `ec2`, `vpc` 등을 조합해 `infra/prod`에서 실제 인프라를 구성합니다.
---

## ⚙ 사용 방법 요약

```bash
# 1. 디렉토리 이동
cd terraform/environments/dev

# 2. 초기화 (모듈 및 provider 다운로드)
terraform init

# 3. 변경 사항 미리 보기
terraform plan -var-file=../../terraform.tfvars

# 4. 인프라 생성/변경 적용
terraform apply -var-file=../../terraform.tfvars

# 5. 인프라 제거 (필요 시)
terraform destroy -var-file=../../terraform.tfvars


