# 목차
- [API 정리 Google sheet](#api-정리-google-sheet)

- [API 명세](#API-명세)

- [Best Practice 문서](#best-practice-문서)

  - [HTTP 메소드 선택 기준](#http-메소드-선택-기준)

  - [URI 설계 원칙](#uri-설계-원칙)

  - [HTTP 상태 코드 요약](#http-상태-코드-요약)

  - [성능 및 확장성 고려사항](#성능-및-확장성-고려사항)

  - [보안 고려사항](#보안-고려사항)


<br/>

# API 정리 Google sheet
[Google sheet 바로가기](https://docs.google.com/spreadsheets/d/15q7nT6Jvq5v4ubzQCUWml_dHL3A6qSgvtAwhiqM2eis/edit?gid=1016708765#gid=1016708765)

<br/>

# API 명세

### 액세스 토큰 재발급
- `POST /api/auth/token/refresh`
- 기능
  - 액세스 토큰 만료 시 리프레시 토큰을 통해 사용자에게 새로운 액세스, 리프레시 토큰 발급
- Request Body : -
- Response Body
  ```
  {
    "isSuccess": true,
    "message": "토큰 재발급 성공"
  }
  ```

<br/>

### 회원가입
- `POST /api/users`
- 사용되는 곳
  - 회원가입 페이지
- 기능
  - 새로운 회원을 등록한다.
  - 카카오 OAuth를 통해 식별자를 발급받고, 별도의 회원가입 페이지에서 닉네임과 프로필이미지를 입력받는다.

<br/>

### 내 정보 수정
- `PATCH /api/users/me`
- 사용되는 곳
  - 회원정보 수정 페이지
- 기능
  - 사용자의 닉네임이나 프로필이미지를 수정하는 용도
  - 닉네임 형식과 파일 형식에 대한 유효성 검사 실시
  - 중복된 닉네임에 대한 검사 실시

<br/>

### 사용자 기본 정보 조회
- `GET /api/users/{userId}`
- 사용되는 곳
  - 메인페이지
  - 마이페이지
  - 스펙입력 페이지
  - 회원정보 수정 페이지
  - 랭킹페이지
  - 소셜페이지
- 기능
  - 사용자 정보를 불러온다. (닉네임 / 프로필이미지url / 가입일 / 지원분야 / 스펙 존재유무 / 존재하는 스펙 id)
  - 요청 시 헤더에 포함된 userId 정보를 확인하여 본인 정보 조회인지 타인 정보 조회인지 구분한다.

<br/>

### 랭킹 목록 조회
- `GET /api/specs?type=ranking&jobField={jobField}&cursor={cursorId}&limit={limit}`
- 사용되는 곳
  - 랭킹페이지
- 기능
  - 직무필드별 랭킹 목록을 조회하는 용도
  - 랭킹 정보를 불러온다.
  - 커서 기반 페이지네이션을 이용해 무한 스크롤 되도록한다. 이에 따라 응답 바디에 '다음 페이지 유무, 다음 커서 위치'를 포함한다.
  - 정렬은 높은 순위순으로 한다.

<br/>

# Best Practice 문서
### HTTP 메소드 선택 기준

메소드명 | 용도 | 예시
-- | -- | --
GET | 리소스 조회 | `/api/users/me`, `/api/rankings/top`
POST | 새로운 리소스 생성 | `/api/auth/signup`, `/api/auth/login`
PUT | 리소스 전체 업데이트. 전체 필드를 변경할 때 사용 | `/api/specs/{specId}/comments/{commentId}` |  
PATCH | 리소스 부분 업데이트. 특정 필드만 변경할 때 사용 | `/api/users/me`, `/api/users/me/visibility` |  
DELETE | 리소스 삭제 | `/api/users/me`, `/api/chat-rooms/{roomId}`

- <u>등록 메소드로 PUT이 아닌 POST를 사용한 이유</u>

  POST는 서버가 리소스의 URI를 결정하는 경우에, PUT은 클라이언트가 리소스의 URI를 결정하는 경우에 적합하다.

  회원가입 등의 기능은 id 값이 서버에서 생성되어 클라이언트가 URI를 미리 알 수 없기 때문에 PUT보다 POST가 적합하다.

- <u>PUT <-> PATCH 선택 기준</u>

  회원정보 수정 시에는 사용자가 프로필 이미지와 닉네임 중 하나만 수정하고 싶을 수 있다.

  이렇게 여러 개의 정보 중 일부만 변경하고 싶을 때 PUT을 사용하면 모든 필드에 대한 로직을 작성해야 하므로 구현이 더 복잡해질 것이다.

  반대로 전체 필드를 모두 변경해야 할 때는 PUT이 더 명확하고 멱등성도 지켜지기 때문에 PUT이 더 적합하다.

<br/>

### URI 설계 원칙

원칙명 | 설명 | 예시
-- | -- | --
리소스 중심 설계 | 명사 형태로 리소스를 표현해야 함 | `/api/users`
계층 구조 반영 | 리소스 간 관계를 URI 구조에 반영해야 함 | `/api/specs/{specId}/comments`<br/>→ 특정 스펙 관련 소셜페이지의 댓글
쿼리 파라미터 활용 | 필터링, 정렬, 페이지네이션은 쿼리 파라미터로 나타내야 함<br/>• `limit`: 보여줄 컨텐츠 개수<br/>• `page`: 페이지 번호<br/>• `size`: 한 페이지 내 컨텐츠 개수<br/>• `sort`: 정렬 기준<br/>• `offset`: 현재 페이지 위치 | `/api/rankings/top?jobField=인터넷.IT&limit=4`,<br/>`/specs/{specId}/comments?page=1&size=10&sort=recent`
URL에는 kebab-case 사용 | . | `/api/chat-rooms`
파라미터에는 camelCase 사용 | . | `/api/chat-rooms/{roomId}`
Collection은 복수형 사용 | . | `/api/users`, `/api/chat-rooms`
인증 토큰은 헤더로 전달 | . | `Authorization: Bearer xxxxxx`
JSON 속성에 camelCase 사용 | . | { <br/>&ensp; "specId": 1, <br/>&ensp; "userId": 1, <br/>&ensp; "commentId": 1 <br/>}
응답 형식 일관성 유지 | • 성공/실패 여부를 나타내는 `isSuccess` 필드<br/>• 에러 시 `message` 제공<br/>• 데이터를 담는 `data` 객체 | { <br/>&ensp; "isSuccess": true, <br/>&ensp; "message": "회원 정보 조회 성공", <br/>&ensp; "data": { <br/>&ensp;&ensp; "userId": 1, <br/>&ensp;&ensp; "nickname": "kylie", <br/>&ensp;&ensp; "profileImage": "이미지URL" <br/>&ensp; } <br/> }

- <u>Collection이란</u>
  
  Collection은 POST 기반 등록 방식이다. (<-> Store는 PUT 기반 등록 방식)
  
  서버가 리소스의 URI를 생성하고 관리하기 때문에 클라이언트 쪽에서는 새로 등록될 리소스 URI를 몰라도 된다.

- <u>인증 방법으로 JWT 토큰을 선택한 이유</u>

  JWT는 무상태성이라는 특징을 가지고 있어 서버에 세션 정보를 저장할 필요가 없다.

  서버 확장성에 유리하고, 서버 부하를 줄일 수 있다.

  - <u>refresh 토큰은 여전히 세션에 저장해야 하는데?</u>

    access 토큰을 주로 검증하고 refresh 토큰 검증은 비교적 드물게 일어나기 때문에 세션 저장소 조회 횟수가 다른 방법들에 비해 적다.

<br/>

### HTTP 상태 코드 요약

상태 코드 | 의미 | 사용 예시
-- | -- | --
200 OK | 요청 성공 | 랭킹 목록 조회
201 Created | 새로운 리소스 생성 성공 | 회원가입
204 No Content | 요청 성공, 응답 본문 없음 |  
400 Bad Request | 잘못된 요청 | 유효성 검사 실패
401 Unauthorized | 인증 실패 | access 토큰 없음
403 Forbidden | 접근 권한 없음 | 비공개 프로필, 댓글 수정 권한 없음
404 Not Found | 리소스 없음 | 대상 사용자 없음
409 Conflict | 데이터 충돌 | 닉네임 중복
500 Internal Server Error | 서버 오류 | 예외 발생

<br/>

### 성능 및 확장성 고려사항

- 무한스크롤 전략

  채팅 목록, 채팅 상세, 랭킹 목록 등을 조회할 때 커서 기반 무한스크롤을 구현했다.

  클라이언트가 다음에 스크롤해야 하는 cursorId 기준으로 다음 데이터를 요청한다.

- 정렬 및 필터링

  오래된 시간순, 최신순 등의 정렬 기준을 제공한다.

  직무 필드별 랭킹을 확인할 수 있도록 쿼리 파라미터로 필터링을 구현했다.

- 소셜페이지 분리

  소셜페이지를 '사용자별'이 아닌 '5가지 스펙 분야별'로 분리하여 추후 확장 시 더 구체적인 상호작용이 가능하도록 설계했다.

<br/>

### 보안 고려사항

- 인증 및 권한 관리

  모든 개인 정보 관련 API에 JWT 토큰 기반 인증을 적용했다.

  댓글 및 대댓글 수정/삭제는 작성자만 가능하도록 권한 검증을 구현했다.

- 개인정보 보호

  사용자가 자신의 스펙 정보 공개 여부를 설정할 수 있도록 구현했다.

  비공개 프로필에 대한 접근 시도 시 `403 Forbidden` 응답을 반환한다.