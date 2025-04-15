# 모델 API 설계
스펙 API는 두 가지 주요 엔드포인트를 제공합니다:

JSON 형식으로 스펙을 입력받는 `spec/post`   
PDF 파일로 스펙을 입력받는 `spec/portfolio`   

## 스펙 입력 (JSON)
엔드포인트: `POST /spec/post`   
용도: 사용자의 학력, 경력, 자격증 등의 스펙 정보를 JSON 형식으로 입력받아 처리합니다.   
요청 본문   
```json
{
  "nickname": "임솔",                  
  "final_edu": "고등학교",             
  "final_status": "졸업",               
  "desired_job": "백엔드 개발자",       
  
  
  "universities": [
    {
      "school_name": "서울대학교",
      "degree": "학사",
      "major": "경영학과",
      "gpa": 3.9,
      "gpa_max": 4.3
    }
  ],
  "careers": [
    {
      "company": "삼성 SDS",
      "role": "인턴"
    }
  ],
  "certificates": [
    "AMA 마케팅 자격증",
    "MS Office"
  ],
  "languages": [
    {
      "test": "TOEIC",
      "score_or_grade": "950"
    },
    {
      "test": "OPIC",
      "score_or_grade": "IH"
    }
  ],
  "activities": [
    {
      "name": "대학생 마케팅 동아리",
      "role": "임원",
      "award": ""
    },
    {
      "name": "대학생 마케팅 공모전",
      "role": "임원",
      "award": "우수상"
    }
  ],           
  "portfolio": "kelly_portfolio.pdf"  
}
```
응답 예시
성공 (200 OK)
```json
{
  "message": "predict_success",
  "data": {
    "nickname": "임솔",
    "academicScore": 85,
    "workExperienceScore": 75,
    "certificationScore": 90,
    "languageProficiencyScore": 80,
    "extracurricularScore": 70,
    "totalScore": 80
  }
}
```
실패 (400 Bad Request)
```json
{
  "status": 400,
  "code": "INVALID_INPUT",
  "message": "요청 데이터가 유효하지 않습니다",
  "details": {
    "field": "final_edu",
    "issue": "필수 항목이 누락되었습니다",
    "received": null,
    "expected": "string"
  },
  "timestamp": "2025-04-15T12:34:56Z"
}
```
## 스펙 PDF 입력
엔드포인트: `POST /spec/portfolio`   
용도: 사용자의 스펙 정보가 담긴 PDF 파일을 업로드하여 처리합니다.   
요청 본문   
```Content-Type: multipart/form-data

{
  "file": "<파일 업로드 - PDF 형식>", // [필수] PDF 파일
  "nickname": "임솔"                // [필수] 사용자 닉네임
}
```
응답 예시
성공 (200 OK)
```json
{
  "success": true,
  "message": "PDF 파일이 성공적으로 업로드되었습니다.",
  "data": {
    "nickname": "임솔",
    "academicScore": 85,
    "workExperienceScore": 75,
    "certificationScore": 90,
    "languageProficiencyScore": 80,
    "extracurricularScore": 70,
    "totalScore": 80
  }
}
```
실패 (400 Bad Request)
```json
{
  "success": false,
  "message": "파일 업로드에 실패했습니다.",
  "errors": [
    {
      "code": "INVALID_FILE_TYPE",
      "message": "PDF 파일만 업로드할 수 있습니다."
    }
  ]
}
```