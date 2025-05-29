# 🛠️ 2025-05-28 서버 장애 분석 보고서

## 1. 장애 개요

- **장애 발생 시간:** 2025년 05월 28일 11:20 (KST)
- **장애 증상:** EC2 인스턴스 SSH 접속 불가 및 서비스 중단
- **징후:** CloudWatch 지표(`disk_used_percent`, `mem_used_percent`)가 11:20부터 수집되지 않음
![image](https://github.com/user-attachments/assets/e8289b65-307e-4ac1-9781-ff786cda88f8)
![image](https://github.com/user-attachments/assets/9c96abbb-ab6a-4be6-a4b6-8a8c55f12612)

---

## 2. 초기 분석

### 2-1. 네트워크 및 보안 그룹 확인
- **22번 포트(SSH)** 허용 여부 확인 → ✅ 정상
- **상태 검사(Status Check)** 결과 → ✅ 정상
<img width="1619" alt="스크린샷 2025-05-28 오후 1 35 52" src="https://github.com/user-attachments/assets/f27a6773-4884-42a1-9b4c-55625989349f" />

### 2-2. EBS 상태 점검
- **CloudWatch 지표** 기준 I/O 이상 없음 → ✅ 정상
![image](https://github.com/user-attachments/assets/3f2fdc8e-ba6d-4eb1-bb7b-85ec68a15dd1)

---
## 3. 원인 분석을 위한 EBS 교체

### 3-1. 목적
- EBS 용량이 8GiB로 부족해 장애가 발생했을 가능성 고려
- 디스크 자체의 문제 여부를 확인하기 위한 테스트 목적의 교체

### 3-2. 조치 내용
- 2025년 5월 27일자 EBS 스냅샷을 기반으로 백업 디스크 생성
- 해당 디스크를 기존 EC2 인스턴스에 마운트 후 실행
- 서비스 정상 작동 확인 ✅ → EC2 자체의 손상이나 결함은 아닌 것으로 판단

### 3-3. 기존 EBS 재연결 실험
- 기존 EBS를 다시 연결해 인스턴스 기동
- 서비스 정상 작동 확인 ✅ → EBS 자체의 손상이나 결함은 아닌 것으로 판단

---
## 4. NGINX 로그 확인 (EBS 교체 후)

### 4-1. 로그 확인 시점
- EBS 교체 후 접근 가능한 상태가 된 기존 디스크에서 `/var/log/nginx/access.log` 확인

### 4-2. 확인된 로그 (요약)

```

156.233.190.236 - - \[28/May/2025:02:19:02 +0000] "GET /.env HTTP/1.1" 200 ...
156.233.190.236 - - \[28/May/2025:02:19:03 +0000] "POST / HTTP/1.1" 405 ...

```

- 장애 직전에 `.env` 파일에 대한 직접 접근 요청이 있었음
- 이어서 POST 요청 발생 (응답 코드: 405 Method Not Allowed)
- 요청 Body는 확인 불가하나, 민감 정보 노출 및 악성 요청 가능성 존재

---

## 6. 원인 분석 및 결론

- 백엔드 로그에서는 POST 요청을 기록하지 않아 정확한 원인 파악 불가
- `.env` 파일 노출 이후 POST 요청이 들어온 점으로 보아 **보안 위협 가능성 높음**

---

## 7. 대응 및 개선 조치

### 🔐 보안 강화

- `.env`, `.git`, `.php` 등 민감 경로에 대한 **NGINX 접근 차단 설정**
- WAF와 같은 자동 차단 기능 도입 검토

### 📈 모니터링 및 로깅

- **장애 발생 후 3시간 경과** 후에야 이상 감지 → 헬스체크 기반의 실시간 알람 시스템 도입 필요

---

## ✅ 결론

- 단순한 하드웨어, 네트워크, 디스크 문제는 아님이 확인됨
- `.env` 파일 노출 및 의심스러운 POST 요청 직후 장애 발생 → **보안 위협 가능성 높음**
- 외부의 다양한 요청들이 지속적으로 들어오고 있어, 전체적으로 **위험도가 높음**
- 보안 설정 강화, 실시간 알림 체계 정비가 시급히 필요함
<br>
<br>
<hr>

## 📄 2025년 5월 28일 01:00~02:59(UTC) 접속 로그  (한국 시간 기준: 2025년 5월 28일 10:00 ~ 11:59)

```
43.129.169.161 - - [28/May/2025:01:01:39 +0000] "HEAD /Core/Skin/Login.aspx HTTP/1.1" 301 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36" "-"
43.129.169.161 - - [28/May/2025:01:01:39 +0000] "HEAD /Core/Skin/Login.aspx HTTP/1.1" 200 0 "http://13.125.172.155:80/Core/Skin/Login.aspx" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36" "-"
185.218.84.7 - - [28/May/2025:01:01:55 +0000] "GET / HTTP/1.1" 301 169 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/90.0.4430.85 Safari/537.36 Edg/90.0.818.46" "-"
44.246.139.239 - - [28/May/2025:01:08:36 +0000] "GET / HTTP/1.1" 200 954 "-" "Mozilla/5.0 (iPhone; CPU iPhone OS 12_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 MicroMessenger/7.0.4(0x17000428) NetType/WIFI Language/zh_CN" "-"
91.236.116.242 - - [28/May/2025:01:08:36 +0000] "CONNECT google.com:443 HTTP/1.1" 400 157 "-" "-" "-"
44.246.139.239 - - [28/May/2025:01:10:17 +0000] "GET /manifest.js HTTP/1.1" 200 954 "-" "Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; BOLT/2.800) AppleWebKit/534.6 (KHTML, like Gecko) Version/5.0 Safari/534.6.3" "-"
44.246.139.239 - - [28/May/2025:01:10:17 +0000] "GET /static/js/main.9d1ec232.js HTTP/1.1" 200 352518 "-" "Mozilla/5.0 (Windows; U; WinNT4.0; en-US; rv:1.2b) Gecko/20021001 Phoenix/0.2" "-"
45.131.92.18 - - [28/May/2025:01:19:31 +0000] "GET /.env HTTP/1.1" 200 954 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.5845.140 Safari/537.36" "-"
45.131.92.18 - - [28/May/2025:01:19:33 +0000] "POST / HTTP/1.1" 405 559 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.5845.140 Safari/537.36" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /dns-query?dns=b-EBAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "POST /dns-query HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /dns-query?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /dns-query?dns=8fcBAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "POST /dns-query HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /dns-query?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /query?dns=isIBAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "POST /query HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /query?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:19 +0000] "GET /query?dns=S88BAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "POST /query HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /query?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /resolve?dns=-IIBAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "POST /resolve HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /resolve?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /resolve?dns=QTkBAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "POST /resolve HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /resolve?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /?dns=6ngBAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "POST / HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /?dns=6j8BAAABAAAAAAAAB2V4YW1wbGUDY29tAAABAAE HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "POST / HTTP/1.1" 405 157 "-" "Go-http-client/1.1" "-"
47.245.117.221 - - [28/May/2025:01:26:20 +0000] "GET /?name=example.com&type=A HTTP/1.1" 200 954 "-" "Go-http-client/1.1" "-"
188.166.16.179 - - [28/May/2025:01:29:16 +0000] "GET /admin/config.php HTTP/1.0" 301 169 "-" "Mozilla/5.0 (iPad; CPU OS 15_0 like Mac OS X) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/110.0.4579.87 Safari/537.36" "-"
128.90.81.176 - - [28/May/2025:02:01:29 +0000] "GET / HTTP/1.1" 301 169 "-" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
88.217.180.131 - - [28/May/2025:02:01:29 +0000] "GET / HTTP/1.1" 301 169 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/132.0.0.0 Safari/537.36 Edg/132.0.0.0" "-"
87.52.106.76 - - [28/May/2025:02:01:29 +0000] "GET / HTTP/1.1" 301 169 "-" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
128.90.81.176 - - [28/May/2025:02:01:46 +0000] "GET / HTTP/1.1" 301 169 "-" "Mozilla/5.0 (iPhone; CPU iPhone OS 18_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 THDConsumer/7.45.0.1 (iPhone;iOS 18.3.1)DID:" "-"
128.90.81.176 - - [28/May/2025:02:02:01 +0000] "GET /favicon.ico HTTP/1.1" 301 169 "-" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
128.90.81.176 - - [28/May/2025:02:02:02 +0000] "GET /favicon.ico HTTP/1.1" 200 26369 "http://specranking.net/favicon.ico" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
170.106.107.87 - - [28/May/2025:02:05:36 +0000] "GET / HTTP/1.1" 301 169 "-" "Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1" "-"
170.106.107.87 - - [28/May/2025:02:05:37 +0000] "GET / HTTP/1.1" 200 954 "http://www.specranking.net" "Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1" "-"
121.53.204.59 - - [28/May/2025:02:06:31 +0000] "GET /specranking_thumbnail.png HTTP/1.1" 200 897951 "https://specranking.net/specranking_thumbnail.png" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36" "-"
86.54.28.49 - - [28/May/2025:02:07:16 +0000] "GET / HTTP/1.1" 200 954 "-" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
86.54.28.49 - - [28/May/2025:02:07:17 +0000] "GET /static/js/main.9d1ec232.js HTTP/1.1" 200 352518 "https://specranking.net/" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
86.54.28.49 - - [28/May/2025:02:07:19 +0000] "GET /static/css/main.4bed05aa.css HTTP/1.1" 200 20624 "https://specranking.net/" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
86.54.28.49 - - [28/May/2025:02:07:19 +0000] "GET /api/specs?type=ranking&jobField=%EC%A0%84%EC%B2%B4&limit=4 HTTP/1.1" 200 1545 "https://specranking.net/" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
148.113.152.91 - - [28/May/2025:02:07:21 +0000] "GET /specranking_logo.png HTTP/1.1" 200 899702 "https://specranking.net/" "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36" "-"
103.180.179.184 - - [28/May/2025:02:18:28 +0000] "GET http://169.254.169.254/latest/meta-data/ HTTP/1.1" 200 954 "-" "-" "-"
156.233.190.236 - - [28/May/2025:02:19:02 +0000] "GET /.env HTTP/1.1" 200 954 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.5845.140 Safari/537.36" "-"
156.233.190.236 - - [28/May/2025:02:19:03 +0000] "POST / HTTP/1.1" 405 559 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.5845.140 Safari/537.36" "-"
```

<hr>
<h3>✅ 요약된 nginx 로그 (2025년 5월 28일 01:00~02:59 UTC → 한국 시간 10:00~11:59 KST)</h3>

시간 (UTC) | 시간 (KST) | IP 주소 | 메서드 | 경로 | 상태코드 | 비고
-- | -- | -- | -- | -- | -- | --
01:01:39 | 10:01:39 | 43.129.169.161 | HEAD | /Core/Skin/Login.aspx | 301, 200 | ASPX 접근 시도, 자동 스캐너 의심됨
01:01:55 | 10:01:55 | 185.218.84.7 | GET | / | 301 | 일반적인 접속 (Edge UA)
01:08:36 | 10:08:36 | 44.246.139.239 | GET | / | 200 | 모바일 브라우저 위챗 UA
01:08:36 | 10:08:36 | 91.236.116.242 | CONNECT | google.com:443 | 400 | 프록시 시도
01:10:17 | 10:10:17 | 44.246.139.239 | GET | /manifest.js | 200 | 웹앱 manifest
01:19:31~33 | 10:19:31~33 | 45.131.92.18 | GET/POST | /.env, / | 200, 405 | 민감 파일 노출 탐색, POST 시도
01:26:19~20 | 10:26:19~20 | 47.245.117.221 | GET/POST | /dns-query, /query, /resolve, /? | 200, 405 | DNS over HTTP 탐지 스캐닝
01:29:16 | 10:29:16 | 188.166.16.179 | GET | /admin/config.php | 301 | 관리자 경로 접근 시도
02:01:29~02:02:02 | 11:01:29~11:02:02 | 128.90.81.176 등 | GET | /, /favicon.ico | 301, 200 | 모바일 브라우저 접속
02:05:36~37 | 11:05:36~37 | 170.106.107.87 | GET | / | 301, 200 | iPhone 접속
02:07:16~19 | 11:07:16~19 | 86.54.28.49 | GET | /, /static/js, /api/specs | 200 | 정상 렌더링 요청
02:07:21 | 11:07:21 | 148.113.152.91 | GET | /specranking_logo.png | 200 | 정상 이미지 요청
02:18:28 | 11:18:28 | 103.180.179.184 | GET | http://169.254.169.254/... | 200 | 메타데이터 접근 시도 ⚠️
02:19:02~03 | 11:19:02~03 | 156.233.190.236 | GET/POST | /.env, / | 200, 405 | 민감 파일 및 루트 POST 시도
---


### 🔍 주요 포인트 정리

* **스캐닝/공격 시도**:

  * `/.env`, `/admin/config.php`, `/Core/Skin/Login.aspx` 접근은 **자동화된 스캐너의 흔한 탐색 경로**
  * `dns-query`, `resolve`, `meta-data` 등은 **봇 혹은 취약점 스캐너로 보임**
  * `Go-http-client/1.1` 및 `curl`, `http://169.254...` 접근은 **확실한 악의적 시도**

* **정상 접속**:
  * `/favicon.ico`, `/static/js`, `/api/specs?...`, `/specranking_logo.png` 등은 실제 유저 트래픽으로 판단됨
