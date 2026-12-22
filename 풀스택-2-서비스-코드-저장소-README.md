## 1. 저장소 정보

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 지능형 문서 요약 및 딜리버리 앱 — CS 위클리 (쇼핑몰 CS 처리 시스템) |
| 팀명 | 3조 존배 |
| 저장소 URL | 앱: https://github.com/johnbae7/cs-weekly · 인프라: https://github.com/johnbae7/cs-weekly-infra |
| 주요 브랜치 | main (배포 기준). 작업은 기능 브랜치(feat/…, k8s/…)에서 하고 PR로 머지, main 직접 push 금지 |
| 팀원 및 담당 | 풀스택(팀장): 기획 총괄, 화면 · 서버 · DB 구현, 자동 시험 / 풀스택: 기획, 화면 · 서버 구현, 메일 발신 설정 / 인프라: 클러스터, https, 자동 배포, 모니터링 / 보안: 위협 모델링, 공격 검증 · 재검증, 보안 관제 |

## 2. 서비스 소개

쇼핑몰 CS팀이 매주 상담기록 파일(CSV·엑셀)을 올리면, 서버가 지표를 집계하고 판정 규칙·위험도로 이슈를 찾으며, AI(Claude)가 요약과 근거 문장을 써서 주간 보고서를 만든다. 위험한 주는 CS팀장이 검토·승인한 뒤, 일반 주는 자동으로 게시하고(2트랙) 수신 그룹에 링크 메일을 보낸다. 수신자의 열람 여부와 담당 부서의 이슈 조치 결과까지 기록해 보고 이후의 처리 과정을 추적한다.

## 3. 기술 스택 및 디렉터리 구조

| 구분 | 사용 기술 |
|---|---|
| 백엔드 | Python 3.11, FastAPI, SQLAlchemy 2.0, Alembic, pandas · openpyxl, Jinja2, PyJWT · bcrypt |
| 프론트엔드 | React 18, Vite 5, React Router 6, Zustand, Recharts (빌드 결과는 Nginx로 제공) |
| 데이터베이스 | PostgreSQL 18 (배포: 온프레미스 + Tailscale + TLS, 개발: 로컬 PostgreSQL) |
| AI 모델 | Anthropic Claude API (요약 · 설명 문장만 생성, 판정 · 위험도는 코드 수식) |

```text
cs-weekly/
├── backend/          # FastAPI 서버
│   ├── app/          # routers(API) · services(집계 · 판정 · AI 호출 · 메일) · models · schemas · templates(메일)
│   ├── migrations/   # Alembic 마이그레이션
│   ├── scripts/      # 시드 계정, 가상 데이터 넣기, 권한 설정, 개인정보 정리
│   └── tests/        # pytest (정상 · 권한 오류 · 상태 오류)
├── frontend/         # React 화면 (src/), Nginx 설정, Dockerfile
├── data/             # 가상 상담 데이터 (samples/, year2026/ 52주)
├── security/         # 위협 모델, 공격 시나리오(YAML), 검증 결과서 · 결과 CSV, 결과 정리 스크립트
├── docs/             # PRD, 인프라 · 보안 협의 문서(contract.md)
├── .github/workflows # CI: backend-ci, frontend-ci, secret-scan, build-images
└── .env.example      # 환경 변수 예시 (실제 값 없음)
```

## 4. 실행 방법

#### ① 사전 준비

- Python 3.11, Node 24, PostgreSQL (로컬)
- 개발 DB와 시험 DB 생성: createdb cs_weekly, createdb cs_weekly_test
- DB 계정 2개: 소유자 계정(마이그레이션 · 시드 전용), 앱 계정 cs_app(SELECT · INSERT · UPDATE만)

#### ② 환경 변수(cp .env.example .env 후 값 입력, 전체 목록은 .env.example)

| 변수명 | 설명 | 예시 값 |
|---|---|---|
| DATABASE_URL | 앱 계정 DB 연결 (서버 실행용) | postgresql+psycopg://cs_app:&lt;비밀번호>@localhost:5432/cs_weekly |
| MIGRATION_DATABASE_URL | 소유자 계정 DB 연결 (마이그레이션 · 시드용) | postgresql+psycopg://&lt;소유자>@localhost:5432/cs_weekly |
| TEST_DATABASE_URL · TEST_MIGRATION_DATABASE_URL | pytest 전용 DB | DB 이름만 cs_weekly_test |
| JWT_SECRET | 토큰 서명 키 (비어 있으면 서버가 시작되지 않음) | python -c "import secrets; print(secrets.token_hex(32))" 결과 |
| LLM_PROVIDER_ORDER | AI 호출 순서 (로컬 화면 확인은 mock) | claude |
| CLAUDE_MODEL | 사용 모델명 | Claude 모델명 |
| ANTHROPIC_API_KEY | Claude API 키 | 실제 키는 기재하지 않음 |
| MAIL_PROVIDER | 메일 방식 (smtp 또는 console) | 로컬 console |
| MAIL_FROM · SMTP_USER · SMTP_PASSWORD | Gmail 발신 주소 · 앱 비밀번호 | 실제 값은 기재하지 않음 |
| APP_BASE_URL | 접속 주소 (메일 링크 · 로그인 유지 검사에 사용) | http://localhost:5173 |
| SEED_PASSWORD | 시드 계정 공통 비밀번호 | 실제 값은 기재하지 않음 |

> ※ 실제 Secret은 저장소에 포함하지 않고 .env.example에는 예시 값만 기재합니다. 배포 환경에서는 AWS Parameter Store → Kubernetes Secret으로 넣습니다.

#### ③ 설치 및 실행

```bash
# 백엔드 (터미널 1)
cd backend
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
alembic upgrade head                                   # 테이블 생성
CS_APP_PASSWORD=<앱 계정 비밀번호> python -m scripts.apply_roles --password-env CS_APP_PASSWORD
python -m scripts.seed                                 # 테스트 계정 6개 + 수신자 3개
python -m scripts.load_samples                         # 가상 상담 데이터
uvicorn app.main:app --reload --port 8000

# 프론트엔드 (터미널 2)
cd frontend
npm install
npm run dev                                            # http://localhost:5173 (/api는 8000으로 전달)
```

#### ④ 실행 확인

```bash
curl http://localhost:8000/health
curl http://localhost:8000/health/ready
```

```json
{"status": "ok"}
{"status": "ready", "db": "ok"}
```

/health는 서버 프로세스만 확인하고, /health/ready는 DB 연결까지 확인합니다. DB에 연결되지 않으면 503과 {"status": "not_ready", "db": "unavailable"}을 돌려줍니다.

## 5. 서비스 사용 방법

로그인 → 상담기록 업로드 → 보고서 생성 요청 → (1트랙) 팀장 검토 · 수정 → 승인/반려 → 게시 · 링크 메일 전달 → 열람 · 전달 이력 확인 → 이슈 조치

| 기능 | 사용 방법 | 화면 |
|---|---|---|
| 문서 업로드 | 작성자 로그인 → 업로드 화면 → CSV · XLSX 선택 → 기간 · 행 수 · 개인정보 검사 결과 확인 (최대 5MB · 5,000행) | 아래 ① |
| 보고서 생성 요청 | 업로드 선택 → 비교 기준 · 추가 요청(선택) · 팀장 검토 요청(선택) → 생성 → 상태가 '생성 중'에서 '팀장 검토 대기' 또는 '자동 게시'로 바뀌는지 확인 | 아래 ② |
| 보고서 검토 · 승인 | 팀장 로그인(메일 인증 코드) → 검토 대기 보고서 열기 → 판정 사유 · 위험도 · 근거 상담ID 확인 → AI 문장 수정 → 승인 또는 반려(사유 필수) | 아래 ③ |
| 보고서 전달 | 승인 · 자동 게시 시 수신 그룹 허용 목록으로 링크 메일 자동 발송 → 보고서 상세에서 전달 이력(시각 · 수신자 · 성공/실패) · 열람 현황 확인 → 실패 시 재전달, 미열람자 재알림 | 아래 ④ |

#### 실행 화면

그림을 선택하면 원본 크기로 확인할 수 있습니다.

**① 문서 업로드**

[![업로드 화면](https://github.com/user-attachments/assets/4cdba1f9-464a-4b08-89d0-ef307762cc94)](https://github.com/user-attachments/assets/4cdba1f9-464a-4b08-89d0-ef307762cc94)

**② 보고서 생성 요청**

[![보고서 목록 화면](https://github.com/user-attachments/assets/bc7b1b27-9a1e-48ab-8c90-9de349c0efd2)](https://github.com/user-attachments/assets/bc7b1b27-9a1e-48ab-8c90-9de349c0efd2)

[![보고서 상세 화면](https://github.com/user-attachments/assets/fd96f749-0822-4a93-a8d7-bdb5e68439ed)](https://github.com/user-attachments/assets/fd96f749-0822-4a93-a8d7-bdb5e68439ed)

**③ 보고서 검토 · 승인**

[![보고서 상세 (검토) 화면](https://github.com/user-attachments/assets/dba3efbc-b573-4f46-b281-258957114ce4)](https://github.com/user-attachments/assets/dba3efbc-b573-4f46-b281-258957114ce4)

**④ 보고서 전달**

[![전달 이력 · 열람 현황 화면](https://github.com/user-attachments/assets/7bfd55db-dc71-4702-a8cf-99db83feeccb)](https://github.com/user-attachments/assets/7bfd55db-dc71-4702-a8cf-99db83feeccb)

- [x] 역할에 맞는 화면이 표시되고, 승인되지 않은 보고서는 전달되지 않습니다. (승인 전 전달 요청은 서버가 409로 거부)
- 테스트 계정: python -m scripts.seed로 생성, 비밀번호는 모두 SEED_PASSWORD

| 이메일 | 역할 |
|---|---|
| uploader1@example.com, uploader2@example.com | 작성자 |
| reviewer@example.com | 검토자 (CS팀장) |
| recipient.cs@example.com / recipient.ops@example.com / recipient.exec@example.com | 수신자 (CS팀 / 상품 · 물류 / 경영진) |

## 6. 테스트 실행 방법

```bash
cd backend
pytest                                   # 시험 DB(TEST_*)에서만 실행, LLM · 메일은 가짜로 대체되어 외부로 나가지 않음
ruff check app scripts tests migrations  # 코드 검사

cd ../frontend
npm test                                 # 화면 쪽 시험 (Node 내장 시험 도구)
npm run build                            # 배포용 빌드 확인
```

테스트 범위: 자동 시험 838건 (12/16 기준)

- API마다 정상 동작, 권한 오류(403: 다른 역할 · 미승인 계정), 상태 오류(409: 승인 전 전달 · 잘못된 상태 전환 · 동시 수정)
- 집계 숫자 정답 비교(2026년 52주, test_aggregator.py), 판정 · 트랙 기대값(test_review_rules.py), 수동 시나리오를 API로 따라가는 시험(test_scenarios.py)
- GitHub Actions에서 PR마다 자동 실행 (backend-ci, frontend-ci, secret-scan)

## 7. 합반 연계 정보

| 항목 | 내용 |
|---|---|
| API 명세서 위치 | 로컬 Swagger http://localhost:8000/docs (/openapi.json), 운영은 보안상 비활성화(API_DOCS_ENABLED=false). 문서: docs/prd.md 8장, docs/contract.md |
| 서비스 포트 | backend 8000, frontend 8080 (Nginx, 비루트), 로컬 개발 화면 5173. 외부 공개는 Ingress 80 · 443 (https://cs.1pk.kr) |
| 상태 확인 경로 | /health (liveness), /health/ready (readiness, DB 포함), /metrics (Prometheus, 클러스터 내부 전용) |
| 테스트 계정 · 데이터 | 계정: backend/scripts/seed.py (역할별 6개), 가상 상담 데이터: data/samples/, data/year2026/(2026년 52주), 넣기: python -m scripts.load_samples |
