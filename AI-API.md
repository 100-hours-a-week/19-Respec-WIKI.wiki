# 모델 API 설계
스펙 API는 다음의 엔드포인트를 제공합니다:

JSON 형식으로 스펙을 입력받는 `POST /spec/v1/post`, `POST /spec/v2/post`   
JSON 형식으로 포트폴리오의 텍스트 값을 불러오는 `POST /ocrspec`  

V1: 
- 웹페이지의 입력데이터를 LLM에 전송하여 점수를 측정합니다   

V2:
- pdf 포트폴리오가 없는 경우: 웹페이지의 입력데이터를 V1과 동일한 처리를 하지만 V1보다 상세한 점수를 반환합니다.
- pdf 포트폴리오가 있는 경우: V2 요청에서 filelink 필드가 포함되면, 해당 URL의 PDF 파일을 OCR 모델에 전송하여 텍스트를 추출합니다. 이후 사용자의 입력 데이터와 추출된 포트폴리오 텍스트를 함께 분석하여 상세 점수를 측정합니다. 

# 스펙 입력 (JSON)
엔드포인트: `POST /spec/v1/post`, `POST /spec/v2/post`   
용도: 사용자의 학력, 경력, 자격증 등의 스펙 정보를 JSON 형식으로 입력받아 처리합니다.   

## V1 요청

이름 | 타입 | 설명 | 필수
-- | -- | -- | --
nickname | String | 사용자의 닉네임 | O
final_edu | String | 사용자의 최종학력 | O
final_status | String | 사용자의 최종학력의 상태 | O
desired_job | String | 사용자가 지원한 직종 | O
universities | Array of Object | 대학교 관련 정보 | X
└ school_name | String | 학교 이름 | X
└ degree | String | 학위 (아래 선택 목록 확인) | X
└ major | String | 전공 | X
└ gpa | Number | 학점 | X
└ gpa_max | Number | 최대 학점 | X
careers | Array of Object | 경력 정보 | X
└ company | String | 근무한 회사 이름 | X
└ role | String | 직무 또는 역할 | X
└ work_month | Number | 근무 개월 | X
certificates | Array of String | 자격증 목록 | X
languages | Array of Object | 외국어 시험 정보 | X
└ test | String | 시험명 (아래 선택 목록 확인) | X
└ score_or_grade | String | 점수 또는 등급 | X
activities | Array of Object | 활동 정보 | X
└ name | String | 활동 이름 또는 기관명 | X
└ role | String | 역할 또는 직책 | X
└ award | String | 수상 내역 (해당 시) | X


<details>
<summary>학위 선택 목록</summary>

- 수료
- 전문학사
- 학사
- 석사
- 박사
</details>

<details>
<summary>외국어 시험명 선택 목록</summary>

- TOEIC
- TOEFL 
- TEPS 
- G-TELP 
- FLEX 
- OPIc 
- TOEIC Speaking
- TEPS Speaking 
- G-TELP Speaking 
- IELTS
- SNULT (독어, 불어, 러시아어, 중국어, 일본어, 스페인어)
- HSK (중국어)
- JPT (일본어)
- FLEX (독어, 불어, 스페인어, 러시아어, 일본어, 중국어)
- OPIc (중국어, 러시아어, 스페인어, 일본어, 베트남어)
</details>

<details>
<summary>사용자가 지원한 직종 목록</summary>

- 경영·사무
- 마케팅·광고·홍보 
- 무역·유통
- 인터넷·IT
- 생산·제조
- 영업·고객상담 
- 건설
- 금융
- 연구개발·설계
- 디자인
- 미디어
- 전문·특수직
</details>

<details>
<summary>직무 또는 역할</summary>

- 인턴
- 정규직
- 대표
</details>

<details>
<summary>V1 요청 예시</summary>   

```json
{
  "nickname": "임솔",
  "final_edu": "고등학교",
  "final_status": "졸업",
  "desired_job": "인터넷_IT",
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
      "role": "인턴",
      "work_month": 6
    }
  ],
  "certificates": [
    "AMA 마케팅 자격증",
    "MS Office"
  ],
  "languages": [
    {
      "test": "TOEIC_ENGLISH",
      "score_or_grade": "950"
    },
    {
      "test": "OPIC_ENGLISH",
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
  ]
}
```
</details>


## 응답 예시
## V1 성공 (200 OK)
이름 | 타입 | 설명 
-- | -- | -- 
nickname | String | 사용자 닉네임 
totalScore | Number | 총점 (가중치 또는 평균 기반 계산) 

<details>
<summary>응답 예시</summary>   

```json
{
  "nickname": "임솔",
  "totalScore": 78
}
```
</details>

## V2 요청

이름 | 타입 | 설명 | 필수
-- | -- | -- | --
nickname | String | 사용자의 닉네임 | O
final_edu | String | 사용자의 최종학력 | O
final_status | String | 사용자의 최종학력의 상태 | O
desired_job | String | 사용자가 지원한 직종 | O
universities | Array of Object | 대학교 관련 정보 | X
└ school_name | String | 학교 이름 | X
└ degree | String | 학위 (아래 선택 목록 확인) | X
└ major | String | 전공 | X
└ gpa | Number | 학점 | X
└ gpa_max | Number | 최대 학점 | X
careers | Array of Object | 경력 정보 | X
└ company | String | 근무한 회사 이름 | X
└ role | String | 직무 또는 역할 | X
└ work_month | Number | 근무 개월 | X
certificates | Array of String | 자격증 목록 | X
languages | Array of Object | 외국어 시험 정보 | X
└ test | String | 시험명 (아래 선택 목록 확인) | X
└ score_or_grade | String | 점수 또는 등급 | X
activities | Array of Object | 활동 정보 | X
└ name | String | 활동 이름 또는 기관명 | X
└ role | String | 역할 또는 직책 | X
└ award | String | 수상 내역 (해당 시) | X


<details>
<summary>학위 선택 목록</summary>

- 수료
- 전문학사
- 학사
- 석사
- 박사
</details>

<details>
<summary>외국어 시험명 선택 목록</summary>

- TOEIC
- TOEFL 
- TEPS 
- G-TELP 
- FLEX 
- OPIc 
- TOEIC Speaking
- TEPS Speaking 
- G-TELP Speaking 
- IELTS
- SNULT (독어, 불어, 러시아어, 중국어, 일본어, 스페인어)
- HSK (중국어)
- JPT (일본어)
- FLEX (독어, 불어, 스페인어, 러시아어, 일본어, 중국어)
- OPIc (중국어, 러시아어, 스페인어, 일본어, 베트남어)
</details>

<details>
<summary>V2 요청 예시</summary>   

```json
{
  "nickname": "임솔",
  "final_edu": "고등학교",
  "final_status": "졸업",
  "desired_job": "인터넷_IT",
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
      "role": "인턴",
      "work_month": 6
    }
  ],
  "certificates": [
    "AMA 마케팅 자격증",
    "MS Office"
  ],
  "languages": [
    {
      "test": "TOEIC_ENGLISH",
      "score_or_grade": "950"
    },
    {
      "test": "OPIC_ENGLISH",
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
  ]
}
```
</details>

## V2 성공 (200 OK)
이름 | 타입 | 설명 
-- | -- | -- 
nickname | String | 사용자 닉네임 
academicScore | Number | 학업 성취 점수 
workExperienceScore | Number | 경력 점수 
certificationScore | Number | 자격증 점수 
languageProficiencyScore | Number | 외국어 능력 점수 
extracurricularScore | Number | 대외활동 점수 
totalScore | Number | 총점 (가중치 또는 평균 기반 계산) 

<details>
<summary>응답 예시</summary>   

```json
{
  "nickname": "임솔",
  "academicScore": 85,
  "workExperienceScore": 60,
  "certificationScore": 75,
  "languageProficiencyScore": 85,
  "extracurricularScore": 80,
  "totalScore": 78
}
```
</details>

## 실패 (400 Bad Request)
필드 | 타입 | 설명
-- | -- | -- 
message | String | 사용자에게 보여줄 수 있는 오류 메시지


## 실패 (500 Internal Server Error)
필드 | 타입| 설명
-- | -- | -- 
message | String | 서버에서 예기치 못한 오류가 발생했습니다.

# 포트폴리오 PDF 입력
엔드포인트: `POST /ocrspec `   
용도: 사용자의 이력서 정보가 담긴 PDF 파일을 URL로 접근한다.   

## 요청
필드 | 타입 | 설명 | 필수
-- | -- | -- | --
filelink | String | S3에 저장된 PDF URL | O

<details>
<summary>요청 예시</summary>   

```json
{
  "filelink": "S3 URL/임솔_포트폴리오"
}
```
</details>


## 성공 (200 OK)
이름 | 타입 | 설명 
-- | -- | -- 
final_edu | String | 사용자의 최종학력 
final_status | String | 사용자의 최종학력의 상태 
universities | Array of Object | 대학교 관련 정보 
└ school_name | String | 학교 이름 
└ degree | String | 학위 (아래 선택 목록 확인) 
└ major | String | 전공 
└ gpa | Number | 학점 
└ gpa_max | Number | 최대 학점 
careers | Array of Object | 경력 정보 
└ company | String | 근무한 회사 이름 
└ role | String | 직무 또는 역할 
└ work_month | Number | 근무 개월 
certificates | Array of String | 자격증 목록 
languages | Array of Object | 외국어 시험 정보 
└ test | String | 시험명 (아래 선택 목록 확인) 
└ score_or_grade | String | 점수 또는 등급 
activities | Array of Object | 활동 정보 
└ name | String | 활동 이름 또는 기관명 
└ role | String | 역할 또는 직책 
└ award | String | 수상 내역 (해당 시) 


<details>
<summary>응답 예시</summary>   

```json
{
  "final_edu": "고등학교",
  "final_status": "졸업",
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
      "role": "인턴",
      "work_month": 6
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
  ]
}
```
</details>

## 실패 (400 Bad Request)
필드 | 타입 | 설명
-- | -- | -- 
message | String | 사용자에게 보여줄 수 있는 오류 메시지

## 실패 (500 Internal Server Error)
필드 | 타입| 설명
-- | -- | -- 
message | String | 서버에서 예기치 못한 오류가 발생했습니다.
