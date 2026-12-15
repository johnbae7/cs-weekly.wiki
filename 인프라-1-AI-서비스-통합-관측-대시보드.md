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
- 테스트 상황: [부하 시험 후 — 예: 로그인 · 보고서 목록 동시 요청 부하, 5MB 엑셀 업로드 시 backend 메모리]
- 주요 관측 결과: [응답 시간 · CPU · 메모리 변화]
- 결과 화면: [스크린샷]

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

[부하 시험 후 작성] — 예: 평소 응답 시간은 [값], 엑셀 업로드 순간 backend 메모리가 [값]까지 올라 상한 768Mi 대비 여유를 확인했고, 보고서 생성 시간의 대부분은 LLM 응답 시간이었다.
