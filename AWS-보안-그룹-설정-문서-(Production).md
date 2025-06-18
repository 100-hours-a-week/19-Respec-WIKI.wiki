
| 보안 그룹 이름            | Inbound (수신) 규칙                      | Outbound (송신) 규칙                                                            |
| ------------------- | ------------------------------------ | --------------------------------------------------------------------------- |
| **prod-bastion-sg** | - 전체 트래픽 허용 (`0.0.0.0/0`, All Ports) | - `prod-ec2-sg` (All)<br>- `prod-kafka-sg` (All)<br>- `prod-redis-sg` (All) |
| **prod-alb-sg**     | - 전체 (All) → 포트 `80`, `443` 허용       | - `prod-ec2-sg` → 포트 `80`, `443` 허용                                         |
| **prod-ec2-sg**     | - `prod-alb-sg` → 포트 `80`, `443`<br>  - `prod-bastion-sg` → 포트 `22`  | - `prod-rds-sg` → 포트 `3306`<br>- 전체(All) → 전체(All) *(추후 변경 예정)*             |
| **prod-consumer-sg**     | - 전체(All) → 전체(All) *(추후 변경 예정)*     | - 전체(All) → 전체(All) *(추후 변경 예정)*                                            
| **prod-redis-sg**   | - redis 6379 포트 10.0.0.0.16(vpc 내)     | - 전체(All) → 전체(All) *(추후 변경 예정)*                                            |
| **prod-kafka-sg**   | - kafka cluster- 9092 포트 10.0.0.0.16(VPC 내)/ zookeper- 2181포트(차후 주키퍼 분리 대비) 10.0.0.0.16(VPC 내)    | - 전체(All) → 전체(All) *(추후 변경 예정)*                                            |
| **prod-rds-sg**     | - `prod-ec2-sg` → 포트 `3306`          | - 없음                                                                        |
