<html><head></head><body><h1>Backend Wiki - ERD 설계</h1>
<p>링크: <a href="https://www.erdcloud.com/d/4xxcrLbDnLu4ZyEoJ">ERD Cloud</a></p>
<h2>개요</h2>
<p>이 문서는 개발자 커뮤니티 플랫폼의 데이터베이스 설계에 대한 설명입니다. ERD를 통해 각 테이블의 관계와 구조를 정의하고, 테이블별 상세 정의 및 설계 근거를 제공합니다.</p>
<h2>ERD 다이어그램 설계 근거</h2>
<h3>1. 기본 설계 원칙</h3>
<ol>
<li>id 식별자의 경우, BIGINT UNSIGNED로 통일하였습니다.</li>
</ol>
<p>-&gt; 음수가 나올 수 없기 때문, INT로 선언시 31억을 넘어가면 컬럼 속성을 바꾸어 주어야하기 때문입니다.</p>
<p>-&gt; 사유: 31억이 넘어간 타 회사의 사례가 있습니다. (출처 : 김영한 CTO)</p>
<ol start="2">
<li>
<p>생성일, 수정일
-&gt; DEFAULT 값을 넣어주었습니다.
어플리케이션 단에서 자동으로 넣어 줄 수 있지만 데이터베이스 계층에서도 반영하였습니다.</p>
</li>
<li>
<p>삭제일
-&gt; 예외적으로 소프트 딜리트의 경우 null을 허용하였습니다.</p>
</li>
</ol>
<h2>테이블 정의서</h2>
<h3>1. user 테이블</h3>
<p><strong>설명</strong>: 사용자 정보를 저장하는 기본 테이블입니다.</p>

컬럼명 | 데이터 타입 | 제약조건 | 설명
-- | -- | -- | --
id | BIGINT UNSIGNED | PK, NOT NULL | 사용자 고유 식별자
kakao_id | VARCHAR(255) | NULL | 카카오 로그인 연동 ID
user_profile_url | TEXT | NOT NULL | 프로필 이미지 URL
nickname | VARCHAR(50) | NOT NULL, UNIQUE | 사용자 닉네임
role | VARCHAR(50) | NOT NULL, ROLE_USER | 사용자 권한
create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 계정 생성 시간
update_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 계정 정보 수정 시간
delete_at | DATETIME | NULL | 계정 삭제 시간


<p><strong>설계 근거</strong>:
자격증을 여러개 입력할 수 있으므로 일대다관계입니다.</p>
<p>활동명 최대 20자, 역할 최대 15자, 수상내역 최대 20자 입력 가능합니다.</p>
<p>확장성을 위해 VARCHAR(50)으로 설정하였습니다.</p>
<p>수상내역은 선택이라 null을 허용하였습니다.</p>
<h2>설계 근거 및 향후 확장성</h2>
<ol>
<li>
<p>유저가 제출한 스펙 별로 점수를 확인할 수 있도록 확장할 계획입니다. 따라서 일대다 관계로 매핑하였습니다.</p>
</li>
<li>
<p><strong>VARCHAR 사용</strong></p>
<ul>
<li>서비스내에서 부여되는 최대 글자 제한 보다 많이 허용하였습니다.</li>
<li>VARCHAR(255)를 많이 사용한 이유: VARCHAR(255)까지는 mysql에서 메모리를 1바이트 사용합니다.</li>
</ul>
</li>
</ol>
<h3>소프트 삭제(Soft Delete) 패턴 적용</h3>
<p>대부분의 테이블에 <code>delete_at</code> 필드를 추가하여 소프트 삭제 방식을 적용했습니다. 이는 데이터 복구 가능성을 유지하고, 삭제된 데이터와 관련된 분석이나 감사가 필요할 때 유용합니다.</p>
<h3>타임스탬프 필드 표준화</h3>
<p>모든 주요 테이블에 <code>create_at</code>, <code>update_at</code> 필드를 일관되게 적용했습니다. 이를 통해 데이터 변경 이력을 추적하고, 최신성을 판단할 수 있습니다.</p>
<h3>유연한 알림 시스템</h3>
<p><code>notification</code> 테이블은 다양한 이벤트 유형(채팅, 댓글 등)에 대한 알림을 통합적으로 관리할 수 있도록 설계되었습니다.</p>
<p>이 데이터베이스 설계는 개발자 커뮤니티 플랫폼의 기본 요구사항을 충족하면서도, 향후 서비스 확장과 기능 추가에 유연하게 대응할 수 있도록 구성되었습니다.</p>

## 개요
이 문서는 개발자 커뮤니티 플랫폼의 데이터베이스 설계에 대한 설명입니다. ERD를 통해 각 테이블의 관계와 구조를 정의하고, 테이블별 상세 정의 및 설계 근거를 제공합니다.

## ERD 다이어그램 설계 근거

### 1. 기본 설계 원칙
1. id 식별자의 경우, BIGINT UNSIGNED로 통일하였습니다.

-> 음수가 나올 수 없기 때문, INT로 선언시 31억을 넘어가면 컬럼 속성을 바꾸어 주어야하기 때문입니다.

-> 사유: 31억이 넘어간 타 회사의 사례가 있습니다. (출처 : 김영한 CTO)

2. 생성일, 수정일
-> DEFAULT 값을 넣어주었습니다.
어플리케이션 단에서 자동으로 넣어 줄 수 있지만 데이터베이스 계층에서도 반영하였습니다.

3. 삭제일
-> 예외적으로 소프트 딜리트의 경우 null을 허용하였습니다.

## 테이블 정의서

### 1. user 테이블
**설명**: 사용자 정보를 저장하는 기본 테이블입니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 사용자 고유 식별자 |
| kakao_id | VARCHAR(255) | NULL | 카카오 로그인 연동 ID |
| user_profile_url | TEXT | NOT NULL | 프로필 이미지 URL |
| nickname | VARCHAR(50) | NOT NULL, UNIQUE | 사용자 닉네임 |
| role | VARCHAR(50) | NOT NULL, ROLE_USER | 사용자 권한 |
| create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 계정 생성 시간 |
| update_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 계정 정보 수정 시간 |
| delete_at | DATETIME | NULL | 계정 삭제 시간 |

**설계 근거**:
유저 프로필 url은 S3에 담게 됩니다.

프로필 이미지는 s3의 url값을 넣을 생각입니다. s3의 경우 url의 길이에 명시적인 제한이 없었습니다.

CloudFront는 최대 8,192바이트까지 가능하다는 것을 알아냈습니다. 

따라서 url이 엄청 길어 질 수 있을거라 추론하였습니다. 충분하도록 TEXT로 정의하였습니다.

닉네임은 11자, 권한은 10자 까지 입력 가능합니다. 하지만 확장성을 위해 VARCHAR(50)으로 정의하였습니다.

### 2. chatting_room 테이블
**설명**: 유저 간의 채팅방 정보를 관리합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 채팅방 고유 식별자 |
| user1_id | BIGINT UNSIGNED | FK, NOT NULL | 첫 번째 사용자 ID |
| user2_id | BIGINT UNSIGNED | FK, NOT NULL | 두 번째 사용자 ID |
| create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 생성 시간 |
| delete_at | DATETIME | NULL | 삭제 시간 |

**설계 근거**:
일반적인 다대다 관계입니다.
채팅방에 참여하는 유저들을 연결합니다.

### 3. chatting 테이블
**설명**: 실제 채팅 메시지 내용을 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 메시지 고유 식별자 |
| sender_id | BIGINT UNSIGNED | FK, NOT NULL | 발신자 ID |
| receiver_id | BIGINT UNSIGNED | FK, NOT NULL | 수신자 ID |
| chatting_room_id | BIGINT UNSIGNED | FK, NOT NULL | 채팅방 ID |
| content | VARCHAR(255) | NOT NULL | 메시지 내용 |
| create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 생성 시간 |
| update_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 수정 시간 |
| delete_at | DATETIME | NULL | 삭제 시간 |

**설계 근거**:
- content VARCHAR(255)
-> 기능정의서 상 채팅 최대 100자 까지 입력가능, 향후 확장성을 위해 VARCHAR(255)로 선언하였습니다.

### 4. notification 테이블
**설명**: 사용자에게 전송되는 알림 정보를 관리합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 알림 고유 식별자 |
| user_id | BIGINT UNSIGNED | FK, NOT NULL | 수신자 ID |
| chatting_id | BIGINT UNSIGNED | FK, NULL | 관련 채팅 ID (있는 경우) |
| comment_id | BIGINT UNSIGNED | FK, NULL | 관련 댓글 ID (있는 경우) |

**설계 근거**:
유저 -> 알림 받을 사용자
채팅, 댓글 -> 알림 내용

isread 반영을 하지 않은 이유
-> 읽으면 데이터베이스 상에서 바로 삭제합니다.
-> 후에 삭제된 알림을 추적할 이유가 없기 때문입니다.
-> 따라서 데이터 베이스 공간을 절약하기 위해 삭제합니다.

채팅 알림이면 댓글 null,  채팅 {id값}입니다.
댓글 알림이면 댓글 {id값}, 채팅 null입니다.

테이블을 분리하여 null을 없앨 수 있지만
채팅 알림, 댓글 알림 테이블로 분리하여 2개의 테이블로 알림을 분리하는 것보다
알림 테이블을 하나로 통일하여 관리 포인트를 줄이도록 하였습니다.

### 5. education 테이블
**설명**: 사용자의 학력을 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 스펙 |
| institute | VARCHAR(20) | NOT NULL | 최종학력_기관 |
| status | VARCHAR(20) | NOT NULL | 최종학력_상태 |
| analysis_score | DOUBLE | NOT NULL | 분석 점수 |

**설계 근거**:
학력에 대한 테이블입니다.

최종기관, 최종상태는 최대 7글자, 2글자입니다.
확장성을 위해 VARCHAR(20)으로 설정하였습니다.

### 6. education_detail 테이블
**설명**: 세부 학력 관련 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 세부 학력 정보 고유 식별자 |
| education_id | BIGINT UNSIGNED | FK, NOT NULL | 학력 ID |
| school_name | VARCHAR(50) | NULL | 학교명 |
| degree | VARCHAR(20) | NOT NULL | 학위 |
| major | VARCHAR(20) | NOT NULL | 전공 |
| gpa | DOUBLE | NOT NULL | 학점 |
| max_gpa | DOUBLE | NOT NULL | 학점 만점 기준 |

**설계 근거**:
학력에 종속되는 테이블입니다.

세부학력을 여러개 입력할 수 있으므로 일대다 관계입니다.

학교명의 최대길이는 30자입니다.

학위의 최대길이는 4자입니다.

전공의 최대길이는 20자입니다.

확장성을 위해 각각 50,20,50으로 설정하였습니다.

### 7. work_experience 테이블
**설명**: 사용자의 직무 경험 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 직무 경험 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 스펙 ID |
| company_name | VARCHAR(50) | NOT NULL | 회사명 |
| position | VARCHAR(20) | NOT NULL | 직위 |
| work_month | SMALLINT UNSIGNED | NOT NULL | 직무 개월 수 |
| analysis_score | DOUBLE | NOT NULL | 분석 점수 |

**설계 근거**:
직무경험을 여러개 입력할 수 있으므로 일대다 관계입니다.

회사명은 최대 20자 입력 가능합니다.
직책은 최대 3자 입력가능합니다.
확장성을 위해 50,20자로 설정하였습니다.

직무개월수는 0~999까지 입력가능합니다.
따라서 SMALLINT로 선언하고
음수는 입력받지 않기때문에 UNSIGNED을 부여하였습니다.

### 8. spec 테이블
**설명**: 사용자의 역량 정보를 종합적으로 관리합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 스펙 고유 식별자 |
| user_id | BIGINT UNSIGNED | FK, NOT NULL | 사용자 ID |
| work_position | VARCHAR(50) | NOT NULL | 지원 분야 |
| is_open_spec | TINYINT UNSIGNED | NOT NULL, 1 | 스펙 공개 여부 |
| create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 생성 시간 |
| analysis_score | DOUBLE | NOT NULL | 분석 점수 |

**설계 근거**:
사용자는 여러가지 스펙을 가질 수 있기 때문에 일대다 테이블입니다. (후에 여러가지 스펙을 가지도록 확장 예정)

지원분야는 최대 7개의 글자를 입력받을 수 있습니다.

확장성을 위해 VARCHAR(50)으로 설정하였습니다.

### 9. english_skill 테이블
**설명**: 사용자의 영어 능력 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 어학 능력 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 스펙 ID |
| exam_name | VARCHAR(100) | NOT NULL | 시험명 |
| score | VARCHAR(50) | NOT NULL | 점수/등급 |
| analysis_score | DOUBLE | NOT NULL | 분석 점수 |

**설계 근거**:
어학 능력을 여러개 입력할 수 있으므로 일대다 관계 입니다.

1. 시험명은 최대 10자 까지 입력가능합니다.
어학명의 경우 예외로 늘어날 경우를 고려하여 VARCHAR(100)으로 설정하였습니다.

2. 점수 등급은 최대 10자 까지 입력가능합니다.
확장성을 고려하여 VARCHAR(50)으로 설정하였습니다.

### 10. certification 테이블
**설명**: 사용자의 자격증 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 자격증 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 스펙 ID |
| certification_name | VARCHAR(255) | NOT NULL | 자격증 명 |
| analysis_score | DOUBLE | NOT NULL | 분석 점수 |

**설계 근거**:
자격증을 여러개 입력할 수 있으므로 일대다 관계입니다.

자격증은 50자 까지 입력 가능합니다.

확장성을 위해 VARCHAR(255)로 설정하였습니다.

### 11. comment 테이블
**설명**: 스펙에 대한 댓글 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 댓글 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 연결된 스펙 ID |
| parent_comment_id | BIGINT UNSIGNED | FK, NULL | 부모 댓글 ID |
| content | VARCHAR(255) | NOT NULL | 댓글 내용 |
| create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 작성 시간 |
| update_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 수정 시간 |
| delete_at | DATETIME | NULL | 삭제 시간 |

**설계 근거**:
1. 스펙마다 댓글을 달수 있습니다.

2. 대댓글이 있어 일대다 관계로 매핑하였습니다.

3. 댓글 내용은 최대 100자 까지 입력 가능합니다.

확장성을 위해 VARCHAR(255)로 설정하였습니다.

### 12. bookmark 테이블
**설명**: 사용자가 즐겨찾기한 콘텐츠 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 즐겨찾기 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 즐겨찾기된 스펙 ID |
| user_id | BIGINT UNSIGNED | FK, NOT NULL | 사용자 ID |
| create_at | DATETIME | NOT NULL, CURRENT_TIMESTAMP | 생성 시간 |

**설계 근거**:
유저는 보고 싶은 스펙을 즐겨찾기 할 수있습니다.

일반적인 다대다 관계 중간 매핑 테이블 입니다.
(일대다 다대일)

### 13. portfolio 테이블
**설명**: 사용자의 포트폴리오 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 포트폴리오 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 스펙 ID |
| file_url | TEXT | NOT NULL | 포트폴리오 파일 URL |
| origin_name | VARCHAR(255) | NOT NULL | 원본 파일명 |

**설계 근거**:
포트폴리오는 하나만 입력 가능하므로 일대일 관계입니다.

일대일 관계이기 때문에 스펙 테이블에 합칠 수 있지만
그렇게 되면 포트폴리오의 경우 사용자가 넣지 않을 수 있기 때문에 null이 필연적입니다.

따라서 테이블을 분리하였습니다.

스펙테이블에 넣는 것도 가능하지만 null관련 필드가 두개가 들어가는 문제점이 있습니다.

또한 null이 들어가는 그 두 필드는 관련성이 있는 필드이므로 분리하였습니다.

### 14. activity_networking 테이블
**설명**: 사용자의 활동/네트워킹 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|------------|---------|------|
| id | BIGINT UNSIGNED | PK, NOT NULL | 활동/네트워킹 고유 식별자 |
| spec_id | BIGINT UNSIGNED | FK, NOT NULL | 사양 ID |
| activity_name | VARCHAR(50) | NOT NULL | 활동명 |
| position | VARCHAR(50) | NOT NULL | 역할 |
| analysis_score | DOUBLE | NOT NULL | 분석 점수 |
| award | VARCHAR(50) | NULL | 수상 내역 |

**설계 근거**:
자격증을 여러개 입력할 수 있으므로 일대다관계입니다.

활동명 최대 20자, 역할 최대 15자, 수상내역 최대 20자 입력 가능합니다.

확장성을 위해 VARCHAR(50)으로 설정하였습니다.

수상내역은 선택이라 null을 허용하였습니다.

## 설계 근거 및 향후 확장성

1. 유저가 제출한 스펙 별로 점수를 확인할 수 있도록 확장할 계획입니다. 따라서 일대다 관계로 매핑하였습니다.

2. **VARCHAR 사용**
   - 서비스내에서 부여되는 최대 글자 제한 보다 많이 허용하였습니다.
   - VARCHAR(255)를 많이 사용한 이유: VARCHAR(255)까지는 mysql에서 메모리를 1바이트 사용합니다.

### 소프트 삭제(Soft Delete) 패턴 적용
대부분의 테이블에 `delete_at` 필드를 추가하여 소프트 삭제 방식을 적용했습니다. 이는 데이터 복구 가능성을 유지하고, 삭제된 데이터와 관련된 분석이나 감사가 필요할 때 유용합니다.

### 타임스탬프 필드 표준화
모든 주요 테이블에 `create_at`, `update_at` 필드를 일관되게 적용했습니다. 이를 통해 데이터 변경 이력을 추적하고, 최신성을 판단할 수 있습니다.

### 유연한 알림 시스템
`notification` 테이블은 다양한 이벤트 유형(채팅, 댓글 등)에 대한 알림을 통합적으로 관리할 수 있도록 설계되었습니다.

이 데이터베이스 설계는 개발자 커뮤니티 플랫폼의 기본 요구사항을 충족하면서도, 향후 서비스 확장과 기능 추가에 유연하게 대응할 수 있도록 구성되었습니다.


### 채팅방 삭제에 대한 고찰

유저A, 유저B가 있을 경우, 유저 A가 채팅방을 삭제한다.

채팅방 자체가 삭제되는 것이 아닌 유저 A 인터페이스에서만 보여주지 않는다.

![image](https://github.com/user-attachments/assets/ee7c52da-c41b-4d26-a10d-1e731baa51e7)


수정 전 채팅방 erd다. 어떤 유저가 삭제를 했는지 알수가 없다.

채팅방 자체를 삭제하는 방법 밖에 존재하지 않아 위의 요구사항을 만족할 수 없다.

해결 방안으로는 두가지를 떠올렸다.

1. 채팅참여 관련 테이블 추가
2. 유저 마다 삭제 관련 필드 추가

채팅 참여 관련 테이블을 추가하게 된다면 다대다 매핑을 추가하게 되는 것과 마찬가지다.

테이블 관계가 복잡해 지는 문제를 낳는다.

물론 채팅방에 여러 유저가 들어간다면 이렇게 해결을 해야하지만 우리의 서비스는 1:1 채팅만 지원한다.

또한 다대다 채팅방의 경우 서비스 특성상 확장 가능성이 존재하지 않는다.

스펙이 궁금하면 그 사람에게 쪽지를 보내는 서비스이기 때문이다.

따라서 유저 마다 삭제 관련 필드를 추가하는 방법을 선택했다.

1:1 채팅이기 때문에 삭제 관련 필드 하나만 추가하면 되기 때문이다.

![image](https://github.com/user-attachments/assets/de37bb6c-bfad-45c0-aed3-c8f6e12a0604)


<정리>

단점: NULL 값 허용하는 필드가 하나 추가, 삭제일 관련 필드가 2개

→ 일대일 채팅만 지원하므로 많은 필드가 생성되지 않음

장점: 테이블을 추가하지 않으므로 erd가 단순해짐 조인도 발생하지 않음.

일대일 채팅 외 서비스 확장 가능성이 없으므로 삭제 관련 필드로 해결

## ERD 다이어그램

![ERD v3](https://github.com/user-attachments/assets/c1b37ce5-9605-4bda-b3db-91588c4cfbee)

### v2
![v2](https://github.com/user-attachments/assets/7819bd6c-96fa-43cd-b425-a0ee44afbff4)

### v1
![v1](https://github.com/user-attachments/assets/a899d543-db95-4132-a6f0-acf67d861d51)