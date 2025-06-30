<h2>🧭 문제 요약</h2>
<p>프론트엔드에서 백엔드(Spring)로 파일 전송 요청을 수행하던 중,
브라우저 콘솔에 <strong>CORS 관련 에러 메시지</strong>가 발생함.</p>
<hr>
<h2>🔍 증상</h2>
<ul>
<li>특정 API 요청(<code>/api/resume/analysis</code>) 시 브라우저에 CORS 오류 메시지 발생</li>
<li>요청 본문은 파일 업로드 형태로, 크기가 크거나 HTML/XSS-like 콘텐츠가 포함됨</li>
<li>Spring 서버에는 해당 요청이 도달하지 않음</li>
</ul>
<hr>
<h2>🤔 문제 발생 당시의 판단 과정</h2>
<ul>
<li>특정 API 요청에서 브라우저 콘솔에 <strong>CORS 오류</strong>가 발생함</li>
<li>동일한 도메인, 동일한 인증/헤더 구성임에도 일부 요청만 실패함</li>
<li>정상적으로 동작한 요청 예시:
<ul>
<li><code>GET /api/specs</code> → ✅ 응답 정상</li>
</ul>
</li>
<li>반면, 다음과 같은 요청에서는 <strong>CORS 오류가 발생</strong>함:
<ul>
<li><code>PUT /api/users</code> → 이미지 전송 (multipart/form-data)</li>
<li><code>POST /api/resume/analysis</code> → 이력서 전송 (multipart/form-data)</li>
</ul>
</li>
</ul>
<blockquote>
<p>당시에는 요청 경로, HTTP 메서드, 헤더 구성이 모두 동일한 상황에서 특정 요청만 실패했기 때문에</p>
<p>단순한 CORS 설정 문제인지, 브라우저 캐시 문제인지, 혹은 다른 원인인지 <strong>정확한 판단이 어려웠음</strong></p>
</blockquote>
<ul>
<li>특히 에러가 발생한 요청들은 공통적으로 <strong>multipart/form-data 형식</strong>을 사용하고 있었음</li>
<li>더불어 해당 요청들은 <strong>백엔드(Spring) 로그에 아예 기록되지 않아</strong>, <strong>요청이 서버에 도달하기 전 단계에서 차단되고 있는 것</strong>으로 판단됨</li>
<li>이에 따라 전체 요청 흐름을 추적(Trace)해 보기로 함</li>
</ul>
<hr>
<h2>📡 요청 흐름 구조</h2>
<pre><code>User → Client (Browser) → ALB → WAF → EC2 (Spring Server)
</code></pre>
<ul>
<li>우선적으로 요청이 ALB까지는 갔는지 확인할 필요가 있었고, <strong>ALB의 Access 로그를 S3에서 확인</strong>하여 해당 요청이 실제로 ALB까지 도달했는지 확인하기로 함</li>
</ul>
<hr>
<h2>📄 ALB 로그</h2>
<pre><code>h2 2025-06-23T07:29:33.022065Z 
app/specranking-prod-alb/f364a337d8737b89 
211.244.225.211:59090 
- -1 -1 -1 
403 - 
17220 591 
&quot;POST &lt;https://api.specranking.net:443/api/resume/analysis&gt; HTTP/2.0&quot; 
&quot;Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/133.0.0.0 Safari/537.36&quot; 
TLS_AES_128_GCM_SHA256 TLSv1.3 
arn:aws:elasticloadbalancing:ap-northeast-2:115313776476:targetgroup/specranking-be-tg/03a99522b9ef04b4 
&quot;Root=1-6859025d-5b6ff5f66e6151ff444ea5c7&quot; 
&quot;api.specranking.net&quot; 
&quot;session-reused&quot; 
-1 
2025-06-23T07:29:33.009000Z 
&quot;waf&quot; 
&quot;-&quot; &quot;-&quot; &quot;-&quot; &quot;-&quot; &quot;-&quot; &quot;-&quot; 
TID_ed5f48fa749fc64883d4e682f70e44aa
</code></pre>
<hr>
<h2>📌 ALB 로그 요약 (중요 항목)</h2>

항목 | 값
-- | --
🔹 요청 시간 | 2025-06-23T07:29:33.022065Z
🔹 클라이언트 IP | 211.244.225.211
🔹 요청 메서드 | POST
🔹 요청 URL | https://api.specranking.net/api/resume/analysis
🔹 응답 코드 | 403 (Forbidden)
🔹 차단 원인 | WAF
🔹 User-Agent | Chrome 133 on macOS
🔹 TLS 프로토콜 | TLSv1.3 (TLS_AES_128_GCM_SHA256)
🔹 Target Group | specranking-be-tg/03a99522b9ef04b4
🔹 Trace ID | Root=1-6859025d-5b6ff5f66e6151ff444ea5c7
🔹 트랜잭션 ID | TID_ed5f48fa749fc64883d4e682f70e44aa


<p>📌 <strong>요약 분석</strong>:</p>
<ul>
<li>WAF(Web Application Firewall)에 의해 차단됨.</li>
<li>클라이언트가 <code>POST /api/resume/analysis</code> 요청 시도했으나, ALB 에 도달한 후 백엔드로 전달되지 않고 WAF에서 403으로 응답함.</li>
<li>Spring 서버에는 아무 요청도 도달하지 않았을 가능성이 높음.</li>
</ul>
<hr>
<h2>🚨 Sampled Request 분석 결과</h2>
<p>WAF 콘솔 → Web ACL → <strong>Sampled Requests</strong> 탭에서 확인한 결과:</p>
<pre><code>Rule: AWS-AWSManagedRulesCommonRuleSet
Statement: CrossSiteScripting_BODY
Final Action: BLOCK
</code></pre>
<ul>
<li><strong>WAF의 CommonRuleSet에서 기본적으로 활성화된 서브룰이 차단</strong>:
<ul>
<li><code>SizeRestrictions_BODY</code>: Body 크기 제한</li>
<li><code>CrossSiteScripting_BODY</code>: XSS 패턴 탐지</li>
</ul>
</li>
</ul>
<hr>
<h2>✅ 해결 방법</h2>
<ol>
<li>WAF 콘솔에서 문제 요청 확인 (<code>Sampled Requests</code>)</li>
<li>차단된 서브룰(<code>CrossSiteScripting_BODY</code>, <code>SizeRestrictions_BODY</code>) 식별</li>
<li>기존 Rule을 제거하고, <strong>다음과 같이 예외 처리하여 재등록</strong>:</li>
</ol>
<pre><code class="language-json">&quot;ExcludedRules&quot;: [
  { &quot;Name&quot;: &quot;SizeRestrictions_BODY&quot; },
  { &quot;Name&quot;: &quot;CrossSiteScripting_BODY&quot; }
]
</code></pre>
<ol>
<li><code>AWS-AWSManagedRulesCommonRuleSet</code>을 다시 추가하면서 위 설정을 반영</li>
</ol>
<hr>
<h2>💡 참고 및 정리</h2>
<ul>
<li><strong>브라우저는 실제 WAF/네트워크 차단도 CORS 에러처럼 보일 수 있음</strong></li>
<li>요청이 서버에 도달하지 않으면 CORS 문제가 아닐 가능성이 높음</li>
<li>이 경우 반드시:
<ul>
<li>WAF Sampled Requests</li>
<li>ALB Access 로그</li>
<li>백엔드 로그(없는 경우도 중요한 단서)를 함께 확인해야 정확한 원인 파악 가능</li>
</ul>
</li>
</ul>
<!-- notionvc: 24722599-ebec-4a1d-b404-6a35bb0ba4f3 -->