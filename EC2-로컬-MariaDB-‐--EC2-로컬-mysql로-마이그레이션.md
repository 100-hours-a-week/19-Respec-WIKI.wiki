<h1>✅ EC2 간 MariaDB → MySQL 마이그레이션 절차</h1>
<h3>🔹 환경</h3>
<ul>
<li>
<p><strong>Source</strong>: EC2 인스턴스에서 MariaDB 실행 중 (실데이터 있음)</p>
</li>
<li>
<p><strong>Target</strong>: 다른 EC2 인스턴스에서 MySQL 실행 중</p>
</li>
<li>
<p>데이터 손상 방지 및 검증 필요</p>
</li>
</ul>
<hr>
<h2>✅ 1. 사전 준비</h2>
<ul>
<li>
<p>두 EC2 간 접속을 위한 <code inline="">.pem</code> 키 준비</p>
</li>
<li>
<p>대상 EC2의 MySQL 접근 설정 완료 (<code inline="">포트</code>, <code inline="">계정</code>, <code inline="">비밀번호</code>, <code inline="">DB</code> 준비)</p>
</li>
<li>
<p>MySQL과 MariaDB 버전 간 호환성 확인 (일반적으로 <code inline="">mysqldump</code>로 문제 없음)</p>
</li>
</ul>
<hr>
<h2>✅ 2. 원본 데이터 백업 (Source EC2)</h2>
<pre><code class="language-bash">mysqldump -u root -p --all-databases --single-transaction --routines --events --triggers &gt; all_backup.sql
gzip all_backup.sql
</code></pre>
<blockquote>
<p><code inline="">--single-transaction</code>: 락 없이 일관된 백업<br>
<code inline="">--routines</code>, <code inline="">--events</code>, <code inline="">--triggers</code>: 함수, 이벤트, 트리거 포함</p>
</blockquote>
<hr>
<h2>✅ 3. 백업 파일 전송</h2>
<pre><code class="language-bash">scp -i /path/to/key.pem all_backup.sql.gz ec2-user@&lt;Target-Public-IP&gt;:/home/ec2-user/
</code></pre>
<blockquote>
<p>퍼블릭 IP 변경 주의 → <strong>탄력적 IP(EIP)</strong> 사용 권장</p>
</blockquote>
<hr>
<h2>✅ 4. 대상 서버에서 복원 (Target EC2)</h2>
<h3>1) 압축 해제</h3>
<pre><code class="language-bash">gunzip all_backup.sql.gz
</code></pre>
<h3>2) 첫 줄에 잘못된 구문 제거 (있을 경우)</h3>
<pre><code class="language-bash">head -n 1 all_backup.sql  # "\- ..." 같은 줄이 있다면
sed -i '1d' all_backup.sql
</code></pre>
<h3>3) 복원 실행</h3>
<pre><code class="language-bash">mysql -u sr_user -p'비밀번호' &lt; all_backup.sql
</code></pre>
<blockquote>
<p><code inline="">!</code>가 포함된 비밀번호는 <code inline="">'</code>로 감싸서 입력</p>
</blockquote>
<hr>
<h2>✅ 5. 데이터 확인 (Target EC2에서)</h2>
<pre><code class="language-bash">mysql -u sr_user -p

SHOW DATABASES;
USE your_db;
SHOW TABLES;
SELECT COUNT(*) FROM 주요_테이블;
</code></pre>
<blockquote>
<p>인덱스, 트리거, 프로시저 등도 함께 확인</p>
</blockquote>