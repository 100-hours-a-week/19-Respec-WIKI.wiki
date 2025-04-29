## 일반 AWS 개발자용 정책

### 📜 정책(JSON)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "s3:*",
        "logs:*",
        "cloudwatch:*",
        "route53:Get*",
        "route53:List*",
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:DescribeRepositories",
        "ecr:ListImages",
        "lambda:InvokeFunction",
        "iam:GetUser",
        "iam:ChangePassword"
      ],
      "Resource": "*"
    }
  ]
}

```

---

### ✨ 정책 설명

| 서비스 | 목적 |
| --- | --- |
| EC2 (`ec2:*`) | 개발용 EC2 인스턴스 생성, 수정, 삭제 등 전체 관리 |
| S3 (`s3:*`) | S3 버킷 및 객체 업로드, 다운로드, 조회, 삭제 관리 |
| CloudWatch Logs (`logs:*`) | EC2 및 기타 서비스의 로그 조회 및 관리 |
| CloudWatch Monitoring (`cloudwatch:*`) | 애플리케이션 모니터링 및 알람 설정 |
| Route53 (`route53:Get*`, `route53:List*`) | 호스팅 영역 및 DNS 레코드 조회 (읽기 전용) |
| ECR (Elastic Container Registry) | ECR 저장소의 Docker 이미지 조회 및 다운로드 (읽기 전용) |
| Lambda (`lambda:InvokeFunction`) | 기존 Lambda 함수 호출(실행) 가능 (배포나 수정 권한 없음) |
| IAM (`iam:GetUser`, `iam:ChangePassword`) | 본인 IAM 사용자 정보 조회 및 비밀번호 변경 가능 |

---

### 🚀 요약

- 이 정책은 **일반적인 AWS 개발자**가 필요한 서비스를 사용할 수 있도록 설계되었습니다.
- 개발자는 EC2 인스턴스 및 S3 버킷을 관리하고, CloudWatch를 통해 로그 및 모니터링 데이터를 확인할 수 있습니다.
- Route53 DNS 정보를 조회할 수 있으며, ECR에서 Docker 이미지를 가져올 수 있습니다.
- 기존 Lambda 함수를 테스트 목적으로 실행할 수 있습니다.
- IAM 권한은 최소화하여, 본인 계정의 비밀번호 변경 및 정보 조회만 허용합니다.
- **보안 강화 설계:**
    
    불필요한 VPC, RDS, IAM 전체 권한은 부여하지 않으며, 필요 시 별도 추가 권한을 통해 관리합니다.
    

---

## Cloud 담당자용 정책

### 📜 정책(JSON)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["*"],
      "Resource": "*"
    }
  ]
}

```

---

### ✨ 정책 설명

| 서비스 | 목적 |
| --- | --- |
| 전체 (`*`) | AWS의 모든 리소스 및 서비스에 대한 전체 접근 허용 |

---

### 🚀 요약

- 이 정책은 **Cloud 인프라를 총괄 관리하는 사용자**를 위한 것입니다.
- AWS 계정 내 모든 리소스와 서비스에 대해 생성, 수정, 삭제, 관리가 가능합니다.
- IAM 사용자 및 역할 생성, 네트워크(VPC) 구성, 보안 설정 등 모든 관리 작업을 수행할 수 있습니다.
- **최고 수준의 관리자 권한**을 부여하므로, 해당 사용자에게는 반드시 **MFA(다중 인증)** 설정을 적용해야 합니다.

---

## AI 팀원용 정책

### 📜 정책(JSON)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetUser",
        "iam:ChangePassword"
      ],
      "Resource": "*"
    }
  ]
}

```

---

### ✨ 정책 설명

| 서비스 | 목적 |
| --- | --- |
| IAM (`iam:GetUser`) | 본인 IAM 사용자 정보 조회 허용 |
| IAM (`iam:ChangePassword`) | 본인 IAM 사용자 비밀번호 변경 허용 |

---

### 🚀 요약

- 이 정책은 **AWS를 주로 사용하지 않는 AI팀 사용자**를 위한 것입니다.
- 사용자는 본인의 IAM 계정 정보를 조회하거나 비밀번호를 변경할 수 있습니다.
- EC2, S3, RDS 등의 AWS 리소스에는 접근할 수 없습니다.
- **AWS 사용자 계정(identity)만 유지하는 용도**로 사용됩니다.

---

# 📌 주의사항

- **Cloud 담당자**: 항상 MFA를 활성화하고, 작업 로그를 추적할 것.
- **개발자**: 필요 시 추가 권한(ECR Push, Route53 레코드 수정 등)을 개별 부여.
- **AI 팀원**: 리소스 접근이 필요할 경우 사전 검토 후 권한 추가 부여.