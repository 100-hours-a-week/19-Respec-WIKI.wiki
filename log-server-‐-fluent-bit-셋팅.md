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
    flush        1
    daemon       Off
    log_level    info
    parsers_file parsers.conf
    plugins_file plugins.conf
    http_server  Off
    http_listen  0.0.0.0
    http_port    2020

[INPUT]
    Name              tail
    Path              /home/ec2-user/backend.log
    Tag               backend
    DB                /var/log/flb_backend.db
    Refresh_Interval  5

[INPUT]
    Name              tail
    Path              /home/ec2-user/frontend.log
    Tag               frontend
    DB                /var/log/flb_frontend.db
    Refresh_Interval  5

[OUTPUT]
    Name   loki
    Match  backend
    Host   <Loki 서버 IP>
    Port   3100
    Labels job="backend",hostname="ec2"

[OUTPUT]
    Name   loki
    Match  frontend
    Host   <Loki 서버 IP>
    Port   3100
    Labels job="frontend",hostname="ec2"
```

> `<Loki 서버 IP>` 부분은 실제 Loki가 실행 중인 EC2의 프라이빗 IP로 교체하세요.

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

