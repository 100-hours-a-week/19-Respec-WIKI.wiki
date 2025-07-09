## 입력 1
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
    "desired_job": "마케팅_광고_홍보",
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
{
  "nickname": "박마케팅",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학원 경력을 강조하고 있으며, 롯데와 스타트업에서의 실무経験 또한 인정받았습니다.",
      "v3_assessment": "숫자, \"assessment\": 핵심평가내용",
      "length_diff": 22
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "박마케팅",
      "totalScore": 82.83463404964974,
      "academicScore": 100,
      "workExperienceScore": 0,
      "certificationScore": 44.00000000000001,
      "languageProficiencyScore": 94.92929292929293,
      "extracurricularScore": 89.41704756720445,
      "assessment": "대학원 경력을 강조하고 있으며, 롯데와 스타트업에서의 실무経験 또한 인정받았습니다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "박마케팅",
      "totalScore": 82.83463404964974,
      "academicScore": 100,
      "workExperienceScore": 0,
      "certificationScore": 44.00000000000001,
      "languageProficiencyScore": 94.92929292929293,
      "extracurricularScore": 89.41704756720445,
      "assessment": "숫자, \"assessment\": 핵심평가내용",
      "model_version": "v3"
    }
  }
}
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
{
  "nickname": "정금융",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "고려대학교 경제학과와 금융공학과에서 합류하여 전공에 맞게 교육받았으며, 이를 통해 다양한 금융분야의 지식 및 실력을 갖추었습니다.",
      "v3_assessment": "전문분야 자격증 보유로 금융 전문성을 입증. 풍险관리와 투자분석 실습경험이 필요",
      "length_diff": 28
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "정금융",
      "totalScore": 93.82603105591868,
      "academicScore": 98.00000000000001,
      "workExperienceScore": 82,
      "certificationScore": 100,
      "languageProficiencyScore": 100,
      "extracurricularScore": 46.71485601373232,
      "assessment": "고려대학교 경제학과와 금융공학과에서 합류하여 전공에 맞게 교육받았으며, 이를 통해 다양한 금융분야의 지식 및 실력을 갖추었습니다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "정금융",
      "totalScore": 93.82603105591868,
      "academicScore": 98.00000000000001,
      "workExperienceScore": 82,
      "certificationScore": 100,
      "languageProficiencyScore": 100,
      "extracurricularScore": 46.71485601373232,
      "assessment": "전문분야 자격증 보유로 금융 전문성을 입증. 풍险관리와 투자분석 실습경험이 필요",
      "model_version": "v3"
    }
  }
}
```

## 입력 4
```json
{
    "nickname": "강영업",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "영업_고객상담",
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
  }
```
## 결과 4
``` json
{
  "nickname": "강영업",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학원 과정에서 국제 무역에 대한 깊은 이해와 높은 합격률을 보여주는 학점을 갖추었습니다.",
      "v3_assessment": "국제무역 전공+텔레마케팅관리사 자격증으로 상담기술 보완. 영업실적 데이터 분석과 협상 스킬 개발 필요.",
      "length_diff": 7
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "강영업",
      "totalScore": 90.15801585083182,
      "academicScore": 80.00000000000001,
      "workExperienceScore": 82,
      "certificationScore": 100,
      "languageProficiencyScore": 82.32323232323232,
      "extracurricularScore": 76.0953100234697,
      "assessment": "대학원 과정에서 국제 무역에 대한 깊은 이해와 높은 합격률을 보여주는 학점을 갖추었습니다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "강영업",
      "totalScore": 90.15801585083182,
      "academicScore": 80.00000000000001,
      "workExperienceScore": 82,
      "certificationScore": 100,
      "languageProficiencyScore": 82.32323232323232,
      "extracurricularScore": 76.0953100234697,
      "assessment": "국제무역 전공+텔레마케팅관리사 자격증으로 상담기술 보완. 영업실적 데이터 분석과 협상 스킬 개발 필요.",
      "model_version": "v3"
    }
  }
}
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
{
  "nickname": "윤건설",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학원 과정에서 훌륭한 성적으로 왔으며, 특히 건설공학에 대한 깊은 이해와 다양한 전문적인 지식을 갖추고 있다.",
      "v3_assessment": "전문분야 전공과 자격증 보유로 기초역량 확보. 건설안전관리와 CAD 등 설계툴 활용능력 개발 필요.",
      "length_diff": 7
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "윤건설",
      "totalScore": 89.66048159883142,
      "academicScore": 85,
      "workExperienceScore": 100,
      "certificationScore": 95,
      "languageProficiencyScore": 72.72727272727273,
      "extracurricularScore": 56.82745308311857,
      "assessment": "대학원 과정에서 훌륭한 성적으로 왔으며, 특히 건설공학에 대한 깊은 이해와 다양한 전문적인 지식을 갖추고 있다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "윤건설",
      "totalScore": 89.66048159883142,
      "academicScore": 85,
      "workExperienceScore": 100,
      "certificationScore": 95,
      "languageProficiencyScore": 72.72727272727273,
      "extracurricularScore": 56.82745308311857,
      "assessment": "전문분야 전공과 자격증 보유로 기초역량 확보. 건설안전관리와 CAD 등 설계툴 활용능력 개발 필요.",
      "model_version": "v3"
    }
  }
}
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
  }
```
## 결과 6
``` json
{
  "nickname": "조미디어",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학원 재학중인 미디어 전공자가 SBS 인턴 경험 및 방송통신기사를 취득하였습니다.",
      "v3_assessment": "전문분야 지식 보유와 포트폴리오 강화 필요. 영상편집 툴 활용능력과 콘텐츠 기획 경험 개발 권장",
      "length_diff": 7
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "조미디어",
      "totalScore": 81.94551798582921,
      "academicScore": 83,
      "workExperienceScore": 0,
      "certificationScore": 62.4,
      "languageProficiencyScore": 89.88888888888889,
      "extracurricularScore": 95.11086064626878,
      "assessment": "대학원 재학중인 미디어 전공자가 SBS 인턴 경험 및 방송통신기사를 취득하였습니다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "조미디어",
      "totalScore": 81.94551798582921,
      "academicScore": 83,
      "workExperienceScore": 0,
      "certificationScore": 62.4,
      "languageProficiencyScore": 89.88888888888889,
      "extracurricularScore": 95.11086064626878,
      "assessment": "전문분야 지식 보유와 포트폴리오 강화 필요. 영상편집 툴 활용능력과 콘텐츠 기획 경험 개발 권장",
      "model_version": "v3"
    }
  }
}
```

## 입력 7
```json
{
    "nickname": "한연구",
    "final_edu": "대학원",
    "final_status": "재학",
    "desired_job": "연구개발_설계",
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
  }
```
## 결과 7
``` json
{
  "nickname": "한연구",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학원 재학 중이며, 전공과 관련된 학점을 모두 받았습니다. 또한, 삼성전자에서 인턴을 맡고 있었습니다.",
      "v3_assessment": "전문분야 지식 보유와 최신 연구방법론 적용 가능. 포트폴리오 제작과 실제 프로젝트 경험 확보 필요.",
      "length_diff": 3
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "한연구",
      "totalScore": 87.5881051602199,
      "academicScore": 84.00000000000001,
      "workExperienceScore": 57.99999999999999,
      "certificationScore": 60,
      "languageProficiencyScore": 100,
      "extracurricularScore": 86.80117244860398,
      "assessment": "대학원 재학 중이며, 전공과 관련된 학점을 모두 받았습니다. 또한, 삼성전자에서 인턴을 맡고 있었습니다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "한연구",
      "totalScore": 87.5881051602199,
      "academicScore": 84.00000000000001,
      "workExperienceScore": 57.99999999999999,
      "certificationScore": 60,
      "languageProficiencyScore": 100,
      "extracurricularScore": 86.80117244860398,
      "assessment": "전문분야 지식 보유와 최신 연구방법론 적용 가능. 포트폴리오 제작과 실제 프로젝트 경험 확보 필요.",
      "model_version": "v3"
    }
  }
}
```

## 입력 8
```json
{
    "nickname": "신사무",
    "final_edu": "대학교",
    "final_status": "졸업",
    "desired_job": "경영_사무",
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
{
  "nickname": "신사무",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "숫자, \"assessment\": 핵심평가내용",
      "v3_assessment": "전문분야 자격증 보유와 기획력 입증. 데이터 분석 실습과 프로젝트 관리 경험 보완 필요.",
      "length_diff": 25
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "신사무",
      "totalScore": 82.43019408582359,
      "academicScore": 96,
      "workExperienceScore": 0,
      "certificationScore": 100,
      "languageProficiencyScore": 78.78787878787878,
      "extracurricularScore": 53.51406207035714,
      "assessment": "숫자, \"assessment\": 핵심평가내용",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "신사무",
      "totalScore": 82.43019408582359,
      "academicScore": 96,
      "workExperienceScore": 0,
      "certificationScore": 100,
      "languageProficiencyScore": 78.78787878787878,
      "extracurricularScore": 53.51406207035714,
      "assessment": "전문분야 자격증 보유와 기획력 입증. 데이터 분석 실습과 프로젝트 관리 경험 보완 필요.",
      "model_version": "v3"
    }
  }
}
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
{
  "nickname": "최디자인",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "대학에서 시각디자인과에 입학하여 전공을 유지하고 있으며, 실무 경험 또한 다양합니다.",
      "v3_assessment": "특허와 실무경험이 우수하며, 전공분야 특화된 역량 보완 필요",
      "length_diff": 14
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "최디자인",
      "totalScore": 76.1690021826115,
      "academicScore": 74,
      "workExperienceScore": 0,
      "certificationScore": 100,
      "languageProficiencyScore": 65.65656565656566,
      "extracurricularScore": 56.688970779699574,
      "assessment": "대학에서 시각디자인과에 입학하여 전공을 유지하고 있으며, 실무 경험 또한 다양합니다.",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "최디자인",
      "totalScore": 76.1690021826115,
      "academicScore": 74,
      "workExperienceScore": 0,
      "certificationScore": 100,
      "languageProficiencyScore": 65.65656565656566,
      "extracurricularScore": 56.688970779699574,
      "assessment": "특허와 실무경험이 우수하며, 전공분야 특화된 역량 보완 필요",
      "model_version": "v3"
    }
  }
}
```

## 입력 10
```json
{
    "nickname": "이신입",
    "final_edu": "고등학교",
    "final_status": "졸업",
    "desired_job": "생산_제조",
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
{
  "nickname": "이신입",
  "comparison_summary": {
    "total_score_diff": 0,
    "academic_score_diff": 0,
    "assessment_comparison": {
      "v1_assessment": "",
      "v3_assessment": "품질관리와설계기술 보유. 생산자동화 프로젝트 경험과 데이터분석 실무 활용도 개선 필요.",
      "length_diff": 48
    }
  },
  "detailed_results": {
    "v1": {
      "nickname": "이신입",
      "totalScore": 66.16733890071686,
      "academicScore": 0,
      "workExperienceScore": 0,
      "certificationScore": 94,
      "languageProficiencyScore": 0,
      "extracurricularScore": 49.11559267144573,
      "assessment": "",
      "model_version": "v1"
    },
    "v3": {
      "nickname": "이신입",
      "totalScore": 66.16733890071686,
      "academicScore": 0,
      "workExperienceScore": 0,
      "certificationScore": 94,
      "languageProficiencyScore": 0,
      "extracurricularScore": 49.11559267144573,
      "assessment": "품질관리와설계기술 보유. 생산자동화 프로젝트 경험과 데이터분석 실무 활용도 개선 필요.",
      "model_version": "v3"
    }
  }
}
```