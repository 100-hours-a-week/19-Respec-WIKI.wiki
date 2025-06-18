
| 보안 그룹 이름            | Inbound (수신) 규칙                      | Outbound (송신) 규칙                                                            |
| ------------------- | ------------------------------------ | --------------------------------------------------------------------------- |
| **prod-bastion-sg** | - 전체 트래픽 허용 (`0.0.0.0/0`, All Ports) | - `prod-ec2-sg` (All)<br>- `prod-kafka-sg` (All)<br>- `prod-redis-sg` (All) |
| **prod-alb-sg**     | - 전체 (All) → 포트 `80`, `443` 허용       | - `prod-ec2-sg` → 포트 `80`, `443` 허용                                         |
| **prod-ec2-sg**     | - `prod-alb-sg` → 포트 `80`, `443`<br>  - `prod-bastion-sg` → 포트 `22`  | - `prod-rds-sg` → 포트 `3306`<br>- 전체(All) → 전체(All) *(추후 변경 예정)*             |
| **prod-consumer-sg**     | - 전체(All) → 전체(All) *(추후 변경 예정)*     | - 전체(All) → 전체(All) *(추후 변경 예정)*                                            
| **prod-redis-sg**   | - 전체(All) → 전체(All) *(추후 변경 예정)*     | - 전체(All) → 전체(All) *(추후 변경 예정)*                                            |
| **prod-kafka-sg**   | - 전체(All) → 전체(All) *(추후 변경 예정)*     | - 전체(All) → 전체(All) *(추후 변경 예정)*                                            |
| **prod-rds-sg**     | - `prod-ec2-sg` → 포트 `3306`          | - 없음                                                                        |
