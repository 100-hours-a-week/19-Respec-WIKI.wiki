<h1>✅ Loki + Grafana Collector 서버 구성 요약 (Amazon Linux 2023 기준)</h1>
<h2>1️⃣ 디렉토리 준비</h2>
<pre><code class="language-bash">sudo mkdir -p /tmp/loki/index /tmp/loki/cache /tmp/loki/chunks /tmp/loki/compactor
sudo chown -R ec2-user:ec2-user /tmp/loki
</code></pre>
<hr>
<h2>2️⃣ Loki 바이너리 설치</h2>
<pre><code class="language-bash">wget https://github.com/grafana/loki/releases/download/v2.9.7/loki-linux-amd64.zip
unzip loki-linux-amd64.zip
chmod +x loki-linux-amd64
sudo mv loki-linux-amd64 /usr/local/bin/loki
</code></pre>
<hr>
<h2>3️⃣ Loki 설정파일 작성</h2>
<pre><code class="language-bash">sudo vim /etc/loki-config.yaml
</code></pre>
<pre><code class="language-yaml">auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  lifecycler:
    ring:
      kvstore:
        store: inmemory
  chunk_idle_period: 5m
  max_chunk_age: 1h
  chunk_retain_period: 30s

schema_config:
  configs:
    - from: 2022-01-01
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /tmp/loki/index
    cache_location: /tmp/loki/cache
    shared_store: filesystem
  filesystem:
    directory: /tmp/loki/chunks

compactor:
  working_directory: /tmp/loki/compactor
  shared_store: filesystem

limits_config:
  enforce_metric_name: false

chunk_store_config:
  max_look_back_period: 0s

table_manager:
  retention_deletes_enabled: true
  retention_period: 7d
</code></pre>
<hr>
<h2>4️⃣ Loki 실행</h2>
<pre><code class="language-bash">nohup loki -config.file=/etc/loki-config.yaml &gt; ~/loki.log 2&gt;&amp;1 &amp;
</code></pre>
<p>정상 확인:</p>
<pre><code class="language-bash">curl http://localhost:3100/ready
# → "ready" 또는 초기엔 "Ingester not ready"
</code></pre>
<hr>
<h2>5️⃣ Grafana 설치 및 실행</h2>
<pre><code class="language-bash">wget https://dl.grafana.com/oss/release/grafana-10.2.3-1.x86_64.rpm
sudo dnf install -y ./grafana-10.2.3-1.x86_64.rpm
sudo systemctl enable --now grafana-server
</code></pre>
<hr>
<h2>6️⃣ Grafana에서 Loki 연결</h2>
<ul>
<li>
<p>접속: <code inline="">http://&lt;EC2 Public IP&gt;:3000</code></p>
</li>
<li>
<p>로그인: <code inline="">admin / admin</code></p>
</li>
<li>
<p>Data Sources → Add → Loki</p>
</li>
<li>
<p>URL: <code inline="">http://localhost:3100</code></p>
</li>
<li>
<p>Save &amp; Test</p>
</li>
</ul>
<hr>
<h2>✅ 포트 열기 (보안그룹 설정)</h2>

포트 | 설명
-- | --
3100 | Loki 수신용 (Fluent Bit가 이 포트로 전송)
3000 | Grafana UI 접속용
22 | SSH 접속용 (개발자용)
