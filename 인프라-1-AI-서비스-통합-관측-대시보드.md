## 1. 대시보드 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 지능형 문서 요약 및 딜리버리 앱 — CS 위클리 |
| 팀명 | 존배 |
| 관측 대상 | CS 위클리 backend API(/metrics), 외부 LLM(Claude) 호출, Kubernetes 노드 · Pod(EC2 3대), 보안 이벤트 |
| 활용 도구 | Prometheus(수집), Grafana(시각화), Alertmanager(알림), metrics-server |
| 대시보드 링크 | "CS 위클리 운영" — 외부 비공개, SSM 터널 + kubectl port-forward로 접속 [공개 방식은 보안 과정과 협의 후 확정] |

## 2. 주요 관측 지표

| 관측 영역 | 주요 지표 | 확인 목적 |
|---|---|---|
| 서비스 상태 | 요청량 cs_http_requests_total, 응답 시간 cs_http_request_duration_seconds, 오류율 cs_http_errors_total(5xx) | 서비스 요청 처리 및 오류 발생 여부 확인 |
| 자원 사용량 | 노드 CPU · Memory · 디스크(node-exporter), Pod CPU · Memory(cAdvisor). metrics-server는 kubectl top 확인용 | 서버 자원 상태 및 자원 부족 여부 확인 (backend 메모리 상한 768Mi) |
| AI 서비스 | LLM 응답 시간 cs_llm_request_duration_seconds, 호출 수 · 실패 수 cs_llm_requests_total · cs_llm_failures_total(사유: timeout · error · invalid_output) | 외부 AI 모델 응답 지연 · 실패 확인 |
| 보안 | 보안 이벤트 cs_security_events_total(허용 · 차단) | 권한 우회 · 횟수 제한 차단 급증 확인 (보안 과정 연계) |
| 장애 · 알림 | 5xx 오류율, Pod 재시작 · Ready 상태, LLM 실패율 | 이상 상황 발생 및 탐지 여부 확인 |

> ※ 관측 지표는 실제 구축 환경에 맞춰 구성하며, AI 추론 관련 세부 지표는 구현 가능한 범위에서 선정합니다. (CS 위클리는 모델을 직접 서빙하지 않고 외부 API를 호출하므로 호출 응답 시간 · 실패율을 AI 지표로 씀)

## 3. 대시보드 화면

Grafana 대시보드 "CS 위클리 운영"은 2026-12-15에 인프라 저장소 main에 반영되었으며, 4개 영역 22개 패널로 구성됩니다. 아래는 2026-12-15 11시대(최근 30분) 화면이며, 그림을 선택하면 원본 크기로 확인할 수 있습니다.

[![Grafana 대시보드 "CS 위클리 운영"](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/grafana-cs-weekly-ops-20261215.png)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/grafana-cs-weekly-ops-20261215.png)

주요 패널 설명

| 영역 | 패널 |
|---|---|
| 1. 서비스 상태 | 준비된 Pod, backend 요청률(코드별), 5xx 비율(앱 · 입구 비교), 응답 시간 p50 · p95 · p99, 입구 요청률(코드별) |
| 2. 자원 | 노드 CPU · 메모리 · 루트 디스크, cs-weekly Pod CPU, Pod 메모리(제한선 표시) |
| 3. AI 서비스 | LLM 응답 시간 p50 · p95(업체별), 호출 결과(성공 · 실패), 다음 업체로 넘어간 횟수 (현재 Claude만 사용하므로 0) |
| 4. 장애 · 알림 | 발생 중인 알림 수 · 목록, Pod 재시작, 준비되지 않은 Pod, 보안 이벤트 차단 |

앱 지표(/metrics)는 30초마다 수집하고, 입구(Traefik) 지표를 함께 수집하여 앱까지 도달하지 못한 502 등의 오류도 확인합니다. 지표는 15일간 보관합니다.

## 4. 관측 및 알림 검증 결과

#### ① 성능 · 자원 관측

- 설치 확인(12/15): 수집 대상 9종 모두 정상, 워커 메모리 20% · 30%, 컨트롤 플레인 메모리 76%(설치 전 64%, 지속 관찰 대상)
- 테스트 상황(12/16, k6): 조회 API 3개(보고서 목록 · 상세 · 순위 추이)에 부하를 주었습니다. 업로드 · 보고서 생성(LLM 호출) · 메일 발송은 비용과 메일 발송 때문에 제외하였습니다. backend replicas 2, 응답 시간은 맥북에서 `https://cs.1pk.kr`까지 왕복한 값입니다.
  - 평균 부하(load): 약 15 req/s, 3분
  - 한계 시험(stress): 초당 반복 5회 → 40회(최대 약 120 req/s), 4분 30초. 같은 시나리오를 개선 전 · 후 3번 실행
- 주요 관측 결과

| 시험 | 결과 |
|---|---|
| 평균 부하 | 실패 0, 응답 시간 p95 117 ~ 154ms(API별), 워커 노드 CPU 약 8 ~ 9% → 19 ~ 22% |
| 한계 시험 ① 개선 전 | 약 90 req/s에서 DB 커넥션 풀(Pod당 15개)이 고갈되어 실패 12%, liveness 실패로 backend 2개 재시작. CPU(워커 노드 최고 58 ~ 68%) · 메모리(backend 최고 약 270MiB, 상한 768Mi)는 포화되지 않음 |
| 한계 시험 ② `/health` · `/metrics` async 뒤 | backend 재시작 0, 장애 중에도 앱 지표 수집 유지. 대신 준비된 backend 0개 약 2분 15초(전체 503) |
| 한계 시험 ③ `/api` 요청 제한(초당 평균 50) 뒤 | **5xx 0건**, backend Ready 2개 유지, 정상 응답(200) 8,027 → 12,077건, 통과한 요청 p95 278ms. 제한을 넘은 요청은 429로 거절 |

- replicas 비교: 포화가 시작되는 부하가 replicas 1에서 약 40 req/s, replicas 2에서 약 70 req/s(약 1.7배)였습니다.
- 대시보드에서 확인한 관측 공백: 개선 전 장애 구간에는 backend `/metrics`도 응답하지 못해 앱 5xx 지표가 0으로 보였고, 입구(Traefik) 지표에만 5xx가 나타났습니다. 그래서 장애 판단에는 입구 지표를 함께 봅니다(②에서 해소).
- 결과 화면(그림을 선택하면 원본 크기로 확인할 수 있습니다. 패널은 5분 평균이라 짧은 변화가 완만하게 보입니다)

평균 부하(15:08 ~ 15:13): 요청률이 오르는 동안 5xx 0, 응답 시간 변화 없음

[![부하 시험 평균 부하 서비스 상태 (2026-12-16)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/loadtest-20261216-load-service.png)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/loadtest-20261216-load-service.png)

한계 시험 ①(15:18 ~ 15:25) 5xx 비율: 입구(노랑)만 오르고 backend(초록)는 0 — 앱 지표 수집 공백

[![부하 시험 한계 시험 5xx 비율 (2026-12-16)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/loadtest-20261216-stress-5xx.png)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/loadtest-20261216-stress-5xx.png)

상세 기록(시각별 경과, 원인 분석, 캡처 7장): 인프라 저장소 [`docs/incidents/2026-12-16-loadtest-pool-exhaustion.md`](https://github.com/johnbae7/cs-weekly-infra/blob/main/docs/incidents/2026-12-16-loadtest-pool-exhaustion.md)

#### ② 장애 알림 확인

앱 알림 규칙 5개를 설정하였으며, 규칙 문법 검사와 단위 시험을 통과하였습니다(12/15). critical · warning 알림만 Discord로 전송합니다.

| 알림 대상 | 발생 조건 | 심각도 |
|---|---|---|
| backend 사용 불가 (DB 연결 끊김 포함) | 준비된 Pod 0개, 2분 지속 | critical |
| frontend 사용 불가 | 준비된 Pod 0개, 2분 지속 | critical |
| 입구 5xx 비율 증가 | 5% 초과, 5분 지속 (요청이 거의 없을 때는 제외) | warning |
| LLM 호출 실패 | 30분 안에 3회 이상 | warning |
| backend 응답 지연 | p95 2초 초과, 10분 지속 | warning |

- 검증 결과: 12/15 DB 중단 재현에서 backend 사용 불가(critical) 알림을 장애 발생 3분 22초 후 Discord로 수신하였고, 복구 후 해결 알림도 수신하였습니다. 입구 5xx 비율 증가(warning) 알림도 함께 발생하였습니다. 상세: [인프라 2. 운영 및 장애 대응 보고서](인프라-2-운영-및-장애-대응-보고서)

[![Discord 장애 알림 수신 (2026-12-15 DB 중단 재현)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/discord-alerts-db-drill-20261215.png)](https://raw.githubusercontent.com/wiki/johnbae7/cs-weekly/images/discord-alerts-db-drill-20261215.png)

알림 본문에 원인 후보와 확인 절차(운영 문서 10절, kubectl describe)를 함께 적어, 수신자가 바로 대응할 수 있게 하였습니다. 시각은 UTC입니다(05:37 UTC = 14:37 한국 시간).

## 5. 주요 확인 사항

- 평소 부하(약 15 req/s)에서 조회 API 응답 시간 p95는 117 ~ 154ms였고, 실패는 없었습니다.
- 한계를 정한 것은 CPU · 메모리가 아니라 **DB 연결을 기다리는 구조**였습니다. 붕괴 시점에도 워커 노드 CPU는 최고 68%, backend 메모리는 약 270MiB(상한 768Mi)였고, 원인은 로그의 커넥션 풀 대기 오류로 확인하였습니다.
- 과부하는 입구에서 막는 것으로 대응하였습니다. `/api` 전체 요청을 초당 평균 50으로 제한한 뒤 같은 한계 시험에서 5xx 0건, backend Ready 2개를 유지하였습니다. 이 값은 조회 API로 잰 한계(replicas 2에서 약 70 req/s)를 기준으로 정했으므로, 업로드 · 보고서 생성처럼 무거운 요청이 섞이면 실제 한계는 더 낮을 수 있습니다.
- 관측에서 배운 점: 앱이 스스로 내는 지표만으로는 앱이 멈춘 상황을 볼 수 없어, 입구(Traefik) 지표를 함께 수집한 것이 장애를 확인하는 근거가 되었습니다. 3분 남짓한 장애에는 알림이 울리지 않았는데(알림 규칙의 지속 시간 조건), Pod 재시작 알림 추가와 지속 시간 재검토는 발표 뒤 검토합니다.
- 보고서 생성 시간(약 15초)과 LLM 응답 시간의 관계는 이번 부하 시험 범위에 포함하지 않았습니다.
- 근본 개선(DB 풀 크기 · 스레드 구조, 앱 이슈 #19)은 발표 뒤 풀스택과 함께 검토합니다.
