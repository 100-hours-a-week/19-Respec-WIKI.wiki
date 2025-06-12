<h3>🔖 제목 추천</h3>
<ol>
<li><strong>AI 처리 병목 해결을 위한 비동기 아키텍처 도입</strong></li>
<li><strong>SQS 기반 비동기 처리 및 실시간 알림 설계 배경</strong></li>
<li><strong>AI 서버 확장성과 응답 속도 개선을 위한 구조 설계</strong></li>
<li><strong>웹소켓 + SQS 기반의 비동기 처리 아키텍처 도입 이유</strong></li>
<li><strong>고부하 환경 대응을 위한 AI 요청 처리 구조 전환</strong></li>
</ol>
<hr>
<h3>📌 기술 산정 이유</h3>
<p>기존 부하 테스트 결과, <strong>timeout을 60초로 설정</strong>했음에도 불구하고 <strong>AI 서버의 병목 및 지연</strong>으로 인해 <strong>1,000건 이상의 요청 처리 시 한계</strong>가 발생함.</p>
<p>이는 <strong>AI 서버가 아직 (처리 속도가 빠른 00 기술을 사용한) v1 버전</strong>임에도 발생했으며, 향후 <strong>v2에서는 LLM + OCR 기능이 추가되면서 처리 지연이 더욱 심화될 것</strong>으로 예상됨.</p>
<h3>❗ 문제 요약</h3>
<ul>
<li><strong>동기 처리 방식</strong>에서는 사용자 요청이 AI 서버 응답을 기다리는 동안 블로킹되어 전체 서비스 응답성이 저하됨.</li>
<li>특히 v2 AI 서버는 처리 시간이 더 길어질 가능성이 높아, 기존 구조로는 확장성과 안정성 확보가 어려움.</li>
</ul>
<hr>
<h3>✅ 개선 방향: 비동기 처리 + 실시간 알림</h3>
<ul>
<li>
<p>요청을 SQS 큐에 저장해 비동기 처리하고, Lambda를 통해 AI 서버에 전달</p>
</li>
<li>
<p>처리 완료 시, 웹소켓을 통해 사용자에게 실시간 알림(Notification) 전송</p>
</li>
<li>
<p>이미 채팅 기능을 위해 웹소켓 기반 인프라가 구축되어 있으며,</p>
<p>Redis를 활용해 여러 EC2 인스턴스 중 사용자가 연결된 인스턴스를 식별 가능</p>
</li>
</ul>
<hr>
<h3>⚖️ 기술 선택 고려</h3>

기술 | 장점 | 한계
-- | -- | --
Kubernetes Node 처리 | 자체 컨트롤 가능, 안정적 | GPU 노드 수 제한 → 수평 확장 어려움
SQS + Lambda (선택) | 큐 기반 확장성, 병렬 처리 용이 | 실시간 알림 시스템과의 연동 필요 (웹소켓 활용)


<hr>
<h3>⏱️ 부가 기능: 예상 처리 시간 안내</h3>
<ul>
<li><strong>SQS 자체로는 정확한 예상 시간 추정은 불가</strong>하지만,</li>
<li>다음과 같은 방식으로 <strong>예상 처리 시간 안내 기능 구현 가능</strong>:
<ol>
<li>SQS 큐의 대기열 길이 모니터링</li>
<li>최근 n개의 처리 시간 평균 계산 (예: Redis, DynamoDB 등 활용)</li>
<li><code>예상시간 = 큐 길이 × 평균 처리 시간</code> 방식으로 산정</li>
</ol>
</li>
</ul>
<blockquote>
<p>이 기능은 사용자에게 처리 지연에 대한 정보를 제공해, 기대치를 조정하고 만족도를 높이는 데 도움이 될 수 있음.</p>
</blockquote>
<hr>
<h3>🔚 결론</h3>
<ul>
<li><strong>SQS + Lambda를 기반으로 비동기 처리 구조 채택</strong></li>
<li>AI 서버가 처리 완료 시, Redis 기반 사용자 위치 식별 후 웹소켓으로 알림 전송</li>
<li><strong>예상 처리 시간 안내 기능</strong>까지 포함해 사용자 경험을 전반적으로 개선 가능</li>
</ul>
<!-- notionvc: b73d3e79-3f32-4ca8-aa8e-c38643e9d58d -->

