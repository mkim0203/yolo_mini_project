### Warehouse 스케줄러

내부에 필요한 스케줄링 처리 진행

**주요 기능**
- 등록된 스케줄러 기준으로 수행

**서비스 연동**
- Warehouse AI
- Warehouse API

**기술 스택**
- Python
- apscheduler

**실행**
```bash
python main.py
```


# 스케줄링 처리

* 적재요청이 들어온 내용 조회하여 분류 작업 api에 요청
    1. warehouse api 적재요청 항목 조회
    2. warehouse ai 에 분류 요청
    3. 요청결과 warehouse api에 update 진행

## 로컬 테스트시 .env 생성후 테스트 진행
WAREHOUSE_API_URL=http://localhost:8000
WAREHOUSE_AI_URL=http://localhost:18000