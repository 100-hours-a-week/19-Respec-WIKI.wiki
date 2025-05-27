## ✅ 1. Fluent Bit 설치 (Amazon Linux 2023 기준)

```bash
# 공식 설치 스크립트 실행
curl https://raw.githubusercontent.com/fluent/fluent-bit/master/install.sh | sh
```

> 설치 후 binary 위치: `/opt/fluent-bit/bin/fluent-bit`
> 설정 파일 위치: `/etc/fluent-bit/fluent-bit.conf`

---

## ✅ 2. 로그 파일 예시

* `backend.log` : `/home/ec2-user/backend.log`
* `frontend.log` : `/home/ec2-user/frontend.log`

> 로그 파일은 미리 touch 해두거나 어플리케이션에서 자동 생성되도록 구성하세요.

---

## ✅ 3. Fluent Bit 설정 `/etc/fluent-bit/fluent-bit.conf`

```ini
[SERVICE]
    flush         5
    daemon        off
    log_level     info
    parsers_file  parsers.conf
    http_server   off

[INPUT]
    name              tail
    path              /home/ec2-user/backend.log
    tag               backend
    db                /var/log/flb_backend.db
    refresh_interval  5

[INPUT]
    name              tail
    path              /home/ec2-user/frontend.log
    tag               frontend
    db                /var/log/flb_frontend.db
    refresh_interval  5

[OUTPUT]
    name          loki
    match         backend
    host          {COLLECT_SERVER_PRIVATE_IP}
    port          3100
    labels        job=backend,host=backend-server
    line_format   json
    log_level     info

[OUTPUT]
    name          loki
    match         frontend
    host          {COLLECT_SERVER_PRIVATE_IP}
    port          3100
    labels        job=frontend,host=frontend-server
    line_format   json
    log_level     info

```

> `{COLLECT_SERVER_PRIVATE_IP}` 부분은 실제 Loki가 실행 중인 EC2의 프라이빗 IP로 교체하세요.

---

## ✅ 4. Fluent Bit 실행 및 확인

```bash
sudo systemctl start fluent-bit
sudo systemctl enable fluent-bit
sudo systemctl status fluent-bit
```

실시간 로그 보기:

```bash
journalctl -u fluent-bit -f
```

---

## ✅ 테스트

```bash
echo "✅ $(date) test log from backend" >> /home/ec2-user/backend.log
```

Grafana의 Loki Explore 탭에서 `{job="backend"}`로 확인 가능해야 합니다.

