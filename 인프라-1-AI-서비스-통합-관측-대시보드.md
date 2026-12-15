## 1. 대시보드 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 지능형 문서 요약 및 딜리버리 앱 — CS 위클리 |
| 팀명 | 존배 |
| 관측 대상 | CS 위클리 backend API(/metrics), 외부 LLM(Claude) 호출, Kubernetes 노드 · Pod(EC2 3대), 보안 이벤트 |
| 활용 도구 | Prometheus(수집), Grafana(시각화), Alertmanager(알림), metrics-server |
| 대시보드 링크 | [Grafana URL — 외부 비공개, SSM 터널로 접속] |

## 2. 주요 관측 지표

| 관측 영역 | 주요 지표 | 확인 목적 |
|---|---|---|
| 서비스 상태 | 요청량 cs_http_requests_total, 응답 시간 cs_http_request_duration_seconds, 오류율 cs_http_errors_total(5xx) | 서비스 요청 처리 및 오류 발생 여부 확인 |
| 자원 사용량 | Pod · 노드 CPU · Memory (cAdvisor · metrics-server) | 서버 자원 상태 및 자원 부족 여부 확인 (backend 메모리 상한 768Mi) |
| AI 서비스 | LLM 응답 시간 cs_llm_request_duration_seconds, 호출 수 · 실패 수 cs_llm_requests_total · cs_llm_failures_total(사유: timeout · error · invalid_output) | 외부 AI 모델 응답 지연 · 실패 확인 |
| 보안 | 보안 이벤트 cs_security_events_total(허용 · 차단) | 권한 우회 · 횟수 제한 차단 급증 확인 (보안 과정 연계) |
| 장애 · 알림 | 5xx 오류율, Pod 재시작 · Ready 상태, LLM 실패율 | 이상 상황 발생 및 탐지 여부 확인 |

> ※ 관측 지표는 실제 구축 환경에 맞춰 구성하며, AI 추론 관련 세부 지표는 구현 가능한 범위에서 선정합니다. (CS 위클리는 모델을 직접 서빙하지 않고 외부 API를 호출하므로 호출 응답 시간 · 실패율을 AI 지표로 씀)

## 3. 대시보드 화면

[Grafana 대시보드 전체 화면 첨부] — [구축 후]

주요 패널 설명

| 패널명 | 관측 내용 |
|---|---|
| 요청량 (RPS) | sum(rate(cs_http_requests_total[5m])) by (route) — 경로별 초당 요청 수 |
| 응답 시간 p95 | histogram_quantile(0.95, sum(rate(cs_http_request_duration_seconds_bucket[5m])) by (le, route)) — 느린 API 확인 |
| 오류율 | sum(rate(cs_http_errors_total[5m])) / sum(rate(cs_http_requests_total[5m])) — 5xx 비율 |
| CPU · Memory | backend · frontend Pod별 사용량과 요청 · 상한 대비 비율 |
| LLM 응답 시간 · 실패 | cs_llm_request_duration_seconds p95, cs_llm_failures_total 사유별 증가 |
| 보안 이벤트 차단 | sum(rate(cs_security_events_total{result="blocked"}[5m])) by (action) |
| Pod 상태 | Ready Pod 수, 재시작 횟수 |

## 4. 관측 및 알림 검증 결과

#### ① 성능 · 자원 관측

- 테스트 상황: [구축 후 — 예: 로그인 · 보고서 목록 동시 요청 부하, 5MB 엑셀 업로드 시 backend 메모리]
- 주요 관측 결과: [응답 시간 · CPU · 메모리 변화]
- 결과 화면: [스크린샷]

#### ② 장애 알림 확인

- 알림 대상: [구축 후 — 예: 5xx 오류율 증가, backend Pod Ready 0개, LLM 실패 연속]
- 알림 발생 조건: [예: 5xx 비율 5% 초과 5분 지속 / Ready Pod 0개 1분 / LLM 실패 10분 내 3회]
- 검증 결과: [알림 수신 화면 — Discord 등]

## 5. 주요 확인 사항

[구축 후 작성] — 예: 평소 응답 시간은 [값], 엑셀 업로드 순간 backend 메모리가 [값]까지 올라 상한 768Mi 대비 여유를 확인했고, 보고서 생성 시간의 대부분은 LLM 응답 시간이었다.
