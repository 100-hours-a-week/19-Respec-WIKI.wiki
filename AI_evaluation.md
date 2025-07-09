## 입력 1
```json
{
    "nickname": "김개발",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "인터넷·IT",
    "universities": [
      {
        "school_name": "서울대학교",
        "degree": "학사",
        "major": "컴퓨터공학과",
        "gpa": 3.8,
        "gpa_max": 4.5
      }
    ],
    "careers": [
      {
        "company": "네이버",
        "role": "인턴",
        "work_month": 6
      }
    ],
    "certificates": [
      "정보처리기사",
      "SQLD"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "850"
      }
    ],
    "activities": [
      {
        "name": "대학교 프로그래밍 동아리",
        "role": "부회장",
        "award": "해커톤 대상"
      }
    ]
  }
```
## 결과 1
``` json
{
  "nickname": "김개발",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학원 과정에서 뛰어난 성적으로 왕창 배웠으며, 네이버 인턴의 경험에서도 실무적인 IT 역량을 보여줄 수 있었다.",
      "v3_assessment": "IT전문성 뛰어나며 데이터분석 역량과 프로그래밍 언어 활용능력 보완 필요",
      "length_diff": 23
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "김개발",
      "totalScore": 95.78433200195092,
      "academicScore": 100,
      "workExperienceScore": 100,
      "certificationScore": 100,
      "languageProficiencyScore": 85.85858585858584,
      "extracurricularScore": 81.32315610728222,
      "assessment": "대학원 과정에서 뛰어난 성적으로 왕창 배웠으며, 네이버 인턴의 경험에서도 실무적인 IT 역량을 보여줄 수 있었다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "김개발",
      "totalScore": 95.78433200195092,
      "academicScore": 100,
      "workExperienceScore": 100,
      "certificationScore": 100,
      "languageProficiencyScore": 85.85858585858584,
      "extracurricularScore": 81.32315610728222,
      "assessment": "IT전문성 뛰어나며 데이터분석 역량과 프로그래밍 언어 활용능력 보완 필요",
      "model_version": "v3"
    }
  }
}
```

## 입력 2
```json
{
    "nickname": "박마케팅",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "마케팅·광고·홍보",
    "universities": [
      {
        "school_name": "연세대학교",
        "degree": "학사",
        "major": "경영학과",
        "gpa": 3.5,
        "gpa_max": 4.3
      }
    ],
    "careers": [
      {
        "company": "롯데",
        "role": "인턴",
        "work_month": 3
      },
      {
        "company": "스타트업 ABC",
        "role": "정규직",
        "work_month": 12
      }
    ],
    "certificates": [
      "AMA 마케팅 자격증",
      "Google Analytics 인증"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "920"
      },
      {
        "test": "OPIC",
        "score_or_grade": "IH"
      }
    ],
    "activities": [
      {
        "name": "대학생 마케팅 연합동아리",
        "role": "회장",
        "award": "마케팅 공모전 금상"
      },
      {
        "name": "광고 크리에이티브 공모전",
        "role": "팀장",
        "award": "은상"
      }
    ]
  }

```
## 결과 2
``` json

```

## 입력 3
```json
{
    "nickname": "정금융",
    "final_edu": "대학원",
    "final_status": "졸업",
    "desired_job": "금융",
    "universities": [
      {
        "school_name": "고려대학교",
        "degree": "학사",
        "major": "경제학과",
        "gpa": 3.9,
        "gpa_max": 4.3
      },
      {
        "school_name": "고려대학교",
        "degree": "석사",
        "major": "금융공학과",
        "gpa": 4.1,
        "gpa_max": 4.3
      }
    ],
    "careers": [
      {
        "company": "KB증권",
        "role": "인턴",
        "work_month": 6
      }
    ],
    "certificates": [
      "CPA",
      "FRM",
      "투자상담사"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "950"
      },
      {
        "test": "TEPS",
        "score_or_grade": "850"
      }
    ],
    "activities": [
      {
        "name": "금융동아리 FINE",
        "role": "회장",
        "award": "투자 경진대회 1위"
      }
    ]
  }
```
## 결과 3
``` json

```

## 입력 4
```json
{
    "nickname": "강영업",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "영업·고객상담",
    "universities": [
      {
        "school_name": "부산대학교",
        "degree": "학사",
        "major": "국제무역학과",
        "gpa": 3.2,
        "gpa_max": 4.5
      }
    ],
    "careers": [
      {
        "company": "현대자동차",
        "role": "정규직",
        "work_month": 18
      }
    ],
    "certificates": [
      "국제무역사",
      "텔레마케팅관리사"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "750"
      },
      {
        "test": "JPT",
        "score_or_grade": "650"
      }
    ],
    "activities": [
      {
        "name": "대학생 창업동아리",
        "role": "영업팀장",
        "award": ""
      }
    ]
  },
```
## 결과 4
``` json

```

## 입력 5
```json
{
    "nickname": "윤건설",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "건설",
    "universities": [
      {
        "school_name": "한양대학교",
        "degree": "학사",
        "major": "토목공학과",
        "gpa": 3.6,
        "gpa_max": 4.5
      }
    ],
    "careers": [
      {
        "company": "현대건설",
        "role": "인턴",
        "work_month": 8
      }
    ],
    "certificates": [
      "건설안전기사",
      "측량및지형공간정보기사",
      "콘크리트기사"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "720"
      }
    ],
    "activities": [
      {
        "name": "토목공학 학회",
        "role": "총무",
        "award": ""
      }
    ]
  }
```
## 결과 5
``` json

```

## 입력 6
```json
{
    "nickname": "조미디어",
    "final_edu": "대학교",
    "final_status": "재학",
    "desired_job": "미디어",
    "universities": [
      {
        "school_name": "중앙대학교",
        "degree": "학사",
        "major": "신문방송학과",
        "gpa": 3.7,
        "gpa_max": 4.5
      }
    ],
    "careers": [
      {
        "company": "SBS",
        "role": "인턴",
        "work_month": 2
      }
    ],
    "certificates": [
      "방송통신기사",
      "컴활 1급"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "880"
      },
      {
        "test": "OPIC",
        "score_or_grade": "AL"
      }
    ],
    "activities": [
      {
        "name": "대학 방송국",
        "role": "PD",
        "award": "대학방송제 작품상"
      },
      {
        "name": "영상 제작 동아리",
        "role": "편집팀장",
        "award": ""
      }
    ]
  },
```
## 결과 6
``` json

```

## 입력 7
```json
{
    "nickname": "한연구",
    "final_edu": "대학원",
    "final_status": "재학",
    "desired_job": "연구개발·설계",
    "universities": [
      {
        "school_name": "KAIST",
        "degree": "학사",
        "major": "전자공학과",
        "gpa": 4.1,
        "gpa_max": 4.3
      },
      {
        "school_name": "KAIST",
        "degree": "석사",
        "major": "전자공학과",
        "gpa": 4.2,
        "gpa_max": 4.3
      }
    ],
    "careers": [
      {
        "company": "삼성전자 종합기술원",
        "role": "인턴",
        "work_month": 12
      }
    ],
    "certificates": [
      "전자기사",
      "무선설비기사"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "920"
      },
      {
        "test": "TOEFL",
        "score_or_grade": "105"
      }
    ],
    "activities": [
      {
        "name": "IEEE 학생회",
        "role": "회장",
        "award": ""
      },
      {
        "name": "국제 학술대회",
        "role": "발표자",
        "award": "우수논문상"
      }
    ]
  },
```
## 결과 7
``` json

```

## 입력 8
```json
{
    "nickname": "신사무",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "경영·사무",
    "universities": [
      {
        "school_name": "이화여자대학교",
        "degree": "학사",
        "major": "경영학과",
        "gpa": 3.4,
        "gpa_max": 4.3
      }
    ],
    "careers": [
      {
        "company": "LG전자",
        "role": "인턴",
        "work_month": 3
      }
    ],
    "certificates": [
      "컴활 1급",
      "회계관리 1급",
      "사무자동화산업기사"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "780"
      }
    ],
    "activities": [
      {
        "name": "대학생 경영학회",
        "role": "기획팀원",
        "award": ""
      },
      {
        "name": "봉사동아리",
        "role": "총무",
        "award": "우수봉사자상"
      }
    ]
  }
```
## 결과 8
``` json

```

## 입력 9
```json
{
    "nickname": "최디자인",
    "final_edu": "2_3년제 대학교",
    "final_status": "졸업",
    "desired_job": "디자인",
    "universities": [
      {
        "school_name": "홍익대학교 세종캠퍼스",
        "degree": "전문학사",
        "major": "시각디자인과",
        "gpa": 4.2,
        "gpa_max": 4.5
      }
    ],
    "careers": [
      {
        "company": "디자인 스튜디오 XYZ",
        "role": "인턴",
        "work_month": 4
      }
    ],
    "certificates": [
      "GTQ 1급",
      "컬러리스트 기사"
    ],
    "languages": [
      {
        "test": "TOEIC",
        "score_or_grade": "650"
      }
    ],
    "activities": [
      {
        "name": "대학생 디자인 전시회",
        "role": "기획팀장",
        "award": "우수작품상"
      }
    ]
  }
```
## 결과 9
``` json

```

## 입력 10
```json
{
    "nickname": "이신입",
    "final_edu": "고등학교",
    "final_status": "졸업",
    "desired_job": "생산·제조",
    "universities": [],
    "careers": [],
    "certificates": [
      "지게차운전기능사",
      "전기기능사"
    ],
    "languages": [],
    "activities": [
      {
        "name": "기능경기대회",
        "role": "참가자",
        "award": "지역예선 동상"
      }
    ]
  }
```
## 결과 10
``` json

```