# 🗂️ V1 => V2 데이터베이스 마이그레이션 관리 문서

## 📌 목적
- DB 스키마 변경사항을 **버전 관리**하고, 협업 중 **일관성** 있게 배포하기 위함
- 일부는 **Liquibase 기반**, 일부는 **수작업(SQL 스크립트)** 방식으로 진행됨
- V1에서는 EC2 서버에 MySQL을 설치하여 진행했지만 V2에서 RDS로 전환하면서 DB 마이그레이션 작업이 필요했음
- 마이그레이션 과정에서 필요한 변경된 필드 및 삭제된 테이블 파악을 선행함



---
## 마이그레이션 방법 

### STEP 1. MySQL V1 dump V2 dump 생성 


### STEP 2. MySQL V2 버전으로 데이터베이스 생성



### STEP 3. dump 간 테이블/칼럼/제약조건 차이 수동 수정 작업


### STEP 4. V1 데이터 V2에 밀어넣기



📦 RDS
┣ 📂 changelogs
┃ ┣ 📜 db.changelog-master.yaml
┃ ┣ 📜 V1__init_schema.sql
┃ ┣ 📜 V2__add_user_table.sql
┗ 📂 manual
┣ 📜 manual_2025-06-25_add_index.sql



---

## 🛠️ 사용 방식

### 1. Liquibase 사용 (자동 적용)
- **파일 위치:** `db/changelogs/`
- **마스터 파일:** `db.changelog-master.yaml`
- **명령어 예시:**
```bash
# 로컬 DB에 적용
liquibase --changelog-file=db/changelogs/db.changelog-master.yaml update
작성 규칙:

V<버전번호>__<설명>.sql

--changeset 구문 혹은 include로 연결

2. 수작업 SQL (적용 불가하거나 예외적인 변경)
파일 위치: db/manual/

작성 규칙: manual_<날짜>_<간단설명>.sql

적용 방법: 운영 또는 스테이징 DB에서 직접 실행


-- manual_2025-06-25_add_index.sql
ALTER TABLE user ADD INDEX idx_user_email (email);