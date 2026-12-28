# 실시간 재고 파이프라인 운영 기록

[포트폴리오로 돌아가기](../README.md)

## 데이터가 끊긴 지점 확인하기

운영자 지도에 같은 수치가 계속 보일 때는 수집 시각, 파일 게시 시각, 재배치 판단 시각을 따로 확인합니다. 모두 한국 시각을 기준으로 회차를 구분합니다.

| 확인 지점 | 확인할 값 | 해석 |
| --- | --- | --- |
| 수집 | 원본 버킷의 `raw/live_status/station_live/latest.json` | 마지막으로 정상 저장한 회차와 행 수 |
| 결측 | `raw/live_status/station_live/failed/` | 실패 회차의 수집 시각과 오류 원인 |
| 게시 | 지도 버킷의 `live/latest.json` 안에 있는 `round`, `collected_at`, `published_at` | 재고 회차, 실제 수집 시각, 지도 게시 시각 |
| 판단 | `judgment.hour_at`, `judgment.round` | 시간대별 보충 판단을 계산한 기준 시각과 재고 회차 |

예를 들어 10시 25분 재고에 10시 기준 판단이 표시될 수 있습니다. 같은 시간대에 기준이 바뀌지 않았다면 최신 재고와 주변 대여소 현황만 갱신하기 때문입니다. [게시 데이터 구성](../src/lambda/map_publisher/handler.py#L358-L389)

### 수집이 정상인데 지도가 바뀌지 않을 때

| 로그 상태 | 처리 이유 | 확인할 내용 |
| --- | --- | --- |
| `skipped_not_newer` | 이미 게시한 회차와 같거나 더 오래된 이벤트 | 최근 게시 회차와 S3 알림의 파일명 비교 |
| `skipped_stale` | 설정한 횟수만큼 전체 대여소의 재고 응답이 연속으로 같음 | 원천의 응답 정체 여부와 직전 회차의 대여소별 수량 확인 |
| `published` | 지도 파일 저장 완료 | 최신 파일의 수집·게시 시각과 API 응답 비교 |

기본 설정에서는 바로 전 회차와 전체 재고가 같으면 게시를 건너뜁니다. 팀은 2026년 11월 29일부터 12월 11일까지 연속 회차 3,287쌍을 비교했고, 전체 응답이 같은 사례는 관측하지 못했습니다. 실제로 재고가 하나도 바뀌지 않은 회차도 이 조건에 걸릴 수 있습니다. [기준 설정 근거](../src/lambda/map_publisher/handler.py#L35-L37) · [게시 여부 판단](../src/lambda/map_publisher/handler.py#L342-L356)

<a id="incident"></a>

## 12월 22일 재고 API 중단

서울시 서버 교체 기간에 재고 API 응답이 끊겼습니다. 팀의 공개 운영 기록에는 하루 288회 예정 중 221회 수집으로 남아 있습니다. 차이는 **67회**이며, 누락 구간의 실제 자전거 수는 알 수 없습니다. 화면은 마지막 정상 게시본을 유지했고 원천 복구 후 다음 일정부터 수집이 재개됐습니다. [팀장 포트폴리오의 장애 기록](https://github.com/MainHHH/gongcha-portfolio/blob/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/README.md#4-외부-api가-멈춰도-화면-유지)

**경보 조건**은 CloudWatch에서 5분 단위로 계산한 지도 Lambda 호출 횟수와 오류 횟수의 차이입니다. 정상 실행이 없는 구간이 3회 연속이면 경보가 발생하고, 지표가 없는 구간도 경보 조건에 포함됩니다. 호출 자체가 멈춘 상황을 탐지할 수 있습니다. [경보 정의](https://github.com/MainHHH/sesac-gongcha/blob/cba7f49ede24d1ace97a53700c533fcdfce08475/infra/12_map.sh#L70-L81)

**남은 한계**는 이전 회차나 반복 응답을 건너뛴 실행도 정상으로 집계된다는 점입니다. 개선한다면 `published` 이벤트가 마지막으로 발생한 시각과 현재 시각의 차이를 별도 지표로 추적하겠습니다.

<a id="validation"></a>

## 팀 검증 · 재배치 계산 일치도

2026년 12월 6일부터 10일까지 매 정각의 대여소별 재고와 기상 조건을 사용했습니다. 팀은 동일한 입력과 판단 규칙으로 Python Lambda와 Athena SQL의 결과를 대조했습니다. 예상 재고가 0보다 작으면 보충 후보가 되므로, 소수점 한 자리의 차이도 후보 선정에 영향을 줄 수 있습니다.

| 비교 | 대상 | 불일치 | 확인 내용 |
| --- | ---: | ---: | --- |
| 1차 | 324,890건 | 9건 | 반올림 경계에서 0.1 차이 발생 |
| 2차 | 324,890건 | 22건 | 같은 SQL로 다시 비교해도 0.1 차이 발생 |
| 3차 | 324,890건 | 0건 | 분수로 계산하고 마지막에 반올림한 결과 일치 |

이 수치는 120개 시점에서 비교한 대여소별 상태와 예상 재고의 일치도입니다. 두 시간 뒤 실측 재고에 대한 예측 정확도를 평가하려면 실제 재배치 이력도 함께 확보해야 합니다.

[지도 판단 함수](../src/lambda/map_publisher/handler.py#L245-L279) · [팀 검증 보고서](https://github.com/MainHHH/sesac-gongcha/blob/cba7f49ede24d1ace97a53700c533fcdfce08475/docs/인프라_공식문서/index.html#L2832-L2850) · [비교 코드와 실행 결과](https://github.com/MainHHH/sesac-gongcha/tree/cba7f49ede24d1ace97a53700c533fcdfce08475/docs/인프라_공식문서/근거/map_backtest)

<a id="silver"></a>

## 협업 · 배치 데이터 전처리

저는 분석에 사용할 원천 데이터를 정제하고 검증하는 과정에 참여했습니다. 아래는 팀의 [Silver 확장 PR #1](https://github.com/MainHHH/sesac-gongcha/pull/1)에 기록된 변경과 검증 사례입니다.

| 검증 항목 | 팀의 처리 방식과 결과 |
| --- | --- |
| 대여일과 파티션 날짜 | Parquet에 한국 현지 시각을 보존했습니다. 12월 6일 재처리한 60,112건에서 날짜 불일치가 0건이었습니다. [시각 보존](https://github.com/MainHHH/sesac-gongcha/pull/1/commits/91df700b5cc0dd89da2a83c4c2d93d8a3ef4c3f8) · [검증 기록](https://github.com/MainHHH/sesac-gongcha/pull/1#issue-6845840494-permalink) |
| 정시 재고 결측 | 재고가 비어 있는 날짜를 준비·게시·카탈로그 갱신 단계에서 일관되게 처리했습니다. [빈 파티션 처리](https://github.com/MainHHH/sesac-gongcha/pull/1/commits/dc066355a9e443888ad11472a589addd5edf2ff9) |
| 조회 위치 갱신 | 게시 후 Glue Data Catalog를 갱신해 Athena에서 결과를 조회하도록 단계를 분리했습니다. [처리 단계 분리](https://github.com/MainHHH/sesac-gongcha/pull/1/commits/5193b998115f0f69fd853f09034e7f64f31bfc54) |
