## 1. 배경

- **목표**: 안전하고 효율적인 사용자 인증 및 인가 시스템 구축을 통한 서비스 보안 강화
- **문제 정의**: 사용자 식별, 접근 제어, 토큰 관리 및 소셜 로그인 연동 방안 필요
- **가설**: OAuth2.0과 JWT 기반 인증/인가 시스템을 통해 사용자 경험 향상 및 보안성 강화 기대

## 2. 목표가 아닌 것

- 자체 회원가입 및 로그인 시스템
- SMS/이메일 기반 2차 인증 구현
- 관리자 권한 관리 시스템

## 3. 설계 및 기술 자료

## 3-1. ERD / DDL

- ERD
    - `oauth` : OAuth 연동 정보 (사용자 id, 제공자명, 제공된 식별번호 등)
    - `user` : 사용자 정보 (id, login_id, 비밀번호, 닉네임, 프로필이미지 url 등)
    - `refresh_token` : 리프레시 토큰 정보 (사용자 id, value, 만료기한 등)
- DDL
    
    ```sql
    CREATE TABLE `users` (
    	`id`	BIGINT UNSIGNED	NOT NULL,
    	`login_id`	VARCHAR(255)	NOT NULL,
    	`password`	VARCHAR(255)	NOT NULL,
    	`user_profile_url`	TEXT	NOT NULL	DEFAULT {s3-basic-url},
    	`nickname`	VARCHAR(50)	NOT NULL	COMMENT 'index(nickname)',
    	`is_open_spec`	TINYINT(1)	NOT NULL,
    	`role`	VARCHAR(50)	NOT NULL	DEFAULT ROLE_USER	COMMENT 'ROLE_USER',
    	`status`	VARCHAR(50)	NOT NULL	DEFAULT ACTIVE	COMMENT 'ACTIVE, SLEEP, WITHDRAWN',
    	`create_at`	TIMESTAMP	NOT NULL	DEFAULT CURRENT_TIMESTAMP,
    	`update_at`	TIMESTAMP	NOT NULL	DEFAULT CURRENT_TIMESTAMP	COMMENT 'ON UPDATE CURRENT_TIMESTAMP',
    	`delete_at`	TIMESTAMP	NULL
    );
    
    CREATE TABLE `oauth` (
    	`id`	BIGINT UNSIGNED	NOT NULL,
    	`user_id`	BIGINT UNSIGNED	NOT NULL,
    	`provider_name`	VARCHAR(50)	NOT NULL	COMMENT 'KAKAO',
    	`provider_id`	VARCHAR(255)	NOT NULL
    );
    
    CREATE TABLE `refresh_token` (
    	`id`	BIGINT UNSIGNED	NOT NULL,
    	`user_id`	BIGINT UNSIGNED	NOT NULL,
    	`value`	VARCHAR(255)	NOT NULL,
    	`expiration`	TIMESTAMP	NOT NULL
    );
    
    ALTER TABLE `users` ADD CONSTRAINT `PK_USERS` PRIMARY KEY (
    	`id`
    );
    
    ALTER TABLE `oauth` ADD CONSTRAINT `PK_OAUTH` PRIMARY KEY (
    	`id`
    );
    
    ALTER TABLE `refresh_token` ADD CONSTRAINT `PK_REFRESH_TOKEN` PRIMARY KEY (
    	`id`
    );
    
    ```
    

## 3-2. API 명세

- 목차
    - 로그아웃
    - 엑세스 토큰 재발급

---

### 로그아웃 API

- `DELETE /api/auth/token`
- **쿼리파라미터**: -
- **권한**: 로그인한 사용자
- **요청 헤더**: `Authorization: Bearer <token>`
- **요청 바디**: -
- **요청 처리 로직**
    - JWT 토큰에서 사용자 id 추출 및 인증 처리 `findById`
    - 액세스 토큰 삭제
- **응답 처리**
    - 성공 시 성공 메시지 반환
    - 인증 실패 - `401 Unauthorized`
    - 서버 오류 - `500 Internal Server Error`

### 엑세스 토큰 재발급 API

- `POST /api/auth/token/refresh`
- **쿼리파라미터**: -
- **권한**: 인증되지 않은 사용자
- **요청 헤더**: -
- **요청 바디**: 리프레시 토큰 값 (필수)
- **요청 처리 로직**
    - 리프레시 토큰 유효성 검증
    - 리프레시 토큰에서 사용자 id 추출 `getUserIdFromToken`
    - DB에 저장된 리프레시 토큰 조회 `findByUserId`
    - 토큰 일치 여부 확인 `getRefreshToken`
    - 사용자 조회 `findById`
    - 새 액세스 및 리프레시 토큰 발급
- **응답 처리**
    - 성공 시 엑세스 토큰 및 리프레시 토큰 반환
    - 유효하지 않은 토큰 - `401 Unauthorized`
    - 서버 오류 - `500 Internal Server Error`

## 3-3. 기술 스택

- Backend: Java / Spring Boot
- Database: MySQL
- Authentication: Spring Security, OAuth 2.0, JWT
- 소셜로그인: 카카오

## 4. 이외 고려사항

- JWT 토큰 관리
    - 엑세스 토큰 만료 시간: 10분
    - 리프레시 토큰 만료 시간: 7일
    - 토큰 서명 알고리즘: HS256
    - 비밀 키 보안: 환경 변수를 통해 관리, 각 환경별 다른 키 사용
- CORS 설정
    - 프론트엔드 도메인 및 카카오 소셜로그인 도메인만 허용하는 엄격한 CORS 정책 적용
    - 필요한 HTTP 메서드 및 헤더만 허용

## 5. 함께 논의하고 싶은 내용

x

## 6. 용어 정의

- `OAuth 2.0`: 사용자가 계정 정보를 공유하지 않고 제 3자 서비스에 접근 권한을 부여하는 인증 프로토콜
- `인증`: 사용자의 신원을 확인하는 과정
- `인가`: 인증된 사용자에게 특정 리소스에 대한 접근 권한을 부여하는 과정

## 7. 인증 흐름 정리

## 7-1. 소셜 로그인 인증 흐름

- 흐름도
    
    ![image.png](attachment:9d88d04a-30bf-4c58-a4c7-3e561d026506:image.png)
    
    ![image.png](attachment:f37dd5ec-4217-46ba-bcc5-50666a3a3e91:image.png)
    
1. 사용자가 FE에서 카카오 로그인 버튼 클릭
    
    ```jsx
    // LoginPage.jsx
    const handleLogin = () => {
      const apiBaseUrl = process.env.REACT_APP_API_BASE_URL;
      const frontendBaseUrl = process.env.REACT_APP_FRONTEND_URL;
      
      const redirectUri = encodeURIComponent(`${frontendBaseUrl}/oauth-redirect`);
      
      window.location.href = `${apiBaseUrl}/oauth2/authorization/kakao?redirect_uri=${redirectUri}`;
    };
    ```
    
2. FE에서 BE의 OAuth2 경로로 redirect → Spring Security의 OAuth2 클라이언트가 카카오 인증 서버로 redirect
    
    ```java
    // SecurityConfig.java
    http
        .oauth2Login((oauth2) -> oauth2
            .userInfoEndpoint((userInfoEndpointConfig) -> userInfoEndpointConfig
                .userService(customOAuth2UserService))
            .successHandler(customSuccessHandler)
        );
    ```
    
3. 사용자가 카카오 계정으로 인증하면 카카오 서버에서 인증 코드를 발급하고 Spring Security의 OAuth2 클라이언트가 설정된 Redirect URI로 코드 반환
    
    ```java
    // application.properties
    spring.security.oauth2.client.registration.kakao.redirect-uri=${backend.base-url}/login/oauth2/code/kakao
    ```
    
4. Spring Security가 인증 코드로 카카오 API에 엑세스 토큰을 요청하고, 이를 사용하여 사용자 정보 조회
    
    ```java
    // CustomOAuth2UserService.java
    @Override
    @Transactional
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {
        OAuth2User oAuth2User = super.loadUser(userRequest);
        
        String registrationId = userRequest.getClientRegistration().getRegistrationId();
        OAuth2Response oAuth2Response;
        
        if (registrationId.equals(kakao.name())) {
            oAuth2Response = new KakaoResponse(oAuth2User.getAttributes());
        } else {
            throw new OAuth2AuthenticationException("지원하지 않는 OAuth 공급자입니다.");
        }
        
        String provider = oAuth2Response.getProvider();
        String providerId = oAuth2Response.getProviderId();
        
        // OAuth 존재 여부 확인 (User와 연결되어 있어야 함)
        Optional<OAuth> optOAuth = oAuthRepository.findByProviderNameAndProviderId(
                OAuthProvider.valueOf(provider), providerId
        );
        
        User user = optOAuth.map(OAuth::getUser).orElse(null);
        
        // 인증용 DTO 구성
        AuthenticatedUserDto userDto = AuthenticatedUserDto.builder()
                .id(user != null ? user.getId() : null)
                .loginId(provider + " " + providerId)
                .nickname(user != null ? user.getNickname() : null)
                .userProfileUrl(user != null ? user.getUserProfileUrl() : null)
                .build();
        
        return new CustomOAuth2User(userDto, oAuth2Response);
    }
    ```
    
5. 사용자 정보를 기반으로 신규 가입자인지 기존 사용자인지 판단
    
    ```java
    // CustomSuccessHandler.java
    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
                                       Authentication authentication) throws IOException, ServletException {
        CustomOAuth2User customUserDetails = (CustomOAuth2User) authentication.getPrincipal();
        String loginId = customUserDetails.getLoginId();
        
        Optional<User> optUser = userRepository.findByLoginId(loginId);
        
        if (optUser.isPresent()) {
            // 기존 사용자 - JWT 발급
            User user = optUser.get();
            String token = jwtUtil.createJwts(user.getId(), user.getLoginId(), 1000L * 60 * 60 * 24);
            CookieUtils.addCookie(response, "Authorization", token, 60 * 60 * 24);
        } else {
            // 신규 사용자 - tempLoginId 쿠키 설정
            String tmpLoginId = customUserDetails.getProvider() + "_" + customUserDetails.getProviderId();
            CookieUtils.addCookie(response, TEMP_LOGIN_ID_COOKIE_NAME, tmpLoginId, 5 * 60);
        }
        
        getRedirectStrategy().sendRedirect(request, response, frontendRedirectUrl);
    }
    ```
    
6. 인증 후 처리
    - 기존 사용자: JWT 토큰 생성 후 쿠키에 저장하여 클라이언트에 전달
    - 신규 사용자: 카카오 로그인 식별자(loginId)를 쿠키에 저장하고 회원가입 절차를 위해 redirect
7. FE에서 인증 결과에 따라 처리
    - 기존 사용자: Authorization 쿠키 보유. 홈페이지로 바로 이동
    - 신규 사용자: TempLoginId 쿠키 보유. 별도의 회원가입 페이지로 이동
    
    ```jsx
    // OAuthRedirectPage.jsx
    useEffect(() => {
        const getCookie = (name) =>
            document.cookie.split('; ').find(row => row.startsWith(name + '='))?.split('=')[1];
    
        const tempLoginId = getCookie("TempLoginId");
        // const hasAuthorization = document.cookie.includes("Authorization");
        const hasAuthorization = getCookie("Authorization");
    
      if (tempLoginId) {
            navigate('/profile-setup');
        } else if (hasAuthorization) {
            navigate('/');
        } else {
            console.log('로그인 실패: Authorization, TempLoginId 둘 다 존재 X');
            navigate('/login');
        }
    }, [navigate]);
    ```
    

## 7-2. API 요청 인증 흐름

1. 인증이 필요한 API 요청 시 JWTFilter가 쿠키에서 토큰을 추출하여 검증
    
    ```java
    // JWTFilter.java
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        Optional<Cookie> authCookie = CookieUtils.getCookie(request, "Authorization");
    
        if (authCookie.isEmpty()) {
            filterChain.doFilter(request, response);
            return;
        }
    
        String token = authCookie.get().getValue();
    
        // 토큰 소멸시간 검증
        try {
            if (jwtUtil.isExpired(token)) {
                String loginId = jwtUtil.getLoginId(token);
    
                if (loginId != null) {
                    Optional<User> optUser = userRepository.findByLoginId(loginId);
    
                    if (optUser.isPresent()) {
                        User user = optUser.get();
                        String newToken = jwtUtil.createJwts(user.getId(), user.getLoginId(), 1000L * 60 * 60 * 24);
                        CookieUtils.addCookie(response, "Authorization", newToken, 60 * 60 * 24);
                        setAuthenticationContext(user.getId(), user.getLoginId());
                    }
                }
            } else {
                Long userId = jwtUtil.getUserId(token);
                String loginId = jwtUtil.getLoginId(token);
    
                if (loginId != null) {
                    setAuthenticationContext(userId, loginId);
                }
            }
        } catch (Exception e) {
            logger.error("JWT Token processing error", e);
        }
    
        filterChain.doFilter(request, response);
    }
    ```
    
2. 토큰 유효성 검증 및 만료된 경우 자동 갱신
    - 토큰이 만료된 경우: 사용자 정보로 새 토큰 발급 및 쿠키 갱신
    - 토큰이 유효한 경우: 토큰에서 사용자 정보 추출하여 인증 컨텍스트 설정
3. 인증 컨텍스트 설정 및 권한 부여
    
    ```java
    // JWTFilter.java
    private void setAuthenticationContext(Long userId, String loginId) {
        AuthenticatedUserDto userDto = new AuthenticatedUserDto();
        userDto.setLoginId(loginId);
    
        if (userId != null) {
            userDto.setId(userId);
        }
    
        Authentication authToken = new UsernamePasswordAuthenticationToken(
                userDto,
                null,
                Collections.singletonList(new SimpleGrantedAuthority("ROLE_USER"))
        );
    
        SecurityContextHolder.getContext().setAuthentication(authToken);
    }
    ```
    
4. Spring Security가 권한 검사 수행
    - 요청된 리소스에 대한 권한이 있으면 요청 처리 허용
    - 요청된 리소스에 대한 권한이 없으면 `401 Unauthorized` 반환
    
    ```java
    // SecurityConfig.java
    http
        .authorizeHttpRequests((auth) -> auth
            .requestMatchers(
                "/",
                "/api/auth/**",
                "/oauth2/**",
                "/login/oauth2/**", "/api/**")
            .permitAll()
            .anyRequest().authenticated());
    ```
    

## 7-3. 토큰 관리 및 보안

1. JWT 토큰 생성 및 검증
    
    ```java
    // JWTUtil.java
    // JWT 토큰 생성
    public String createJwts(String category, Long userId, String loginId, Long expiredMs) {
        return Jwts.builder()
                .claim("category", category)
                .claim("userId", userId)
                .claim("loginId", loginId)
                .issuedAt(new Date(System.currentTimeMillis()))
                .expiration(new Date(System.currentTimeMillis() + expiredMs))
                .signWith(secretKey)
                .compact();
    }
    
    // 토큰 만료 여부 확인
    public Boolean isExpired(String token) {
        return Jwts.parser().verifyWith(secretKey).build().parseSignedClaims(token).getPayload().getExpiration().before(new Date());
    }
    ```
    
2. 쿠키 기반 토큰 저장
    
    ```java
    // CookieUtils.java
    public static void addCookie(HttpServletResponse response, String name, String value, int maxAge) {
        try {
            String encodedValue = URLEncoder.encode(value, "UTF-8");
            Cookie cookie = new Cookie(name, encodedValue);
            cookie.setPath("/");
            cookie.setHttpOnly(false);
            cookie.setMaxAge(maxAge);
            response.addCookie(cookie);
        } catch (Exception e) {
            throw new RuntimeException("Failed to encode cookie", e);
        }
    }
    ```
    
3. CORS 설정을 통한 보안 강화
    
    ```java
    // SecurityConfig.java
    http
        .cors(corsCustomizer -> corsCustomizer.configurationSource(new CorsConfigurationSource() {
            @Override
            public CorsConfiguration getCorsConfiguration(HttpServletRequest request) {
                CorsConfiguration config = new CorsConfiguration();
                config.setAllowedOrigins(Collections.singletonList(frontendBaseUrl));
                config.setAllowedMethods(Collections.singletonList("*"));
                config.setAllowCredentials(true);
                config.setAllowedHeaders(Collections.singletonList("*"));
                config.setMaxAge(3600L);
                config.setExposedHeaders(Arrays.asList("Set-Cookie", "Authorization"));
                return config;
            }
        }));
    ```
    
4. CSRF 방어 및 세션 관리
    
    ```java
    // SecurityConfig.java
    // csrf disable
    http
        .csrf((auth) -> auth.disable());
    
    // 세션 설정 : stateless
    http
        .sessionManagement((session) -> session
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS));
    ```