### Kaile Part
`추후 추가 예정`
- 인증 인가
- 알림
- 댓글
- 즐겨찾기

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