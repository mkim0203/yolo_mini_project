# AI 기반 식품 보관 창고 관리 시스템

AI 이미지 분류 기술과 LLM을 활용한 식품 보관 창고 관리 Mini Project입니다.

상품 이미지를 분석하여 식품 여부와 상품 유형을 분류하고, 창고의 적재 공간 및 유통기한 정보를 관리하는 시스템입니다. 또한 자연어 기반 Q&A를 통해 창고 데이터를 조회하고 업무를 처리할 수 있도록 구성했습니다.

## 1. 프로젝트 소개

식품 보관 창고의 적재, 반출, 재고 및 이력 관리를 목표로 합니다.

### 주요 기능

- 창고 및 적재 공간 관리
- 상품 이미지 기반 식품 / 비식품 분류
- 식품 유형 분류
- 적재 요청 및 반출 요청 관리
- 창고별 적재 현황 및 상태 모니터링
- 상품 유통기한 관리
- 적재 및 반출 이력 관리
- LLM 기반 자연어 질의응답
- Python Scheduler를 이용한 예약 작업 처리

![화면](docs/images/view-all.gif)

## 2. 시스템 구성

### 전체 아키텍처

```text
                   [Frontend]
                       |
             +---------+---------+
             |                   |
         [Warehouse API]    [LLM Service]
             |                   |
             |              [OpenAI API]
             |                   |
             +---------+---------+
                       |
                  [PostgreSQL]

[Scheduler] --------> [Warehouse API]
     |
     +---------------> [AI Service]
```

각 서비스는 독립적으로 실행할 수 있도록 분리했습니다.

### 디렉터리 구조

```text
yolo_mini_project/
│
├── DB_script/              # 데이터베이스 SQL 스크립트
│
├── view/                   # 웹 화면 관련 파일
│
├── warehouse_api/          # 창고 관리 REST API
│
├── warehouse_ai/           # 이미지 분류 AI 서비스
│
├── warehouse_llm/          # LLM 기반 질의응답 서비스
│
├── warehouse_schedule/     # Python 스케줄러
│
├── docker-compose.sample.yml
│
└── README.md
```

## 3. 주요 기술

| 구분 | 기술 |
|---|---|
| Backend | Python, FastAPI |
| AI | TensorFlow / Keras, 이미지 분류 모델 |
| LLM | OpenAI API |
| Database | PostgreSQL |
| DB 관리 | pgAdmin |
| Frontend | HTML, CSS, JavaScript |
| Scheduler | Python |
| Container | Docker, Docker Compose |

## 4. 주요 기능 설명

### 4.1 창고 관리

- 창고 및 적재 공간 정보 제공
- 창고별 적재 공간 관리
- 빈 공간, 사용 중, 점검 중 상태 확인
- 적재된 상품 정보 확인

### 4.2 AI 이미지 분류

상품 이미지를 입력받아 AI 모델을 통해 상품을 분류합니다.

- 식품 / 비식품 판별
- 식품 유형 분류
- 분류 결과 및 신뢰도 확인

AI 분류 결과를 활용하여 상품의 보관 가능 여부와 적재 처리에 활용합니다.

### 4.3 적재 및 반출 관리

- 상품 적재 요청
- 적재 요청 정보 및 분류 결과 확인. 수동 적재 지원
- 상품 반출 요청
- 상품 반출 목록 조회 및 반출 처리
- 유통기한 정보 관리
- 적재 및 반출 이력 관리

### 4.4 LLM 기반 Q&A

OpenAI API를 활용하여 자연어로 창고 데이터를 조회하고 업무를 요청할 수 있도록 구성했습니다.

예시:

- 현재 창고의 적재 현황을 알려줘.
- 유통기한이 지난 상품을 조회해줘.
- 특정 상품의 보관 위치를 알려줘.

LLM 서비스에서는 open ai 통하여 분석,  데이터 조회 및 업무 처리를 수행하는 기능을 제공합니다.
text-to-sql 활용하여 데이터 제공합니다.
필요에 따라 내부 규칙(룰)을 등록하여 룰 기준으로 응답을 지원합니다.

### 4.5 Scheduler

Python 기반 스케줄러를 별도 서비스로 구성하여 예약 작업을 처리합니다.

예시:

- 상품 적재 요청된 항목을 AI 분류 및 분류 결과에 따라 자동 적재 요청

## 5. 데이터베이스

PostgreSQL을 사용하여 창고 및 상품 정보를 관리합니다.

주요 관리 대상:

- 창고 정보
- 창고 적재 공간
- 적재 요청 정보
- 반출 요청 정보
- 적재 및 반출 이력


## 6. Docker 실행 환경

프로젝트는 Docker Compose를 이용하여 서비스를 구성할 수 있도록 작성했습니다.

### github clone 후 로컬 배포

1. GitHub 저장소 Clone

```bash
git clone https://github.com/mkim0203/yolo_mini_project.git
cd yolo_mini_project
```

2. `docker-compose.sample.yml`을 참고하여 실행용 Compose 파일을 준비합니다.

3. 데이터베이스 및 각 서비스에 필요한 환경변수를 설정합니다.

4. 학습된 keras 복사 /warehouse_ai/models

5. Docker Compose 실행

6. DB 작업
- DB에서 사용되는 프로지서, 함수, 기본값 생성 진행 /DB_script 참고
- DB 계정 추가 read_llm. 용도 llm에서 데이터 조회시 사용하는 계정 select 권한만 부여

```bash
docker compose up -d --build
```

> 주의: `docker-compose.sample.yml`의 `{{...}}` 항목은 실제 환경에 맞는 값으로 변경해야 합니다. 

![docker](docs/images/project-docker.png)

※ 테스트에 사용한 설정 및 학습된 model
- https://drive.google.com/file/d/1Sls1FVA-wMwVUWHnDoG15ltLMmJqv89D/view?usp=sharing 
- docker-compose.yml : 로컬테스트에 사용한 docker 컴포저 정보
- /models/vgg16_food_classifier.keras : food, non_food 구분 
- /models/vgg16_item_classifier.keras : 음식 종류 구분 

7. 화면 접근
웹
- https://mkim0203.github.io/yolo_mini_project
- 로컬 pc ip기준으로 api 호출 진행중. dns 추가하여 개선 예정.

Python 내장 서버 실행 
- 간이 서버 실행
```
# 1. HTML 파일이 있는 폴더로 이동
cd view

# 2. 5500번 포트로 간이 웹 서버 실행
python -m http.server 5500
```
- 브라우저에서 접근 localhost:5500

## 7. 향후 개선 사항

- AI 상품 분류 정확도 개선
- 오분류 데이터 수집 및 재학습 프로세스
- LLM Tool Calling 기반 업무 자동화 확대
- 사용자 권한 및 승인 기능
- 스케줄 작업 관리 및 실행 이력 개선

- 배포진행시 추가 설정 없이 자동화 개선


