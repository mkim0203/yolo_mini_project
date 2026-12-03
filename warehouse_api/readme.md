### Warehouse API

FastAPI 기반의 창고 관리 REST API 서비스입니다.

PostgreSQL과 연동하여 창고 및 상품 데이터를 관리하고, 프로젝트 내 다른 서비스에 업무 기능을 제공합니다.

**주요 기능**
- 창고 및 적재 공간 관리
- 상품 적재 및 반출 관리
- 적재 공간 상태 관리
- 상품 유통기한 관리
- 적재 및 반출 이력 조회

**기술 스택**
- Python
- FastAPI
- SQLAlchemy
- PostgreSQL

**API 문서**
- Swagger UI: `/swagger`

**실행**
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

## ORM 기준 테이블 생성
```bash
python test.py
```

## 로컬 테스트시 .env 생성후 테스트 진행
```
DB_HOST=localhost
DB_PORT=5432
DB_DATABASE=
DB_USER=
DB_PW=
```