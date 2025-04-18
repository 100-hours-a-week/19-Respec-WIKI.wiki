# 모델 API 설계
스펙 API는 두 가지 주요 엔드포인트를 제공합니다:

JSON 형식으로 스펙을 입력받는 `POST /spec/{버전}/post`   
PDF 파일을 통해 스펙을 입력받는 `POST /spec/portfolio`   

# 스펙 입력 (JSON)
엔드포인트: `POST /spec/v1/post`   
용도: 사용자의 학력, 경력, 자격증 등의 스펙 정보를 JSON 형식으로 입력받아 처리합니다.   

## 요청

이름 | 타입 | 설명 | 필수
-- | -- | -- | --
nickname | String | 사용자의 닉네임 | O
final_edu | String | 사용자의 최종학력 | O
final_status | String | 사용자의 최종학력의 상태 | O
desired_job | String | 사용자가 지원한 직종 | O
universities | Array of Object | 대학교 관련 정보 | X
└ school_name | String | 학교 이름 | X
└ degree | String | 학위 (예: 학사, 석사 등) | X
└ major | String | 전공 | X
└ gpa | Number | 학점 | X
└ gpa_max | Number | 최대 학점 | X
careers | Array of Object | 경력 정보 | X
└ company | String | 근무한 회사 이름 | X
└ role | String | 직무 또는 역할 | X
certificates | Array of String | 자격증 목록 | X
languages | Array of Object | 외국어 시험 정보 | X
└ test | String | 시험명 (예: TOEIC, JLPT 등) | X
└ score_or_grade | String | 점수 또는 등급 | X
activities | Array of Object | 활동 정보 | X
└ name | String | 활동 이름 또는 기관명 | X
└ role | String | 역할 또는 직책 | X
└ award | String | 수상 내역 (해당 시) | X

<details>
<summary>요청 예시</summary>   

```json
{
  "nickname": "임솔",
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
  "portfolio_url": "kelly_portfolio.pdf",
  "desired_job": "백엔드 개발자"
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
  "totalScore": "89"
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
  "academicScore": "85",
  "workExperienceScore": "60",
  "certificationScore": "75",
  "languageProficiencyScore": "85",
  "extracurricularScore": "80",
  "extracurricularScore": "78",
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
엔드포인트: `POST /spec/portfolio`   
용도: 사용자의 스펙 정보가 담긴 PDF 파일을 업로드하여 처리합니다.   

## 요청
필드 | 타입 | 설명 | 필수
-- | -- | -- | --
filename | String | S3에 저장된 PDF 파일명 (예: resume_홍길동.pdf) | O

<details>
<summary>요청 예시</summary>   

```json
{
  "filename": "임솔_포트폴리오",
}
```
</details>


## 성공 (200 OK)
이름 | 타입 | 설명 
-- | -- | -- 
nickname | String | 사용자 닉네임 
detail | string | 포트폴리오 내용 


<details>
<summary>응답 예시</summary>   
```json
{
  "nickname": "임솔",
  "detail": "가나다라마바사"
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
