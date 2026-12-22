## 1. API 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 지능형 문서 요약 및 딜리버리 앱 — CS 위클리 |
| 팀명 | 3조 존배 |
| Base URL | https://cs.1pk.kr/api (로컬 http://localhost:8000/api). 상태 확인 /health·/health/ready·/metrics는 /api 없이 제공 |
| 인증 방식 | JWT Bearer 토큰 (Authorization: Bearer &lt;token>, 유효 480분). 검토자는 메일 인증 코드 2단계. 새로고침 시 HttpOnly 세션 쿠키로 토큰 재발급 |
| 명세서 링크 | 로컬 Swagger http://localhost:8000/docs, /openapi.json (운영은 보안상 비활성화). 문서: docs/prd.md 8장, docs/contract.md |
| 문서 버전 | v1.4 (2026-12-16) |

공통 응답 형식

```jsonc
// 성공 (예: 보고서 생성 요청, 202)
{ "id": 10, "status": "GENERATING" }

// 오류
{ "code": "STATE_CONFLICT", "message": "팀장 검토 대기 상태의 보고서만 처리할 수 있습니다." }

// 입력 형식 오류 (400) — 입력값은 되돌려 보내지 않고 위치·사유만
{ "code": "VALIDATION_ERROR", "message": "입력 형식이 올바르지 않습니다.",
  "errors": [{ "field": "upload_id", "reason": "..." }] }
```

> 500 오류는 스택·SQL을 싣지 않고 INTERNAL_ERROR만 돌려줌. 모든 응답에 보안 헤더(CSP, X-Frame-Options 등), /api 응답에 Cache-Control: no-store 적용

## 2. API 목록

권한 표기: 작성자 = uploader, 검토자 = reviewer(CS팀장), 수신자 = recipient, 로그인 = 열람 승인된 모든 역할

| 구분 | Method | Endpoint | 설명 | 필요 권한 |
|---|---|---|---|---|
| 인증 | POST | /auth/signup | 회원가입 (API-17) | 전체 |
| 인증 | POST | /auth/login | 로그인 (API-01) | 전체 |
| 인증 | POST | /auth/login/verify | 검토자 2단계 인증 코드 확인 | 검토자 |
| 인증 | POST | /auth/session | 새로고침 뒤 로그인 유지(세션 쿠키) | 로그인 |
| 인증 | POST | /auth/logout | 로그아웃 (발급 토큰 전부 무효화) | 로그인 |
| 인증 | POST | /auth/password | 본인 비밀번호 변경 | 로그인 |
| 인증 | POST | /auth/password/forgot · /auth/password/reset | 비밀번호 찾기 · 재설정 | 전체 |
| 인증 | DELETE | /auth/me | 본인 탈퇴 (API-28) | 로그인 |
| 인증 | GET | /auth/providers | 로그인 방법(Google 사용 여부) | 전체 |
| 인증 | GET · GET · POST | /auth/google/start · /callback · /exchange | Google 로그인 | 전체 |
| 문서 | POST | /uploads | 상담기록 업로드 (API-02, CSV·XLSX) | 작성자 |
| 문서 | GET | /uploads | 업로드 목록 (API-14) | 작성자(본인), 검토자 |
| 문서 | GET | /uploads/{id}/consults | 업로드 원본 행 조회 (API-03) | 작성자(본인), 검토자 |
| 보고서 | POST | /reports | 보고서 생성 요청 (API-04) | 작성자 |
| 보고서 | GET | /reports | 보고서 목록 (API-05) | 로그인 (역할별 조회 범위) |
| 보고서 | GET | /reports/{id} | 보고서 상세 · 상태 (API-06) | 로그인 (역할별 조회 범위) |
| 검토·승인 | PATCH | /reports/{id} | AI 문장 절 수정 (API-07) | 검토자 |
| 검토·승인 | POST | /reports/{id}/approve | 승인 → 게시 · 메일 전달 시작 (API-08) | 검토자 |
| 검토·승인 | POST | /reports/{id}/reject | 반려 (API-09, 사유 필수) | 검토자 |
| 전달 | POST | /reports/{id}/deliveries | 링크 메일 재전달 (API-10) | 검토자 |
| 전달 | GET | /reports/{id}/deliveries | 전달 이력 (API-15) | 검토자 |
| 전달 | POST | /reports/{id}/reads | 읽음 기록 (API-22) | 수신자 |
| 전달 | GET | /reports/{id}/reads | 열람 현황 (API-23) | 검토자 |
| 전달 | POST | /reports/{id}/remind | 미열람자 재알림 (API-24) | 검토자 |
| 수신자 | GET · PUT | /recipients | 수신자 조회 · 변경 (API-11) | 검토자 |
| 이슈 | GET | /issues | 이슈 목록 (API-25) | 검토자, 수신자(자기 부서, 경영진은 전체 읽기 전용) |
| 이슈 | PATCH | /issues/{id} | 이슈 조치 입력 · 상태 변경 (API-26) | 수신자(자기 부서), 검토자 |
| 분석 | GET | /trends | 순위 추이 (API-27) | 로그인 |
| 분석 | GET | /compare/options · /compare/weeks · /compare/months | 주 · 월 비교 | 로그인 |
| 관리 | GET | /admin/users | 사용자 목록 (API-18) | 검토자 |
| 관리 | POST | /admin/users/{id}/approve · /reject | 열람 승인 · 가입 거절 (API-19 · 20) | 검토자 |
| 관리 | PATCH | /admin/users/{id}/role · /status | 역할 · 수신 그룹 변경, 상태 변경 (API-21) | 검토자 |
| 관리 | DELETE | /admin/users/{id} | 삭제된 계정을 목록에서 지우기 | 검토자 |
| 운영 | GET | /health | 서비스 생존 확인 (API-12) | 전체 |
| 운영 | GET | /health/ready | DB 연결 포함 준비 확인 (API-16) | 전체 |
| 운영 | GET | /metrics | Prometheus 지표 (API-13) | 클러스터 내부 전용 |

> ※ 요구사항 시트의 번호 기준 43개(기본 28개, 추가 15개)이며, 수신자 조회 · 변경(API-11)을 나누어 세면 메서드 · 경로 기준 44개입니다.

## 3. 주요 API 상세

### 3-1. [보고서 생성 요청]

| 항목 | 내용 |
|---|---|
| Endpoint | POST /api/reports |
| 설명 | 본인 업로드와 비교 기준을 골라 생성 요청. 즉시 202를 돌려주고 생성(집계 → AI 요약 → 판정)은 백그라운드에서 진행. 결과 상태는 GET /reports/{id}로 확인 |
| 필요 권한 | 작성자 (본인 업로드만, 남의 업로드는 없는 것과 구분하지 않음) |
| 제한 | 동시 생성 2건, 시간당 20건 (초과 시 429) |

요청 예시

```json
{
  "upload_id": 48,
  "compare_upload_id": 47,
  "extra_request": "배송 지연 문의를 강조해 주십시오",
  "request_review": false
}
```

- 반려 뒤 다시 작성: resubmit_of(반려된 본인 보고서 번호), 늘 팀장 검토
- 생성 실패 뒤 다시 생성: { "retry_of": 12 }만 보냄, 1회만 가능 (두 번째는 409 ALREADY_RETRIED)

응답 예시

```json
{ "id": 50, "status": "GENERATING" }
```

생성이 끝나면 상태가 PENDING_APPROVAL(1트랙, 팀장 검토) 또는 AUTO_APPROVED(2트랙, 자동 게시) 또는 GENERATION_FAILED로 바뀝니다.

### 3-2. [승인된 보고서 전달]

| 항목 | 내용 |
|---|---|
| Endpoint | POST /api/reports/{id}/approve |
| 설명 | 팀장 검토 대기 보고서를 승인. 승인과 함께 게시와 수신 그룹 링크 메일 발송이 백그라운드로 시작 (별도 전달 호출 없음) |
| 필요 권한 | 검토자 (2단계 인증 완료) |
| 조건 | 상태가 PENDING_APPROVAL일 때만, 판정 사유 확인 표시 필수 |

요청 예시

```json
{ "reasons_confirmed": true }
```

응답 예시 (200)

```json
{ "id": 50, "status": "APPROVED", "rejected_reason": null }
```

### 3-3. 링크 메일 재전달

| 항목 | 내용 |
|---|---|
| Endpoint | POST /api/reports/{id}/deliveries |
| 설명 | 게시된 보고서에서 아직 메일을 받지 못한 수신자에게만 다시 보냄 (중복 발송 없음) |
| 필요 권한 | 검토자 |
| 조건 | 게시 완료(DELIVERED·DELIVERY_FAILED) 보고서만. 승인 전이면 409, 메일 미발송 |

요청 예시: 본문 없음. 받는 주소는 서버의 허용 목록(recipients)에서만 고르며, 본문에 주소를 넣어도 쓰지 않고 보안 기록만 남김

응답 예시 (202 Accepted)

```json
{ "queued": 2 }
```

전달 이력 조회 GET /api/reports/{id}/deliveries (200)

```json
{
  "items": [
    {
      "id": 301,
      "recipient_group": "cs",
      "name": "CS팀 수신자",
      "email": "recipient.cs@example.com",
      "status": "SENT",
      "error": null,
      "sent_at": "2026-12-08T00:05:12Z"
    },
    {
      "id": 302,
      "recipient_group": "ops",
      "name": "상품물류 수신자",
      "email": "recipient.ops@example.com",
      "status": "FAILED",
      "error": "SMTP timeout",
      "sent_at": "2026-12-08T00:05:14Z"
    }
  ]
}
```

## 4. 보고서 상태 전이와 API

| 현재 상태 | 호출 API | 허용 역할 | 전환 후 상태 | 불가 시 오류 코드 |
|---|---|---|---|---|
| (없음) | POST /reports | 작성자 | 생성 중 (GENERATING) | 403 / 404 / 429 |
| 생성 중 | (시스템, 백그라운드) | 시스템 | 검토 대기 / 자동 게시 / 생성 실패 | — |
| 생성 실패 | POST /reports (retry_of) | 작성자 본인 | 새 보고서 생성 중 | 409 ALREADY_RETRIED |
| 검토 대기 | PATCH /reports/{id} | 검토자 | 검토 대기 (문장만 수정) | 403 / 409 |
| 검토 대기 | POST /reports/{id}/approve | 검토자 | 승인 (APPROVED) → 전달 시작 | 400 REASONS_NOT_CONFIRMED / 403 / 409 |
| 검토 대기 | POST /reports/{id}/reject | 검토자 | 반려 (REJECTED) | 400 REASON_REQUIRED / 403 / 409 |
| 반려 | POST /reports(resubmit_of) | 작성자 본인 | 새 보고서 생성 중 (늘 1트랙) | 403 / 409 |
| 승인 · 자동 게시 | (시스템, 게시 · 메일) | 시스템 | 전달 완료 / 전달 실패 | — |
| 전달 실패 | POST /reports/{id}/deliveries | 검토자 | 전달 완료 | 409 |
| 승인 · 게시 전 | POST /reports/{id}/deliveries | 검토자 | 전달 불가 | 409 STATE_CONFLICT |
| 승인 · 게시 후 | PATCH /reports/{id} | 검토자 | 수정 불가 | 409 STATE_CONFLICT |

> ※ 상태 전환은 서버에서 현재 상태를 조건으로 갱신(UPDATE … WHERE status = 기대값)하며, 동시에 처리해 상태가 이미 바뀌었으면 409

## 5. 오류 코드

| 코드 | 의미 | 발생 상황 | 클라이언트 처리 |
|---|---|---|---|
| 400 | 입력 오류 | 형식 오류(VALIDATION_ERROR), 반려 사유 누락(REASON_REQUIRED), 판정 사유 미확인 승인(REASONS_NOT_CONFIRMED), 허용 도메인 밖 주소(DOMAIN_NOT_ALLOWED) | 입력 칸 옆에 사유 표시 |
| 401 | 인증 실패 | 토큰 없음 · 만료 · 무효화(UNAUTHORIZED), 로그인 실패 · 잠금(LOGIN_FAILED), 인증 코드 오류(MFA_FAILED) | 로그인 화면으로 이동 |
| 403 | 권한 없음 | 허용되지 않은 역할, 열람 승인 전 계정(FORBIDDEN). 보안 이벤트 기록 | 권한 안내 메시지 표시 |
| 404 | 없음 | 없는 보고서 · 업로드, 남의 업로드(존재 여부를 구분해 주지 않음) | 목록으로 이동 |
| 409 | 상태 충돌 | 미승인 보고서 전달, 승인된 보고서 수정, 동시 처리(STATE_CONFLICT), 재생성 중복(ALREADY_RETRIED), 이메일 중복(EMAIL_EXISTS), 마지막 검토자 변경(LAST_REVIEWER), 시험용 보고서 전달(MOCK_REPORT) | 최신 상태를 다시 불러온 뒤 안내 |
| 413 | 파일 크기 초과 | 업로드 5MB 초과(FILE_TOO_LARGE) | 크기 제한 안내 |
| 429 | 요청 과다 | 로그인 · 가입 횟수 제한, 생성 동시 2건 · 시간당 20건 초과, 재알림 10분 제한(TOO_MANY_REQUESTS). 배포 입구(Traefik)의 /api 전체 요청 제한(초당 평균 50·순간 50, 전체 합계, 12/16)을 넘을 때도 429이며, 이 경우 Retry-After: 1 헤더가 오고 오류 코드 본문은 없을 수 있음 | 잠시 뒤 재시도 안내 |
| 500 | 서버 오류 | 처리하지 못한 오류(INTERNAL_ERROR, 상세 내용 미노출) | 재시도 안내 |
| 503 | 일시 불가 | DB 연결 불가(/health/ready), 인증 메일 발송 실패(MFA_MAIL_FAILED) | 재시도 안내 |

> ※ AI 모델 호출 실패는 HTTP 오류(502)로 돌려주지 않습니다. 생성이 백그라운드로 진행되므로 보고서 상태가 GENERATION_FAILED로 바뀌고, 작성자에게 실패 메일이 가며, 화면에서 [다시 생성]으로 처리합니다.

## 6. 변경 이력

| 버전 | 일자 | 변경 내용 | 영향 과정 |
|---|---|---|---|
| v1.0 | 2026-11-26 | 최초 작성: API 28개 (요구사항 시트 API 정의) | 인프라, 보안 |
| v1.1 | 2026-11-30 \~ 12-02 | API 15개 추가 (2단계 인증, 비밀번호 찾기 · 재설정, 세션 유지, Google 로그인, 역할 변경, 주 · 월 비교 등), 회원가입 후 팀장 열람 승인 방식으로 변경 | 보안(인증 · 권한), 인프라(환경 변수 · 리디렉션 주소) |
| v1.2 | 2026-12-01 \~ 12-03 | 위험도를 AI 점수에서 코드 수식으로 변경(보고서 상세 응답 칸), LLM 실패 전환에서 Groq 제외, 다시 생성(retry_of) · 다시 작성(resubmit_of) 추가 | 보안(판정 기준), 인프라(환경 변수) |
| v1.3 | 2026-12-09 | 보안 1차 검증 반영 (PR #7 · #8): 수신자별 발송으로 중복 발송 방지, 저장 시 개인정보 가림, 승인 시 판정 사유 확인 필수(REASONS_NOT_CONFIRMED), 시험용 보고서 전달 차단(409 MOCK_REPORT) | 보안(재검증 대상), 인프라(배포 이미지) |
| v1.4 | 2026-12-16 | 오류 코드 429에 배포 입구(Traefik) /api 요청 제한 안내 추가. API 경로 · 요청 · 응답 형식은 변경 없음 | 인프라 |

> ※ API가 변경되면 인프라 · 보안 과정에 변경 이력을 공유합니다. 응답 칸 이름 · 지표 이름은 docs/contract.md와 같아야 하며, 바꾸면 인프라 담당 리뷰를 거칩니다.
