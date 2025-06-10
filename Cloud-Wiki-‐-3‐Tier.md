# 3️⃣-Tier 아키텍처 설계

## 📌 도입
이 문서는 안정성과 확장성을 고려한 웹 서비스의 3-Tier 아키텍처를 정의합니다.

---

## VPC 설정 


## 📱 프론트엔드 계층 (Presentation Layer)

- **서비스 구성**: `CloudFront + S3`
- **역할**: 정적 파일(React) 제공
- **보안**: 
  - CloudFront를 통한 HTTPS 제공
  - S3 버킷은 `public access block`, `CloudFront Origin Access Control (OAC)` 사용
- **기타**:
  - CloudFront 캐싱 정책 설정
  - 사용자 도메인 연결: Route 53 + ACM 인증서 사용
  - Route 53 Alias 활성화 후 cloudFront url 기입


### ❗️ CloudFront 설정




### 🗑️ S3 설정 


✅ 모든 퍼블릭 액세스 차단 설정
해당 설정을 활성화하면 아래 4개의 개별 설정이 모두 활성화됩니다. 각각은 독립적으로 설정할 수 있습니다.

1. 새 ACL을 통한 퍼블릭 액세스 차단
새로 추가된 버킷 또는 객체에 대해 퍼블릭 액세스를 부여하는 ACL을 차단합니다.

기존 리소스에 이미 존재하는 ACL에는 영향을 주지 않습니다.

2. 임의의 ACL을 통한 퍼블릭 액세스 차단
모든 ACL을 무시하여 퍼블릭 액세스를 완전히 차단합니다.

3. 새 퍼블릭 버킷 또는 액세스 지점 정책 차단
새롭게 생성된 버킷 또는 액세스 지점에 대해 퍼블릭 액세스를 허용하는 정책을 금지합니다.

기존 정책은 영향을 받지 않습니다.

4. 임의의 퍼블릭 또는 교차 계정 정책 차단
퍼블릭 또는 다른 AWS 계정에게 액세스를 부여하는 모든 정책을 무시합니다.

✅ CloudFront S3 접근 권한 정책 생성 
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowCloudFrontServicePrincipal",
            "Effect": "Allow",
            "Principal": {
                "Service": "cloudfront.amazonaws.com"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::specranking-fe-dev/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::115313776476:distribution/EXCG7KHTR8021"
                }
            }
        }
    ]
}

```



---


## ⚙️ 백엔드 계층 (Application Layer)

- **서비스 구성**: `EC2 + Docker + ECR + CodeDeploy`
- **역할**: REST API 제공
- **배포 파이프라인**:
  - GitHub Actions → ECR에 이미지 푸시
  - CodeDeploy를 통해 EC2에 배포
- **보안**:
  - EC2는 보안 그룹으로 접근 제한 (VPN 또는 특정 IP만 허용)
  - 내부 통신은 프라이빗 서브넷 사용

---

## 🔐 데이터베이스 계층 (Data Layer)

- **서비스 구성**: `RDS (MySQL or PostgreSQL)`
- **역할**: 사용자 정보 및 서비스 데이터 저장
- **보안**:
  - 프라이빗 서브넷에 위치
  - 백엔드 EC2에서만 접근 가능
  - DB 보안 그룹 설정

---

## 🦿 AI 모듈

- **서비스 구성**: `GCP Cloud Run + Cloud SQL` (또는 Vertex AI, GPU VM)
- **역할**: LLM, OCR 등의 AI 추론 API 제공
- **보안**:
  - GCP IAM 및 VPC Connector를 통한 제한적 접근
- **연동**:
  - 백엔드에서 API Gateway 혹은 직접 호출

---

## 공통 구성 요소

- **DNS**: `Route 53`을 통한 도메인 매핑
- **인증서**: `ACM`을 통해 HTTPS 적용
- **CI/CD**: `GitHub Actions`, `CodeBuild`, `CodeDeploy`, `CloudFront Invalidate`
- **모니터링 및 로깅**:
  - AWS CloudWatch
  - GCP Cloud Logging (AI)

---

