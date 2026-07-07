# FolioFrame Deploy

포트폴리오 피드백 및 분석 플랫폼인 **FolioFrame v2** 프로젝트의 전체 인프라 배포 설정을 관리하는 레포지토리입니다. Docker와 Docker Compose를 기반으로 다중 컨테이너를 유기적으로 결합하여 배포 환경을 일관되게 관리합니다.

---

## 아키텍처 및 데이터 흐름

```
[외부 클라이언트] 
       │ (HTTP 80 / HTTPS 443)
       ▼
┌────────────────────────────────────────────────────────┐
│                      Nginx 웹 서버                     │
│                 (folioframe-nginx)                     │
└──────┬─────────────────────────────────────────────────┘
       │ (내부 프록시)
       ▼
┌────────────────────────────────────────────────────────┐
│                   Backend API 서버                     │
│                   (folioframe-api)                     │
└──────┬───────────────────────┬─────────────────────────┘
       │ (내부 통신)           │ (DB 쿼리)
       ▼                       ▼
┌──────────────┐        ┌──────────────┐
│  AI Worker   │        │  PostgreSQL  │
│(folioframe-ai)│        │(folioframe-postgres)
└──────────────┘        └──────────────┘
                               │ (캐시/세션)
                               ▼
                        ┌──────────────┐
                        │    Valkey    │
                        │(folioframe-valkey)
                        └──────────────┘
```

- **안전한 포트 격리**: PostgreSQL, Valkey, AI Worker, Backend API 서버는 호스트의 외부 포트에 노출되지 않고, 오직 Docker 내부 네트워크 내에서만 서로 통신합니다. 외부 클라이언트로부터 들어오는 모든 요청은 오직 **Nginx** 리버스 프록시만을 거쳐 보안 통제 하에 내부 서비스로 전달됩니다.
- **네트워크 공유**: 데이터베이스 인프라 구동 시 자동 생성되는 브릿지 네트워크(`folioframe-network`)를 애플리케이션 및 웹 서비스 컨테이너들이 공유하여 원활한 컨테이너 간 통신이 이루어집니다.

---

## 프로젝트 구조

```
FolioFrame_Deploy/
├── db/
│   ├── docker-compose.yml    # PostgreSQL(pgvector), Valkey 컨테이너 정의
│   └── .env.example          # 데이터베이스 관련 환경 변수 기본 템플릿
├── service/
│   ├── docker-compose.yml    # Nginx, Backend API, AI 컨테이너 정의
│   ├── .env.example          # 애플리케이션 관련 환경 변수 기본 템플릿
│   └── nginx/
│       └── conf.d/
│           ├── api.folioframe.kr.conf  # 가상 서버, 보안 헤더, Rate Limit 설정
│           ├── ssl.conf                # SSL/TLS 성능 및 호환성 공통 설정
│           └── upstream.conf           # 백엔드 upstream 주소 정의
└── README.md
```
- [db/docker-compose.yml](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/db/docker-compose.yml)
- [db/.env.example](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/db/.env.example)
- [service/docker-compose.yml](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/service/docker-compose.yml)
- [service/.env.example](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/service/.env.example)
- [service/nginx/conf.d/api.folioframe.kr.conf](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/service/nginx/conf.d/api.folioframe.kr.conf)
- [service/nginx/conf.d/ssl.conf](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/service/nginx/conf.d/ssl.conf)
- [service/nginx/conf.d/upstream.conf](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/service/nginx/conf.d/upstream.conf)

---

## 시작하기

### 요구사항
- Docker 20.10+
- Docker Compose V2

### 환경 변수 생성
배포를 시작하기 전 각 프로젝트 디렉토리 아래에 실 작동을 위한 `.env` 파일을 구성합니다.
```bash
# 데이터베이스 서버용 환경 변수 복제
cp db/.env.example db/.env

# 서비스 서버용 환경 변수 복제
cp service/.env.example service/.env
```
복사된 `.env` 파일 내부의 필수 암호, S3 API 키, Gemini API 키 및 JWT 시크릿 등을 실제 운영 환경에 맞춰 올바르게 수정해야 합니다.

### 배포 순서

> [!IMPORTANT]
> `service/docker-compose.yml`은 `db/docker-compose.yml`이 생성하는 `folioframe-network` 브릿지 네트워크를 `external` 옵션으로 참조합니다. 따라서 **반드시 데이터베이스 컨테이너들을 먼저 가동**해 네트워크가 활성화되도록 해야 합니다.

#### 1단계: 데이터베이스 배포
```bash
cd db
docker compose up -d
```
- **PostgreSQL**: `pgvector/pgvector:pg17` 이미지 기반 벡터 연산 지원 RDBMS 구동 (내부 포트 `5432`)
- **Valkey**: `valkey/valkey:9.0-alpine` 이미지 기반 Redis 호환 캐시 인프라 구동 (내부 포트 `6379`)

#### 2단계: 애플리케이션 및 웹 서버 배포
```bash
cd ../service
docker compose up -d
```
- **Nginx**: 리버스 프록시 및 SSL 종단 처리 구동 (외부 포트 `80`, SSL 적용 시 `443`)
- **Backend API**: Spring Boot 기반 API 구동 (내부 포트 `8080`, 외부 차단)
- **AI Worker**: FastAPI 및 Gemini 기반 첨삭 API 구동 (내부 포트 `8000`, 외부 차단)

---


## 환경 변수 (Environment Variables) 명세

구동에 필요한 필수 및 선택 옵션들이 정의된 `.env` 변수의 상세 내역입니다.

### 데이터베이스 인프라 설정 ([db/.env.example](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/db/.env.example))

| 환경 변수명 | 설명 및 용도 | 기본값 / 예시 |
| :--- | :--- | :--- |
| `POSTGRES_USER` | PostgreSQL 시스템 루트 사용자 명칭 | `folioframe` |
| `POSTGRES_PASSWORD` | PostgreSQL 인스턴스의 강력한 보안 패스워드 | `change_me_strong_password` |
| `POSTGRES_DATABASE` | 초기 자동 생성될 데이터베이스 이름 | `folioframe_db` |
| `POSTGRES_PORT` | 호스트 환경과 바인딩될 PostgreSQL 서비스 포트 | `5432` |
| `REDIS_PASSWORD` | Valkey 인메모리 데이터 저장소 접근 암호 | `change_me_strong_password` |
| `REDIS_PORT` | 호스트 환경과 바인딩될 Valkey 서비스 포트 | `6379` |

### 서비스 서버 설정 ([service/.env.example](file:///c:/Users/FAS/Desktop/FolioFrame_Deploy/Deploy/service/.env.example))

| 환경 변수명 | 설명 및 용도 | 기본값 / 예시 |
| :--- | :--- | :--- |
| `DOCKER_USERNAME` | Docker Hub 이미지 풀을 수행할 계정명 | `your_dockerhub_username` |
| `DOCKER_IMAGE_TAG` | 배포 시 빌드/참조할 타겟 도커 이미지 태그 | `latest` |
| `API_PORT` | Spring Boot 애플리케이션 컨테이너 내부 포트 | `8080` |
| `AI_PORT` | FastAPI AI Worker 컨테이너 내부 포트 | `8000` |
| `DB_URL` | API 서버가 DB에 연결하기 위한 JDBC URL | `jdbc:postgresql://postgres:5432/folioframe_db` |
| `DB_USERNAME` | API 서버의 데이터베이스 연결 계정명 | `folioframe` |
| `DB_PASSWORD` | API 서버의 데이터베이스 연결 비밀번호 | `change_me_strong_password` |
| `REDIS_HOST` | API 서버의 Valkey 접근 호스트명 (도커 컨테이너명) | `valkey` |
| `REDIS_PORT` | API 서버의 Valkey 접근 포트 | `6379` |
| `REDIS_PASSWORD` | API 서버의 Valkey 접근용 인증 비밀번호 | `change_me_strong_password` |
| `GOOGLE_CLIENT_ID` | 소셜 로그인을 처리하기 위한 Google OAuth ID | `your_google_client_id.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET`| 소셜 로그인을 처리하기 위한 Google OAuth Secret | `your_google_client_secret` |
| `JWT_SECRET` | 세션/인증 검증용 JWT 토큰 서명 키 | (최소 256비트 이상의 고유 시크릿 문자열) |
| `JWT_ACCESS_EXPIRATION` | Access Token의 만료 시간 설정 (밀리초) | `3600000` (1시간) |
| `JWT_REFRESH_EXPIRATION`| Refresh Token의 만료 시간 설정 (밀리초) | `604800000` (7일) |
| `AWS_ACCESS_KEY` | S3 파일 업로드를 수행할 AWS IAM User Key ID | `your_aws_access_key_id` |
| `AWS_SECRET_KEY` | S3 파일 업로드를 수행할 AWS IAM User Secret Key | `your_aws_secret_access_key` |
| `AWS_REGION` | 파일이 관리되는 AWS S3 스토리지 리전 | `ap-northeast-2` |
| `AWS_S3_BUCKET` | 포트폴리오 원본/가공 자산이 업로드될 S3 버킷명 | `your_s3_bucket_name` |
| `AWS_S3_PRESIGNED_URL_EXPIRATION` | Presigned URL 발급 유효 만료 시간 (초) | `3600` (1시간) |
| `AI_SERVICE_BASE_URL`| API 서버에서 AI 서버를 참조할 내부 도메인 주소 | `http://ai:8000` |
| `GEMINI_API_KEY` | AI 첨삭/피드백 연동을 위한 Google Gemini API Key | `your_gemini_api_key` |
| `GEMINI_MODEL` | 인스턴스 피드백 생성 시 타겟팅할 LLM 모델명 | `gemini-2.5-flash` |
| `AI_SERVICE_API_KEY` | Backend ↔ AI Worker 간 보안 검증용 공유 인증키 | `change_me_shared_secret_between_be_and_ai` |
