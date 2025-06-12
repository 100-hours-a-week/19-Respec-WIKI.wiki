## 📘 CloudFront + S3 + Lambda 자동 캐시 무효화 구성 문서

### 🔎 구성 목적

정적 파일(예: 이미지, JS, CSS 등)을 S3에 업로드하면 CloudFront는 해당 객체를 캐시하여 전송 속도를 높입니다.
하지만 같은 파일명을 가진 새 객체를 업로드해도 **CloudFront는 캐시된 이전 파일을 계속 제공**할 수 있습니다.
이를 방지하기 위해 **캐시 무효화(Invalidation)** 작업이 필요하며, 이를 **자동화하기 위해 S3 이벤트 → Lambda → CloudFront Invalidation** 구조를 설정합니다.

---

### 🧱 전체 구성 흐름

```
[S3 객체 업로드 또는 삭제]
           ↓
   [S3 이벤트 트리거]
           ↓
       [Lambda 실행]
           ↓
[CloudFront 캐시 무효화 요청 전송]
```

---

### 🔧 Lambda 함수 설정

1. **Lambda 함수 생성**
2. **역할(Role) 편집** → 인라인 정책 추가

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "cloudfront:CreateInvalidation",
         "Resource": "*"
       }
     ]
   }

3. Lambda 코드 업로드 (zip 또는 inline 편집)

[cloud_front_cache.zip](https://github.com/user-attachments/files/20702041/cloud_front_cache.zip)

```js
export const handler = async (event) => {
  const key = decodeURIComponent(event.Records[0].s3.object.key.replace(/\+/g, ' '));
  const distributionId = process.env.CLOUDFRONT_DISTRIBUTION_ID || '{CLOUDFRONT_DISTRIBUTION_ID}';
```
{CLOUDFRONT_DISTRIBUTION_ID}에 직접 무효화 하고 싶은 cloudFront ID를 입력하거나 환경변수로 설정

---

### 🪣 S3 이벤트 트리거 설정

1. S3 버킷 → **속성 → 이벤트 알림 → 알림 생성**
2. 이벤트 이름 설정 (예: `AutoInvalidation`)
3. 이벤트 유형: 객체 생성 / 삭제 / 복원 등 선택
4. 대상: **Lambda 함수** 연결

---

### ✅ 기대 효과

* **수동 캐시 무효화 필요 없음** → 배포 자동화
* **최신 파일 제공 보장** → 사용자 혼란 방지
* **배포 파이프라인의 일원화 가능**
