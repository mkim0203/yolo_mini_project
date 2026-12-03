### Warehouse 이미지 분류

분류 요청은 REST API로 요청받고 처리 결과를 전달합니다.

**주요 기능**
이미지 분류 요청 받으면 이미지 정보를 가지고 학습된 정보로 분류를 진행합니다.
- 1차 분류 음식/비음식 구분
- 2차 분류 음식 분류(과일/체소,고기 등)

**기술 스택**
- Python
- FastAPI
- tensorflow

**API 문서**
- Swagger UI: `/swagger`

**실행**
```bash
uvicorn main:app --host 0.0.0.0 --port 18000
```


## 학습한 keras를 아래 위치에 복사후 로컬 테스트 또는 docker 이미지 생성하세요.
- 음식 구분 : ./models/vgg16_food_classifier.keras
- 음식 분류 : ./models/vgg16_item_classifier.keras
