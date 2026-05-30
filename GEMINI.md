# GEMINI.md — 업무 말투 변환기 프로젝트 지침

이 파일은 **업무 말투 변환기(BizTalk)** 프로젝트의 구조, 기술 스택, 개발 컨벤션 및 작업 가이드를 담고 있습니다. 모든 AI 어시스턴트는 이 지침을 최우선으로 준수해야 합니다.

---

## 1. 프로젝트 개요
**업무 말투 변환기**는 사용자가 입력한 일상적인 문장을 수신 대상(상사, 동료, 고객 등)에 맞는 적절한 비즈니스 언어로 자동 변환해주는 서비스입니다.

- **목적**: 비즈니스 커뮤니케이션 효율화 및 에티켓 준수 지원
- **주요 기술**: FastAPI(Backend), Vanilla JS(Frontend), Upstage Solar-Pro3(AI)
- **핵심 아키텍처**:
  `사용자 브라우저(HTML/JS)` ↔ `FastAPI 서버` ↔ `LangChain (Upstage Solar-Pro3)`

---

## 2. 기술 스택 및 의존성

### Backend
- **언어**: Python 3.11+
- **프레임워크**: FastAPI
- **AI 연동**: LangChain, `langchain-upstage`
- **모델**: Upstage Solar-Pro3
- **주요 패키지**: `uvicorn`, `python-dotenv`, `pydantic`

### Frontend
- **기술**: HTML5, CSS3, JavaScript (ES6+)
- **특이사항**: 외부 프레임워크(React, Vue 등)를 사용하지 않는 순수 웹 기술 지향

---

## 3. 디렉토리 구조
프로젝트는 다음과 같은 구조를 표준으로 합니다.

```text
biztalk_gemini_cli/
├── backend/                # 백엔드 소스 코드
│   ├── main.py             # 앱 진입점 및 CORS 설정
│   ├── routers/            # API 엔드포인트 라우터
│   ├── services/           # 비즈니스 로직 (AI 연동 등)
│   ├── prompts/            # 대상별 프롬프트 템플릿
│   ├── models/             # Pydantic 스키마
│   └── requirements.txt    # 백엔드 의존성
├── frontend/               # 프론트엔드 소스 코드
│   ├── index.html          # 메인 화면
│   ├── css/                # 스타일시트
│   └── js/                 # 클라이언트 로직
├── .env                    # API 키 관리 (Git 제외 필수)
├── .gitignore              # 버전 관리 제외 설정
├── PRD_업무말투변환기.md      # 상세 요구사항 명세서
└── 개요서_업무말투변환기.md     # 프로젝트 개요서
```

---

## 4. 빌드 및 실행 가이드

### 환경 설정
1. Python 가상환경 생성: `python -m venv venv`
2. 가상환경 활성화: `source venv/bin/activate` (Windows: `venv\Scripts\activate`)
3. 패키지 설치: `pip install -r backend/requirements.txt`
4. `.env` 파일 설정: `UPSTAGE_API_KEY` 필수 입력

### 실행 명령
- **Backend**: `uvicorn backend.main:app --reload --port 8000`
- **Frontend**: `frontend/index.html` 파일을 브라우저로 직접 실행하거나 Live Server 이용

---

## 5. 개발 원칙 (바이브 코딩 3원칙)

1. **완료 기준 정의**: 작업을 시작하기 전 PRD의 완료 체크리스트를 확인하고 범위 내에서만 구현합니다.
2. **조사 먼저, 구현 나중**: 새로운 라이브러리나 API 연동 시 최신 공식 문서(Context7 등 사용)를 먼저 파악한 후 코드를 작성합니다.
3. **버그 분석 우선**: 에러 발생 시 원인 분석을 먼저 수행하고 보고한 뒤 수정을 진행합니다.

---

## 6. 핵심 기능 및 API 명세

### 수신 대상 코드 (target_audience)
- `boss`: 상사 / 임원 (격식, 공손)
- `colleague`: 타팀 동료 (정중, 협조)
- `client`: 고객 / 외부 (친절, 신뢰)
- `team`: 팀 내 동료 (간결, 실무)

### API: POST `/api/convert`
- **Request Body**:
  ```json
  { "text": "원문 내용", "target_audience": "boss" }
  ```
- **Response Body**:
  ```json
  { "converted_text": "변환된 내용", "target_audience": "boss", "original_text": "원문 내용" }
  ```

---

## 7. 보안 주의사항
- `.env` 파일과 민감 정보는 절대 저장소에 커밋하지 않습니다.
- API 키 유출 방지를 위해 로그에 직접적인 키 값을 출력하지 않습니다.

---
### Source Code가 변경되거나 라이브러리 버전이 변경되면 반드시 @PRD_업무말투변환기.md 문서도 반드시 같이 업데이트 합니다. 
* 구현이 완료된 사항들은 완료 체크리스트에 모두 체크표시를 해서 완료되었음을 표시하세요.
