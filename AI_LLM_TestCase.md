# 스펙분석 테스트 케이스
## 표준 테스트 데이터
```json
{
  "nickname": "김개발",
  "final_edu": "대학교",
  "final_status": "졸업",
  "desired_job": "인터넷_IT",
  "universities": [
    {
      "school_name": "서울대학교",
      "degree": "학사",
      "major": "컴퓨터공학과",
      "gpa": 3.5,
      "gpa_max": 4.5
    }
  ],
  "careers": [
    {
      "company": "네이버",
      "role": "인턴",
      "work_month": 3
    }
  ],
  "certificates": ["정보처리기사", "SQLD"],
  "languages": [
    {
      "test": "TOEIC_ENGLISH",
      "score_or_grade": "820"
    }
  ],
  "activities": [
    {
      "name": "프로그래밍 동아리",
      "role": "회장",
      "award": "우수상"
    }
  ]
}
```

## 최소한의 필수 데이터
```json
{
  "nickname": "김개발",
  "final_edu": "고등학교",
  "final_status": "졸업",
  "desired_job": "경영_사무",
}
```

## 모든 필드가 채워진 완전한 데이터
```json
{
  "nickname": "풀스펙유저",
  "final_edu": "대학원",
  "final_status": "졸업",
  "desired_job": "인터넷_IT",
  "universities": [
    {
      "school_name": "카이스트",
      "degree": "석사",
      "major": "인공지능학과",
      "gpa": 4.3,
      "gpa_max": 4.5
    },
    {
      "school_name": "서울대학교",
      "degree": "학사",
      "major": "컴퓨터공학과",
      "gpa": 3.9,
      "gpa_max": 4.5
    }
  ],
  "careers": [
    {
      "company": "삼성전자",
      "role": "정규직",
      "work_month": 36
    },
    {
      "company": "구글코리아",
      "role": "인턴",
      "work_month": 6
    }
  ],
  "certificates": [
    "정보처리기사",
    "SQLD",
    "AWS Solution Architect"
  ],
  "languages": [
    {
      "test": "TOEIC_ENGLISH",
      "score_or_grade": "990"
    },
    {
      "test": "OPIC_ENGLISH",
      "score_or_grade": "IH"
    }
  ],
  "activities": [
    {
      "name": "AI 경진대회",
      "role": "팀장",
      "award": "1등"
    },
    {
      "name": "오픈소스 기여",
      "role": "메인테이너",
      "award": ""
    },
    {
      "name": "대학 동아리",
      "role": "회장",
      "award": "우수상"
    }
  ]
}
```

## 긴 경력 기간 데이터
```json
{
  "nickname": "장기경력유저",
  "final_edu": "대학교",
  "final_status": "졸업",
  "desired_job": "인터넷_IT",
  "careers": [
    {
      "company": "IBM",
      "role": "정규직",
      "work_month": 120
    }
  ]
}
```

## 매우 많은 자격증 데이터
```json
{
  "nickname": "자격증왕",
  "final_edu": "대학교",
  "final_status": "졸업", 
  "desired_job": "인터넷_IT",
  "certificates": [
    "자격증1", "자격증2", "자격증3", "자격증4", "자격증5",
    "자격증6", "자격증7", "자격증8", "자격증9", "자격증10",
    "자격증11", "자격증12", "자격증13", "자격증14", "자격증15",
    "자격증16", "자격증17", "자격증18", "자격증19", "자격증20"
  ]
}
```

## 에러 처리 능력 데이터
```json
{
  "nickname": "자격증왕",
  "final_edu": "대학교",
  "final_status": "졸업", 
  "desired_job": "원하는 직종",
}
```