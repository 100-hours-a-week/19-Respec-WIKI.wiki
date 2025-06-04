<html><head></head><body><h1>🧪 부하 테스트 상세 결과 보고서</h1>
<h2>📌 개요</h2>
<p>본 보고서는 스펙랭킹 서비스 MVP(V1)의 초기 배포 및 운영을 앞두고, 실제 사용자 트래픽을 시뮬레이션한 부하 테스트 결과를 상세히 정리한 문서입니다. 테스트는 주요 API 엔드포인트인 <code inline="">/api/specs/{specId}</code> (PUT)와 <code inline="">/api/users/{userId}</code> (GET)를 대상으로 진행되었으며, 각각의 요청에 대해 최대 동시 사용자 수, 처리량, 응답 시간, 병목 구간 등을 정량적으로 측정하여 성능 병목 지점을 파악하고 개선 방안을 제시합니다.</p>
<p>이번 테스트의 목적은 다음과 같습니다:</p>
<ul>
<li>
<p>스펙랭킹 MVP가 실사용 트래픽을 어느 수준까지 안정적으로 처리할 수 있는지 확인</p>
</li>
<li>
<p>인프라 구성의 병목 지점 및 소프트웨어 최적화 요소 도출</p>
</li>
<li>
<p>향후 3-tier 아키텍처, AI 모델 변경, 트래픽 증가에 따른 확장성 계획 수립의 기초자료 확보</p>
</li>
</ul>
<hr>
<h2>📌 공통 테스트 환경</h2>
<ul>
<li>
<p><strong>테스트 도구</strong>: Apache JMeter 5.x (GUI + CLI 모드 병행 사용)</p>
</li>
<li>
<p><strong>테스트 방식</strong>: 단일/다중 쓰레드 사용자 시뮬레이션, 시간 기반 응답 측정</p>
</li>
<li>
<p><strong>서버 환경</strong>:</p>
<ul>
<li>
<p><strong>Web/Backend 서버</strong>: AWS EC2 (ap-northeast-2, t3.medium)</p>
</li>
<li>
<p><strong>AI 서빙 서버</strong>: GCP Compute Engine (FastAPI 기반 OCR 및 추천 모델 처리)</p>
</li>
</ul>
</li>
<li>
<p><strong>백엔드 기술 스택</strong>:</p>
<ul>
<li>
<p>API: Spring Boot (PUT), FastAPI (GET)</p>
</li>
<li>
<p>데이터베이스: MySQL 8.x (단일 RDS 인스턴스)</p>
</li>
</ul>
</li>
<li>
<p><strong>네트워크 및 보안</strong>:</p>
<ul>
<li>
<p>TLS/HTTPS 통신 적용 (Nginx 리버스 프록시)</p>
</li>
<li>
<p>보안 그룹을 통한 외부 접근 제어</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>1️⃣ <code inline="">/api/specs/{specId}</code> PUT 요청</h2>
<h3>✅ 테스트 시나리오 및 설정</h3>
<ul>
<li>
<p><strong>요청 목적</strong>: 사용자 스펙 수정 요청</p>
</li>
<li>
<p><strong>스레드 수 (Users)</strong>: 100</p>
</li>
<li>
<p><strong>Ramp-up 기간</strong>: 1초 (짧은 시간에 집중 트래픽 유도)</p>
</li>
<li>
<p><strong>Loop Count</strong>: 1 (단발성 요청)</p>
</li>
<li>
<p><strong>Payload 구성</strong>: specId, 수정할 스펙 JSON 데이터 포함</p>
</li>
<li>
<p><strong>총 요청 수</strong>: 2,000건</p>
</li>
</ul>
<h3>📈 테스트 결과 요약</h3>

항목 | 측정 값
-- | --
평균 응답 시간 | 약 3초
최소 응답 시간 | 약 1초
최대 응답 시간 | 약 8초
처리량 (Throughput) | 약 75.6 req/sec
오류율 | 0.7% (약 14건)


<h3>🚨 병목 분석</h3>
<ul>
<li>
<p><strong>발생 시점</strong>: 전체 3000 요청이 동시에 전송되는 시점에서 응답 지연 시작</p>
</li>
<li>
<p><strong>시스템 자원 분석</strong>:</p>
<ul>
<li>
<p>EC2 인스턴스 CPU 사용률 95% 이상</p>
</li>
<li>
<p>네트워크 송수신 처리량 급격히 증가 (ENI 트래픽 최대치 근접)</p>
</li>
</ul>
</li>
<li>
<p><strong>원인 정리</strong>:</p>
<ul>
<li>
<p>단일 인스턴스 내에서 모든 요청을 처리하며 CPU 병목 발생</p>
</li>
<li>
<p>DB 연결 수 포화 상태로 인한 응답 지연</p>
</li>
</ul>
</li>
</ul>
<h3>⚙️ 개선 방안</h3>
<ul>
<li>
<p><strong>아키텍처 확장</strong></p>
<ul>
<li>
<p>AWS Application Load Balancer + Auto Scaling Group 구성</p>
</li>
<li>
<p>DB Connection Pool 확대 (e.g., HikariCP 설정 조정)</p>
</li>
<li>
<p>Read Replica 구성 및 조회 요청 분산</p>
</li>
</ul>
</li>
<li>
<p><strong>인스턴스 리소스 확장</strong></p>
<ul>
<li>
<p>EC2 사양을 <code inline="">t3.medium</code> → <code inline="">m6i.large</code>로 확장 (vCPU 증가 및 네트워크 향상)</p>
</li>
</ul>
</li>
<li>
<p><strong>3-tier 구조 도입</strong></p>
<ul>
<li>
<p>웹 계층 (Nginx), API 계층 (Spring/FastAPI), DB 계층 분리</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>📊 부하 테스트 시각화</h2>
<ul>
<li>
<p>JMeter Summary Report 및 Graph Results를 기반으로 아래와 같은 시각화 자료 첨부 예정:</p>
<ul>
<li>
<p>응답 시간 분포 히스토그램</p>
</li>
<li>
<p>시간대별 Throughput 변화</p>
</li>
<li>
<p>TPS(Time per second) 응답 수 변화 곡선</p>
</li>
<li>
<p>Error Rate 증가 지점 시계열 분석 그래프</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🔚 결론 및 다음 단계</h2>
<h3>📌 요약 정리</h3>
<ul>
<li>
<p>PUT 요청은 Nginx 설정값 한계에 따른 TLS 핸드쉐이크 병목 현상 발견</p>
</li>
<li>
<p>GET 요청은 단일 인스턴스의 자원 한계로 인한 전체 처리 성능 저하</p>
</li>
<li>
<p>응답 시간은 실사용 기준 허용 가능한 수준이나, 확장성 확보가 필수</p>
</li>
</ul>
<h3>✅ 다음 액션 플랜</h3>
<ol>
<li>
<p><strong>단기 과제 (즉시 조치)</strong></p>
<ul>
<li>
<p>Nginx <code inline="">worker_connections</code> 및 keep-alive 설정 반영</p>
</li>
<li>
<p>DB Pool 수 조정 및 세션 캐시 정책 도입</p>
</li>
<li>
<p>FastAPI 서버에서 Uvicorn 설정 튜닝 (workers 수 증가 등)</p>
</li>
</ul>
</li>
<li>
<p><strong>중기 과제 (V2 개발 이후)</strong></p>
<ul>
<li>
<p>AI 모델 교체에 따른 FastAPI 연산 부하 재측정 및 GPU 인프라 고려</p>
</li>
<li>
<p>Cloud Load Testing 툴 도입 (e.g., Locust, Artillery)</p>
</li>
<li>
<p>로그 기반 실시간 모니터링 시스템 연동 (CloudWatch + Grafana)</p>
</li>
</ul>
</li>
<li>
<p><strong>장기 과제 (서비스 안정화 및 상용화 준비)</strong></p>
<ul>
<li>
<p>3-tier 분산 아키텍처로 전환</p>
</li>
<li>
<p>Kubernetes 기반 오토스케일링 전략 수립 (EKS or GKE)</p>
</li>
<li>
<p>전체 서비스 CI/CD 파이프라인 내 부하 테스트 자동화 단계 포함</p>
</li>
</ul>
</li>
</ol>
<hr>
<blockquote>
<p>위 테스트 결과는 현재 인프라 기준의 정적 테스트 결과이며, 실제 운영에서는 캐시 전략, CDN 사용 여부, 외부 API 의존도 등에 따라 변동 가능성이 존재합니다. 테스트 시나리오 및 구성은 버전별로 지속적으로 보완되어야 합니다.</p>
</blockquote></body></html>