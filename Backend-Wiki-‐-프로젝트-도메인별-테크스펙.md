### Kylie Part

<details>
<summary>사용자 도메인</summary>

## 1. 배경
- 목표

  사용자 프로필 및 계정 관리 시스템을 구축해 안정적인 사용자 경험을 제공한다.

- 문제 정의

  자신의 스펙이 모두에게 공개되는 것에 부담을 느끼는 사용자도 있을 수 있기 때문에 스펙 공개/비공개 설정 기능이 필요하다.

- 가설

  간편한 카카오 소셜 로그인, 유연한 프로필 설정, 스펙 공개/비공개 설정을 통해 사용자의 서비스 접근을 용이하게 하고 참여도를 높일 수 있을 것이다.

<br/>

## 2. 목표가 아닌 것
- 다중 소셜 로그인 지원
- 이메일/비밀번호 활용한 일반 로그인 지원

<br/>

## 3. 설계 및 기술 자료
## 3-1. ERD / DDL
- ERD

  `user` : 로그인한 사용자 정보 (닉네임, 프로필이미지url, 생성일, 수정일 등)

- DDL

<br/>

## 3-2. API 명세
### 회원가입 API
- `POST /api/users`
- **쿼리파라미터**: `kakaoAccessToken`
- **권한**: 인증 필요 없음. 모든 사용자 접근 가능
- **요청 헤더**: -
- **요청 바디**: 닉네임(필수), 프로필이미지(선택)
- **요청 처리 로직**
    - 닉네임 유효성 검증 (nickname 존재 여부, 길이 제한, 조건 제한)
    - 닉네임 중복 확인 (index 활용)
    - 프로필 이미지 처리 (이미지 파일 형식 및 크기에 대한 유효성 검증, AWS S3 업로드 및 URL 생성, 이미지 미업로드 시 기본 이미지 URL 할당)
    - `user` 테이블에 신규 사용자 정보 저장
    - 기본값 설정: role=`”ROLE_USER”`, status=`”ACTIVE”`, is_open_spec=`1`
    - 회원가입 시 시간으로 create_at, update_at 설정
    - 회원가입 시 user_id, password 자동 생성
    - JWT 토큰 생성 및 만료 시간 설정
- **응답 처리**
    - 회원가입 성공 시 access 토큰, refresh 토큰 및 사용자 기본 정보 반환
    - 유효하지 않은 입력 데이터 - `400 Bad Request`
    - 인증 실패 - `401 Unauthorized`
    - 중복된 닉네임 - `409 Conflict`
    - 서버 오류 - `500 Internal Server Error`

### 내 정보 수정 API
- `PATCH /api/users/me`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: 닉네임, 프로필이미지
- **요청 처리 로직**
    - JWT 토큰으로 사용자 인증
    - 닉네임 유효성 검증 (nickname 존재 여부, 길이 제한, 조건 제한)
    - 닉네임 중복 확인 (index 활용)
    - 프로필 이미지 변경 요청 처리 (기존 이미지 파일 삭제, 새 이미지 유효성 검증 및 S3 업로드)
    - 변경된 데이터로 `user` 테이블 업데이트 및 update_at 갱신
- **응답 처리**
    - 업데이트 성공 시 변경된 사용자 정보 반환
    - 유효하지 않은 입력 데이터 - `400 Bad Request`
    - 인증 실패 - `401 Unauthorized`
    - 중복된 닉네임 - `409 Conflict`
    - 서버 오류 - `500 Internal Server Error`

### 사용자 기본정보 조회 API
- `GET /api/users/{userId}`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자 or 공개 설정된 타사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: -
- **요청 처리 로직**
    - JWT 토큰으로 요청한 사용자 인증 정보 확인
    - 대상 사용자 정보 조회 (`user` 테이블에서 id 일치하는 레코드 조회)
    - 자신의 정보 조회인 경우, 모든 정보 접근 가능
    - 타인의 정보 조회인 경우, is_open_spec = `1`일 때만 모든 정보 접근 가능
- **응답 처리**
    - 조회 성공 시 사용자 기본 정보 반환
    - 인증 실패 - `401 Unauthorized`
    - 비공개 프로필 접근 - `403 Forbidden`
    - 존재하지 않는 사용자 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

<br/>

## 3-3. 기술 스택
- Backend: Java / Spring Boot
- Database: MySQL
- Authentication: JWT, OAuth 2.0 (Kakao)
- File Storage: AWS S3

<br/>

## 4. 이외 고려사항
- 보안
    - JWT 토큰은 적절한 만료 시간을 설정하여 보안 위험을 줄인다.
    - 프로필 이미지 URL에 무작위 식별자를 포함하여 무단 접근을 방지한다.
- 성능
    - 닉네임 필드에 index를 적용해 검색 성능을 향상시킨다.
- 데이터 처리
    - 프로필 이미지 업로드 시 적절한 크기 제한 및 형식 검증을 수행한다.
    - 닉네임은 최대 50자로 제한하며 중복 방지를 위한 유효성 검사를 수행한다.

<br/>

## 5. 함께 논의하고 싶은 내용
- 사용자 상태 전환 로직
    - 휴면 계정 전환 기준에 대한 논의 필요
- 프로필 이미지 관리
    - 프로필 이미지 변경 시 이전 이미지 파일 삭제/보관 정책에 대한 논의 필요

<br/>

## 6. 용어 정의
- 수정일 (update_at)
    - 회원정보 수정일 혹은
- 사용자 상태 (status)
    - `ACTIVE`: 활성 계정
    - `SLEEP`: 휴면 계정. 일정 기간 이상 접속하지 않은 것.
    - `WITHDRAWN`: 탈퇴 계정
- 스펙 공개 여부 (is_open_spec)
    - `0`: 비공개
    - `1`: 공개

</details>


<details>
<summary>즐겨찾기 도메인</summary>

## 1. 배경
- **목표**
  
  사용자가 관심 있는 스펙을 즐겨찾기로 등록하고 관리할 수 있는 기능 제공

- **문제 정의**
  
  사용자들이 자주 방문하거나 관심 있는 스펙을 쉽게 찾고 접근할 수 있는 방법 필요

- **가설**
  
  즐겨찾기 기능 도입으로 사용자 경험과 편의성이 향상될 것이다.

<br/>

## 2. 목표가 아닌 것
- 즐겨찾기 항목에 대한 알림 기능

<br/>

## 3. 설계 및 기술 자료
## 3-1. ERD / DDL
- ERD
  
  `bookmark`: 등록된 모든 즐겨찾기 정보 (사용자 id, 스펙 id, 생성일 등)

- DDL

<br/>

## 3-2. API 명세
### 즐겨찾기 등록
- `POST /api/specs/{specId}/bookmarks`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: -
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 현재 로그인한 사용자 id와 스펙 id가 즐겨찾기 테이블에 이미 존재하는지 확인 `findByUserIdAndSpecId`
        
        ✏️ **findBy**는 select 쿼리를 날리고 **existsBy**는 count 쿼리를 날리기 때문에 findBy가 더 빠르다.
        
    - 존재하지 않으면 사용자 id, 스펙 id, 생성일을 즐겨찾기 테이블에 추가 `save`
- **응답 처리**
    - 등록 성공 시 bookmarkId, userId, createdAt 반환
    - 인증 실패 - `401 Unauthorized`
    - 대상 스펙 없음 - `404 Not Found`
    - 이미 즐겨찾기 등록된 스펙 - `409 Conflict`
    - 서버 오류 - `500 Internal Server Error`

### 즐겨찾기 해제
- `DELETE /api/specs/{specId}/bookmarks/{bookmarkId}`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: -
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 현재 로그인한 사용자 id와 스펙 id가 즐겨찾기 테이블에 존재하는지 확인 `findByUserIdAndSpecId`
    - 존재하면 해당 데이터를 즐겨찾기 테이블에서 삭제 `delete`
- **응답 처리**
    - 해제 성공 시 bookmarkId, userId 반환
    - 인증 실패 - `401 Unauthorized`
    - 대상 스펙 없음 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

### 즐겨찾기 목록 조회
- `GET /api/bookmarks`
- **쿼리파라미터**
    - `cursor`: 마지막으로 조회한 bookmark id (첫 페이지 요청 시 생략)
    - `limit`: 한 번에 조회할 항목 수 (기본값: 10)
    
    ✏️ **offset 기반 페이지네이션**은 앞의 데이터를 모두 읽은 후에 다음 데이터를 가져오는 방식이라 **cursor 기반 페이지네이션**과 비교하여 성능 저하가 발생한다.
    
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: -
- **요청 처리 로직**
    - JWT 토큰에서 사용자 추출 및 인증 처리
    - 커서 id 이후의 데이터를 limit 값만큼 조회 + 최신순 정렬
        - `QueryDSL` + `bookmark.createdAt DESC` 정렬
        - 즐겨찾기와 연관된 스펙 및 사용자 정보를 함께 조회 `JOIN fetch`
    - 다음 페이지 유무 확인 및 응답 데이터 구성
- **응답 처리**
    - 조회 성공 시 bookmarks, hasNext, nextCursor 반환
        - `bookmarks`: 즐겨찾기 목록 (bookmarkId, 사용자 정보, 사용자의 스펙 정보)
        - `hasNext`: 다음 페이지 존재 여부
        - `nextCursor`: 다음 페이지 조회를 위한 커서 값
    - 인증 실패 - `401 Unauthorized`
    - 서버 오류 - `500 Internal Server Error`

<br/>

## 3-3. 기술 스택
- Backend: Java / Spring Boot
- Database: MySQL
- Authentication: JWT
- QueryDSL

<br/>

## 4. 이외 고려사항
x

<br/>

## 5. 함께 논의하고 싶은 내용
- 즐겨찾기 목록에 대한 정렬 기준 제공 여부 : 최신순, 순위 높은 순

<br/>

## 6. 용어 정의
x

</details>


<details>
<summary>댓글 도메인</summary>

## 1. 배경
- 목표

  사용자들이 타사용자의 스펙 정보를 확인한 후 댓글 및 대댓글을 통해 의견을 교환하고 소통할 수 있는 기능 제공

- 문제 정의

  스펙 정보에 대한 소통과 논의를 위한 댓글 기능 및 댓글 활동에 대한 알림 시스템 필요

- 가설

  댓글 및 알림 기능을 통해 사용자 참여도와 상호작용이 증가하여 더 활발한 커뮤니티 형성에 기여할 것이다.

<br/>

## 2. 목표가 아닌 것
- 댓글에 대한 좋아요 기능
- 대댓글 depth 2 이상 지원
- 댓글 내 멘션 기능
- 파일 첨부 기능

<br/>

## 3. 설계 및 기술 자료
## 3-1. ERD / DDL
- ERD

  `comment` : 댓글 및 대댓글 정보 (스펙 id, 부모 댓글 id, 내용, 댓글 그룹, depth 등)

  `notification` : 알림 정보 (사용자 id, 알림 타겟 타입, 알림 타겟 id 등)

- DDL

<br/>

## 3-2. API 명세
### 댓글 작성
- `POST /api/specs/{specId}/comments`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: 내용 (필수)
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 댓글 저장 `save`
    - bundle을 자신의 id로 업데이트 `getId` → `setBundle` → `save`
    - 스펙 소유자에게 알림 발송 (댓글 작성자가 본인이 아닐 경우에만) `getUserId` + `getId` + `NotificationType.COMMENT` → `createNotification` → `sendRealtimeNotification`
- **응답 처리**
    - 생성 성공 시 댓글 정보 반환
    - 인증 실패 - `401 Unauthorized`
    - 대상 스펙 없음 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

### 대댓글 작성
- `POST /api/specs/{specId}/comments/{commentId}/replies`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: 내용 (필수)
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 요청받은 부모 댓글이 루트 댓글로 존재하는지 확인 `findById` → `getDepth`
    - 대댓글 저장 `save`
    - 스펙 소유자에게 알림 발송 (댓글 작성자가 본인이 아닐 경우에만) `getUserId` + `getId` + `NotificationType.COMMENT` → `createNotification` → `sendRealtimeNotification`
- **응답 처리**
    - 생성 성공 시 댓글 정보 반환
    - 인증 실패 - `401 Unauthorized`
    - 대상 스펙 or 부모댓글 없음 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

### 댓글 수정
- `PUT /api/specs/{specId}/comments/{commentId}`
- **쿼리파라미터**: -
- **권한**: 댓글 작성자 본인
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: 내용 (필수)
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 요청받은 commentId가 존재하는지 확인 `findById`
    - 해당 댓글 작성자인지 확인 `getUserId` → `equals`
    - 댓글 수정 및 저장 `getContent` → `setContent` → `save`
- **응답 처리**
    - 수정 성공 시 댓글 정보 반환
    - 인증 실패 - `401 Unauthorized`
    - 댓글 수정 권한 없음 - `403 Forbidden`
    - 대상 스펙 or 댓글 없음 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

### 댓글 삭제
- `DELETE /api/specs/{specId}/comments/{commentId}`
- **쿼리파라미터**: -
- **권한**: 댓글 작성자 본인
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: -
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 요청받은 commentId가 존재하는지 확인 `findById`
    - 해당 댓글 작성자인지 확인 `getUserId` → `equals`
    - 댓글 소프트 삭제 처리 `setDeletedAt` → `save`
- **응답 처리**
    - 삭제 성공 시 댓글 정보 반환
    - 인증 실패 - `401 Unauthorized`
    - 댓글 삭제 권한 없음 - `403 Forbidden`
    - 대상 스펙 or 댓글 없음 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

### 댓글 목록 조회
- `GET /api/specs/{specId}/comments`
- **쿼리파라미터**
    - `page`: 마지막으로 조회한 bookmark id (기본값: 0)
    - `size`: 한 번에 조회할 댓글 수 (기본값: 10)
- **권한**: 모든 사용자
- **요청 헤더**: `Authorization: Bearer <token>` (선택적)
- **요청 바디**: -
- **요청 처리 로직**
    - 요청받은 specId가 존재하는지 확인 `findById`
    - 페이지네이션을 적용하여 루트 댓글 조회 `findBySpecIdAndDepthOrderByIdDesc(specId, 0, pageable)`
    - 페이지에 포함된 루트 댓글의 id 목록 추출 `getContent` → `getId`
    - 추출한 루트 댓글 id들을 부모로 가진 대댓글 조회 `findByParentCommentIdInOrderByCreatedAtAsc` → `getContent`
    - 부모 댓글에 따른 대댓글 매핑
    - 페이지네이션 정보 구성 (총 페이지 개수와 현재 페이지 번호) `getTotalPages` + `getNumber`
- **응답 처리**
    - 조회 성공 시 댓글 목록 정보 반환
    - 대상 스펙 없음 - `404 Not Found`
    - 서버 오류 - `500 Internal Server Error`

<br/>

## 3-3. 기술 스택
- Backend: Java / Spring Boot
- Database: MySQL
- Authentication: JWT
- QueryDSL
- Spring WebSocket + STOMP
- SockJS

<br/>

## 4. 이외 고려사항
- 페이지네이션 전략
    - 한 페이지 당 댓글 10개씩 확인 가능
    - 페이지 네비게이션 바에는 5개의 페이지씩 표시됨
    - 댓글은 최신순 정렬
    - 같은 bundle 내 대댓글은 오래된 순으로 정렬
- 대댓글 깊이
    - 대댓글의 깊이는 1만 가능
    - 동일 루트 댓글에 여러 개의 대댓글이 달릴 수 있음 (depth는 모두 1)

<br/>

## 5. 함께 논의하고 싶은 내용
- 대댓글 생성 시 댓글 작성자에게 알림을 줄지 여부에 대한 논의

<br/>

## 6. 용어 정의
- `bundle`: 댓글 그룹을 나타내는 식별자. 루트 댓글의 id와 동일
- `depth`: 댓글 계층 구조를 나타내는 값 (0: 루트 댓글, 1: 대댓글)

</details>

***


### Jelly Part

- 스펙
    
    # **배경 (Background)**
    
    - **프로젝트 목표 (Objective):** 사용자들이 자신의 스펙을 등록하고 비교할 수 있는 투명하고 직관적인 랭킹 시스템을 구축하여 커리어 성장을 지원하고 플랫폼 참여도를 높인다.
        - **핵심 결과 (Key Result) 1:** 3분기 내 스펙 등록 사용자 수 1000명 달성
    - 문제 정의 (Problem):
        - 사용자들이 자신의 스펙이 직무 시장에서 어느 정도 경쟁력을 갖는지 객관적으로 파악하기 어렵습니다.
        - 현재 취업 준비생들은 스펙 향상을 위해 어떤 부분에 집중해야 할지에 대한 명확한 가이드라인이 부족합니다.
        - 유사한 직무 분야의 동료/선배를 찾아 네트워킹하고 정보를 교환할 수 있는 방법이 제한적입니다.
    - **가설 (Hypothesis):** 투명하고 정량적인 스펙 분석 및 랭킹 시스템을 제공하면 사용자들이 자신의 경쟁력을 객관적으로 파악하고, 효과적인 커리어 개발 방향을 설정할 수 있으며, 유사한 관심사를 가진 사용자들과 의미 있는 네트워킹을 할 수 있을 것이다.
    - **관련 자료:**
        - 화면 기획/디자인/기능 정의서: https://www.figma.com/design/63VeaGaCM73QkXlGADWhUs/19-Respec-%EC%8A%A4%ED%8E%99%EB%9E%AD%ED%82%B9-1.0.1?node-id=7223-21707&t=E5mkTqeG5IvP57kh-1
        - 시장 조사: 현재 설문조사 진행 중, 추후 링크 첨부 예정
    
    ---
    
    # **목표가 아닌 것 (Non-goals)**
    
    **이번 프로젝트에서 다루지 않는 내용:**
    
    - **자동화된 이력서 생성 기능:** 등록된 스펙 정보를 바탕으로 이력서를 자동 생성하는 기능은 후속 단계에서 검토합니다.
    - **기업 맞춤형 스펙 추천:** 특정 기업이나 직무에 최적화된 스펙 추천 기능은 이번 범위에 포함되지 않습니다.
    - **외부 취업 사이트 연동:** LinkedIn, 사람인 등 외부 취업 사이트와의 API 연동은 추후 과제로 고려합니다.
    - **스펙 인증 시스템:** 등록된 학력, 자격증 등에 대한 공식 인증 절차는 이번 단계에서 구현하지 않습니다.
    - **AI 기반 스펙 분석:** 머신러닝을 활용한 고급 스펙 분석이나 성공 가능성 예측은 별도 프로젝트로 진행합니다.
    - **멘토링 매칭 시스템:** 랭킹 상위권 사용자와 하위권 사용자 간 멘토링 연결 기능은 범위에서 제외합니다.
    
    ---
    
    # **설계 및 기술 자료 (Architecture and Technical Documentation)**
    
    ## **데이터베이스 스키마 (ERD)**
    
    https://www.erdcloud.com/d/4xxcrLbDnLu4ZyEoJ
    
    - 스펙 관련 주요 테이블 및 관계를 정의합니다.
    
    ![image.png](attachment:0dc3479f-414b-4fcd-91e9-7296d8b2ebff:image.png)
    
    - **주요 테이블 예시:**
        - `spec` : 스펙 정보 (스펙 id, 유저 id, 지원분야, 분석 점수, 즐겨찾기 수, 댓글 수, 스펙 상태 등)
        - `education` : 학력 정보 (학력 id, 스펙 id, 최종학력_기관, 최종학력_상태 등)
        - `education_detail`: 세부 학력 정보 (세부 학력 id, 학력 id, 학교명, 학위, 전공, 학점, 최대 학점 등)
        - `work_experience`: 직무 경험 (직무 경험 id, 스펙 id, 회사명, 직책, 직무개월수, 분석 점수 등)
        - `portfolio`: 자소서/포트폴리오 (자소서/포트폴리오 id, 스펙 id, 포트폴리오 파일url, 포트폴리오 파일_원본_이름 등)
        - `activity_networking`: 활동/네트워킹 (활동/네트워킹 id, 스펙 id, 활동명, 역할, 수상내역, 분석 점수 등)
        - `certification`: 자격증 (자격증id, 스펙 id, 자격증 명, 분석 점수 등)
        - `english_skill`: (어학능력id, 스펙 id, 시험명, 언어, 점수/등급, 분석점수 등)
        
    
    - **DDL (Data Definition Language):** 테이블 생성/수정 스크립트 링크 또는 내용
    
    ```sql
    -- 1. 스펙(SPEC) : 모집공고별 ‘지원 스펙’의 루트 엔티티
    CREATE TABLE spec (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        user_id         BIGINT UNSIGNED NOT NULL,                            -- FK → users.id
        work_position   VARCHAR(50)  NOT NULL,
        analysis_score  DOUBLE        NOT NULL,                              -- 20~100 가정
        bookmark_count  BIGINT        NOT NULL DEFAULT 0,
        comment_count   BIGINT        NOT NULL DEFAULT 0,
        status          VARCHAR(50)   NOT NULL DEFAULT 'ACTIVE',             -- ACTIVE | SLEEP | WITHDRAWN
        create_at       TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
        update_at       TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
                                        ON UPDATE CURRENT_TIMESTAMP,
        PRIMARY KEY (id),
        CONSTRAINT fk_spec_user
                  FOREIGN KEY (user_id) REFERENCES users(id)
    )
    
    -- 2. 학력(education) : 최종 학력 1:1
    CREATE TABLE education (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        spec_id         BIGINT UNSIGNED NOT NULL,
        institute       VARCHAR(20)  NOT NULL,   -- 재학/수료/졸업/중퇴/휴학
        status          VARCHAR(20)  NOT NULL,   -- 중학교/고등학교/2·3년제/대학/대학원
        analysis_score  DOUBLE        NOT NULL,  -- 20~100
        PRIMARY KEY (id),
        CONSTRAINT fk_education_spec
                  FOREIGN KEY (spec_id) REFERENCES spec(id)
    )
    
    -- 3. 세부 학력(education_detail) : 학력 1:M
    CREATE TABLE education_detail (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        education_id    BIGINT UNSIGNED NOT NULL,
        school_name     VARCHAR(50)  NOT NULL,
        degree          VARCHAR(20)  NOT NULL,   -- 수료/전문학사/학사/석사/박사
        major           VARCHAR(50)  NOT NULL,
        gpa             DOUBLE       NOT NULL,
        max_gpa         DOUBLE       NOT NULL,
        PRIMARY KEY (id),
        CONSTRAINT fk_edu_detail_education
                  FOREIGN KEY (education_id) REFERENCES education(id)
    )
    
    -- 4. 직무경험(work_experience) : 스펙 1:M
    CREATE TABLE work_experience (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        spec_id         BIGINT UNSIGNED NOT NULL,
        company_name    VARCHAR(50)  NOT NULL,
        position        VARCHAR(20)  NOT NULL,      -- 인턴/정직원/대표 …
        work_month      SMALLINT UNSIGNED NOT NULL, -- 근무 개월 수
        analysis_score  DOUBLE        NOT NULL,
        PRIMARY KEY (id),
        CONSTRAINT fk_work_spec
                  FOREIGN KEY (spec_id) REFERENCES spec(id)
    )
    
    -- 5. 자소서·포트폴리오(portfolio) : 스펙 1:1
    CREATE TABLE portfolio (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        spec_id         BIGINT UNSIGNED NOT NULL,
        file_url        TEXT           NOT NULL,
        origin_name     VARCHAR(255)   NOT NULL,
        PRIMARY KEY (id),
        CONSTRAINT fk_portfolio_spec
                  FOREIGN KEY (spec_id) REFERENCES spec(id)
    )
    
    -- 6. 활동·네트워킹(activity_networking) : 스펙 1:M
    CREATE TABLE activity_networking (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        spec_id         BIGINT UNSIGNED NOT NULL,
        activity_name   VARCHAR(50)  NOT NULL,   -- 활동명 최대 20자
        position        VARCHAR(50)  NOT NULL,   -- 역할 최대 15자
        award           VARCHAR(50),             -- 수상내역 (NULL 허용)
        analysis_score  DOUBLE        NOT NULL,
        PRIMARY KEY (id)
        CONSTRAINT fk_activity_spec
                  FOREIGN KEY (spec_id) REFERENCES spec(id)
    )
    
    -- 7. 어학능력(english_skill) : 스펙 1:M
    CREATE TABLE english_skill (
        id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        spec_id         BIGINT UNSIGNED NOT NULL,
        exam_name       VARCHAR(100)  NOT NULL,   -- TOEIC, TOEFL, OPIC …
        language        VARCHAR(100)  NOT NULL,
        score           VARCHAR(50)   NOT NULL,
        analysis_score  DOUBLE        NOT NULL,
        PRIMARY KEY (id),
        CONSTRAINT fk_english_spec
                  FOREIGN KEY (spec_id) REFERENCES spec(id)
    )
    
    -- 8. 자격증(certification) : 스펙 1:M
    CREATE TABLE certification (
        id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        spec_id             BIGINT UNSIGNED NOT NULL,
        certification_name  VARCHAR(255)  NOT NULL,
        analysis_score      DOUBLE        NOT NULL,
        PRIMARY KEY (id),
        CONSTRAINT fk_cert_spec
                  FOREIGN KEY (spec_id) REFERENCES spec(id)
    )
    
    /* 지원분야 + 분석점수 복합 인덱스  */
    CREATE INDEX idx_spec_position_analysis
              ON spec (work_position, analysis_score);
    
    /* 분석점수 단일 인덱스 */
    CREATE INDEX idx_spec_analysis
              ON spec (analysis_score);
    ```
    
    ## **API 명세 (API Specifications)**
    
    ## 랭킹 목록 조회 API
    
    - **API 명세:**
        - `GET /api/specs`
        - 쿼리 파라미터: `type=ranking`, `jobField`, `cursor`, `limit`
    - **권한:**
        - 모든 사용자 접근 가능 (로그인/비로그인)
    - **구현 상세:**
        - **요청 처리:** 특정 직무 필드에 대한 랭킹 목록 조회
        - **응답 형식:** 사용자 정보(ID, 닉네임, 프로필 이미지), 스펙 정보(ID, 직무, 평균 점수), 랭킹 정보(순위, 총 사용자 수), 소셜 정보(댓글 수, 즐겨찾기 수, 즐겨찾기 여부)
        - **정렬 기준:** 랭킹 높은 순으로 정렬
        - **페이지네이션:** 커서 기반으로 구현하여 무한 스크롤 지원
        - **에러 처리:** 유효하지 않은 직무명(400), 서버 오류(500)
    
    ## 닉네임 검색결과 목록 조회 API
    
    - **API 명세:**
        - `GET /api/specs`
        - 쿼리 파라미터: `type=search`, `nickname-keyword`, `cursor`, `limit`
    - **권한:**
        - 모든 사용자 접근 가능
    - **구현 상세:**
        - **요청 처리:** 입력된 키워드를 포함하는 닉네임 검색
        - **응답 형식:** 랭킹 목록 조회와 유사한 형식으로 검색 결과 반환
        - **정렬 기준:**
            1. 검색 키워드가 닉네임 앞쪽에 있는 순서
            2. 같은 위치에 있는 경우 한글-영문-숫자 순 & 사전순
        - **페이지네이션:** 커서 기반으로 구현하여 무한 스크롤 지원
        - **에러 처리:** 클라이언트 오류(400), 서버 오류(500)
    
    ## 사용자 스펙 정보 조회 API
    
    - **API 명세:**
        - `GET /api/specs/{specId}`
    - **권한:**
        - 공개된 스펙만 조회 가능
    - **구현 상세:**
        - **요청 처리:** 특정 스펙 ID에 대한 상세 정보 조회
        - **응답 형식:**
            - 최종 학력, 교육 정보, 직무 경험, 자격증, 어학 능력, 활동 내역
            - 지원 분야 및 랭킹 정보(전체 점수, 백분위, 순위)
            - 5개 스펙 분야별 점수(학력/성적, 직무 경험, 자격증/스킬, 어학 능력, 활동/네트워킹)
            - 포트폴리오 URL
        - **권한 검증:** 요청자가 스펙 소유자이거나, 공개 설정된 스펙인지 확인
        - **에러 처리:** 인증 실패(401), 비공개 프로필(403), 리소스 없음(404), 서버 오류(500)
    
    ## 스펙 등록 API
    
    - **API 명세:**
        - `POST /api/specs`
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`)
    - **구현 상세:**
        - **요청 처리:** 사용자의 스펙 정보 저장 및 분석 점수 계산
        - **요청 형식:** 최종 학력, 교육 정보, 직무 경험, 자격증, 어학 능력, 활동 내역, 지원 분야, 포트폴리오 URL
        - **필수 항목 검증:** 최종 학력 정보, 지원 분야는 필수 입력
        - **파일 처리:** 포트폴리오 파일은 Presigned URL 방식 활용하여 업로드
        - **응답 형식:** 생성된 스펙 ID, 랭킹 정보(전체 점수, 분야별 점수), 포트폴리오 URL
        - **에러 처리:** 잘못된 요청(400), 인증 실패(401), 파일 크기 초과(413), 지원하지 않는 파일 형식(415), 서버 오류(500)
    
    ## 스펙 수정 API
    
    - **API 명세:**
        - `PUT /api/specs/{specId}`
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`) + 스펙 소유자 확인
    - **구현 상세:**
        - **요청 처리:** 기존 스펙 정보 업데이트 및 분석 점수 재계산
        - **요청 형식:** 최종 학력, 교육 정보, 직무 경험, 자격증, 어학 능력, 활동 내역, 지원 분야, 포트폴리오 URL
        - **필수 항목 검증:** 최종 학력 정보, 지원 분야는 필수 입력
        - **파일 처리:** 포트폴리오 파일 업데이트 시 기존 파일 처리 및 새 파일 저장
        - **응답 형식:** 수정된 스펙 ID, 새로운 랭킹 정보, 포트폴리오 URL
        - **에러 처리:** 잘못된 요청(400), 인증 실패(401), 파일 크기 초과(413), 지원하지 않는 파일 형식(415), 서버 오류(500)
    
    ## 스펙 공개 여부 설정 API
    
    - **API 명세:**
        - `PUT /api/specs/{specId}/visibility`
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`) + 스펙 소유자 확인
    - **구현 상세:**
        - **요청 처리:** 스펙의 공개/비공개 상태 변경
        - **요청 형식:** `{ "isPublic": true/false }`
        - **상태 변경:** 비공개로 설정 시 타인이 해당 스펙/소셜 페이지에 접근 불가
        - **응답 형식:** 스펙 ID와 변경된 공개 상태
        - **에러 처리:** 잘못된 요청(400), 인증 실패(401), 서버 오류(500)
    
    ## **기술 스택 (Technology Stack)**
    
    - **Backend:** Java / Spring Boot
    - **Database:** MySQL
    - **ORM:** Spring Data JPA, QueryDSL
    - **파일 스토리지:** AWS S3 (포트폴리오 파일 저장)
    - **보안:** Spring Security, JWT 인증
    
    ---
    
    # **이외 고려사항들 (Other Considerations)**
    
    - **성능:**
        - 랭킹 조회 API 응답 시간 목표: 평균 100ms 이하 (캐싱 적용 시)
    - **데이터 정합성:**
        - 백분위 및 순위 계산의 정확성 보장
    - **보안:**
        - 포트폴리오 파일에 대한 접근 제어
        - 개인정보 포함 가능성이 있는 스펙 데이터 암호화
        - 비공개 설정된 스펙에 대한 엄격한 접근 제어
    - **운영:**
        - 랭킹 계산 로직 변경 시 기존 데이터에 대한 마이그레이션 전략
        - 대량의 스펙 점수 재계산이 필요한 경우를 위한 배치 처리 전략
        - 스팸 또는 부적절한 스펙 등록 방지를 위한 필터링 메커니즘
    
    ---
    
    # **함께 논의하고 싶은 내용 (Open Questions)**
    
    - **랭킹 알고리즘 최적화:**
        - 현재 구상 중인 분석 점수 계산 알고리즘이 공정하고 유의미한 결과를 도출하는지, 각 분야별 가중치를 어떻게 설정할지 논의 필요
    - **검색 성능 개선 방안:**
        - 닉네임 검색 시 한글/영문/특수문자 혼합 검색에 대한 최적화 방안과 검색 속도 개선을 위한 인덱싱 전략 검토 필요
    - **포트폴리오 파일 관리 정책:**
        - 포트폴리오 파일의 최대 허용 크기, 지원 형식, 보관 기간 등에 대한 정책 수립 필요
    - **스펙 데이터 공개 범위:**
        - 공개/비공개 외에 '친구에게만 공개'와 같은 중간 단계의 공개 설정 추가가 필요한지 논의
    - **랭킹 시스템의 게이미피케이션:**
        - 랭킹 상승, 분야별 점수 향상 등을 사용자에게 어떻게 피드백하여 참여를 유도할지 전략 수립 필요
    
    ---
    
    # **용어 정의 (Glossary)**
    
    - **스펙 상태 :**
        - ACTIVE: 스펙 공개 상태
        - SLEEP: 스펙 비공개 상태
        - WITHDRAWN: 삭제된 상태
    - 최종학력_기관:
        - ENROLLED: 재학 상태
        - COMPLETED: 수료 상태
        - GRADUATED: 졸업 상태
        - WITHDRAWN: 중퇴 상태
        - DROPPED_OUT: 휴학 상태
    - 최종학력_상태:
        - MIDDLE_SCHOOL: 중학교 상태
        - HIGH_SCHOOL: 고등학교 상태
        - 2_3_YEAR_COLLEGE: 2/3년 대학교 상태
        - UNIVERSITY: 대학교 상태
        - GRADUATE_SCHOOL: 대학원 상태
    - 최종학력_상태
        - CERTIFICATE: 수료 상태
        - ASSOCIATE: 전문 학사 상태
        - BACHELOR: 학사 상태
        - MASTER: 석사 상태
        - DOCTORATE: 박사 상태
    - 직책
        - INTERN: 인턴 상태
        - FULL_TIME_EMPLOYEE: 정직원 상태
        - CEO: 대표 상태
    
- 채팅
    
    # **배경 (Background)**
    
    **프로젝트 목표 (Objective):** 사용자 간 실시간 커뮤니케이션을 위한 안정적이고 확장 가능한 채팅 기능을 구현하여 사용자 참여도와 만족도를 높인다.
    
    - **핵심 결과 (Key Result) 1:** 3분기 내 사용자 간 평균 메시지 응답 시간 1초 이내 달성
        - **핵심 결과 (Key Result) 2:** 채팅 기능 도입 후 사용자 체류 시간 20% 증가
        - **핵심 결과 (Key Result) 3:** 3분기 내 월간 활성 채팅방 수 1,000개 이상 달성
    - **문제 정의 (Problem):**
        - 현재 사용자들은 서로 소통하기 위해 외부 메신저를 사용해야 하므로 플랫폼 이탈이 발생합니다.
        - 실시간 소통 채널 부재로 스펙 관련 질문이나 정보 교환이 지연되어 사용자 경험이 저하됩니다.
        - 사용자 간 네트워킹 기회가 제한적이어서 플랫폼의 커뮤니티 가치가 충분히 발현되지 못하고 있습니다.
    - **가설 (Hypothesis):** 안정적인 실시간 채팅 기능을 도입하면 사용자 간 상호작용이 증가하고, 플랫폼 내 체류 시간이 늘어나며, 커뮤니티 가치가 강화되어 전반적인 사용자 경험과 충성도가 향상될 것이다.
    - **관련 자료:**
        - 화면 기획/디자인/기능 정의서: https://www.figma.com/design/63VeaGaCM73QkXlGADWhUs/19-Respec-%EC%8A%A4%ED%8E%99%EB%9E%AD%ED%82%B9-1.0.1?node-id=7223-21707&t=E5mkTqeG5IvP57kh-1
    
    ---
    
    # **목표가 아닌 것 (Non-goals)**
    
    - **그룹 채팅 기능:** 1:1 채팅에 집중하며, 그룹 채팅은 도입할 계획에 없습니다.
    - **채팅 내 파일/이미지 전송:** 초기 버전에서는 텍스트 메시지만 지원하며, 미디어 공유 기능은 다음 단계에서 구현합니다.
    - **채팅 메시지 검색 기능:** 기본적인 채팅 기능에 집중하고, 검색 기능은 추후 개발합니다.
    
    ---
    
    # **설계 및 기술 자료 (Architecture and Technical Documentation)**
    
    ## **데이터베이스 스키마 (ERD)**
    
    - 채팅 관련 주요 테이블 및 관계를 정의합니다.
    
    https://www.erdcloud.com/d/4xxcrLbDnLu4ZyEoJ
    
    ![image.png](attachment:d2da089a-a0a0-47ee-ba08-3510c13531eb:image.png)
    
    - **주요 테이블 예시:**
        - chat : 채팅 (채팅 id, 보낸 사람 id, 받는 사람 id, 채팅방 id, 내용 등)
        - chatroom : 채팅방 (채팅방 id, 채팅방 생성자 id, 채팅방 참여자 id 등)
        
    - **DDL (Data Definition Language):** 테이블 생성/수정 스크립트 링크 또는 내용
    
    ```sql
    /* ────────────────────────────────────  채팅방  ──────────────────────────────────── */
    CREATE TABLE chatroom (
        id                 BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        creator_id         BIGINT UNSIGNED NOT NULL,          -- FK → users.id
        partner_id         BIGINT UNSIGNED NOT NULL,          -- FK → users.id
        create_at          TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP,
        creator_delete_at  TIMESTAMP        NULL,             -- 소프트 삭제용
        partner_delete_at  TIMESTAMP        NULL,             -- 소프트 삭제용
        PRIMARY KEY (id)
    )
    
    /* ─────────────────────────────────────  채  팅  ───────────────────────────────────── */
    CREATE TABLE chat (
        id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
        sender_id    BIGINT UNSIGNED NOT NULL,                -- FK → users.id
        recever_id   BIGINT UNSIGNED NOT NULL,                -- (철자 그대로 사용)
        chatroom_id  BIGINT UNSIGNED NOT NULL,                -- FK → chatroom.id
        content      VARCHAR(255)   NOT NULL,
        create_at    TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,
        update_at    TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP
                                     ON UPDATE CURRENT_TIMESTAMP,
        delete_at    TIMESTAMP      NULL,                     -- 소프트 삭제용
        PRIMARY KEY (id)
    )
    
    CREATE INDEX idx_chat_chatroom_create
              ON chat (chatroom_id, create_at);
    ```
    
    ## **API 명세 (API Specifications)**
    
    ## 채팅방 목록 조회 API
    
    - **API 명세:**
        - `GET /api/chatrooms`
        - 쿼리 파라미터: `cursor`, `limit` (커서 기반 페이지네이션)
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`)
    - **구현 상세:**
        - **요청 처리:** 현재 로그인한 사용자의 채팅방 목록 조회
        - **응답 형식:** 채팅방 ID, 대화 상대 정보(ID, 닉네임, 프로필 이미지), 마지막 메시지, 마지막 메시지 시간
        - **페이지네이션:** 커서 기반으로 구현하여 무한 스크롤 지원
        - **에러 처리:** 인증 실패(401), 서버 오류(500) 등에 대한 응답 포맷 정의
    
    ## 특정 채팅방 삭제 API
    
    - **API 명세:**
        - `DELETE /api/chatrooms/{chatroomId}`
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`) + 채팅방 참여자 확인
    - **구현 상세:**
        - **요청 처리:** 채팅방 ID를 통해 해당 채팅방 삭제(논리적 삭제) 처리
        - **권한 검증:** 요청한 사용자가 해당 채팅방의 참여자인지 확인
        - **삭제 처리:** 사용자별 삭제 처리(상대방에게 영향 없음) - `deleted_at` 필드 업데이트
        - **트랜잭션 관리:** 채팅방 삭제와 관련 데이터 처리가 원자적으로 수행
        - **에러 처리:** 인증 실패(401), 권한 없음(403), 채팅방 없음(404), 서버 오류(500)
    
    ## 채팅 목록 조회 API
    
    - **API 명세:**
        - `GET /api/chatrooms/{chatroomId}/messages`
        - 쿼리 파라미터: `cursor`, `limit` (커서 기반 페이지네이션)
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`) + 채팅방 참여자 확인
    - **구현 상세:**
        - **요청 처리:** 특정 채팅방의 메시지 목록 조회
        - **권한 검증:** 요청한 사용자가 해당 채팅방의 참여자인지 확인
        - **응답 형식:** 메시지 ID, 발신자 ID, 메시지 내용, 생성 시간 등 포함
        - **페이지네이션:** 커서 기반으로 구현하여 무한 스크롤 지원
        - **에러 처리:** 인증 실패(401), 권한 없음(403), 채팅방 없음(404), 서버 오류(500)
    
    ## 채팅 메시지 전송 API
    
    - **API 명세:**
        - `POST /ws/chat/api/chatrooms/{chatroomId}/messages`
        - 요청 본문: `{ "content": "메시지 내용" }`
    - **권한:**
        - 로그인한 사용자 (`IsAuthenticated`) + 채팅방 참여자 확인
    - **구현 상세:**
        - **요청 처리:** 채팅 메시지 생성 및 저장
        - **권한 검증:** 요청한 사용자가 해당 채팅방의 참여자인지 확인
        - **메시지 전송:** STOMP를 통해 WebSocket으로 실시간 메시지 전송
        - **메시지 저장:** 데이터베이스에 메시지 내용 저장
        - **알림 처리:** 메시지 수신자가 오프라인일 경우 푸시 알림 발송(Kafka 활용)
        - **에러 처리:** 잘못된 요청(400), 인증 실패(401), 권한 없음(403), 채팅방 없음(404), 서버 내부 오류(500)
    
    ## **기술 스택 (Technology Stack)**
    
    - **Backend:** Java / Spring Boot
    - **Database:** MySQL
    - **WebSocket:** Spring WebSocket + STOMP
    - **Message Broker:** Kafka (메시지 처리 및 알림 전송용)
    
    ---
    
    # **이외 고려사항들 (Other Considerations)**
    
    - **성능:**
        - 채팅 메시지 전송 지연시간 목표: 평균 500ms 이하
        - 동시 접속자 1만 명 이상 처리 가능한 아키텍처 설계
    - **확장성:**
        - 메시지 증가에 따른 수평적 확장이 용이하도록 Kafka를 활용한 분산 아키텍처 설계
        - 사용자 증가에 따라 채팅 서버를 독립적으로 스케일 아웃 가능하도록 구성
    - **보안:**
        - 채팅 내용 암호화 (저장 시)
        - 악성 사용자의 스팸/불건전 메시지 방지를 위한 기본적인 필터링 시스템
    - **운영:**
        - 사용자 신고 기능 및 관리자 모니터링 도구 제공
        - 채팅 서비스 상태 모니터링 및 알림 시스템 구축
    
    ---
    
    # **함께 논의하고 싶은 내용 (Open Questions)**
    
    - **메시지 저장 기간:**
        - 채팅 메시지를 얼마나 오래 보관해야 하는지, 사용자 경험과 스토리지 비용 측면에서 균형 있는 정책 수립 필요
    - **오프라인 사용자 알림 방식:**
        - 푸시 알림 빈도와 내용 수준을 어떻게 설정하는 것이 사용자 경험에 최적인지 논의 필요
    - **확장 가능성:**
        - 향후 그룹 채팅, 미디어 공유 등의 기능 확장 시 현재 아키텍처가 충분히 대응 가능한지 검토
    - **채팅 데이터 활용:**
        - 채팅 데이터를 분석하여 어떤 인사이트를 도출하고 서비스 개선에 활용할 수 있을지 논의 필요
    - **채팅 시스템 모니터링:**
        - 어떤 지표를 주요 모니터링 대상으로 삼아 시스템 건강도를 평가할지 결정 필요
    
    ---