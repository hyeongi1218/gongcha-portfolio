# 공차(空車) · 따릉이 실시간 재고와 재배치 지도

**홍현기** · 실시간 재고 수집 및 지도 갱신 담당  
새싹(SeSAC) × 베스핀글로벌 최종 프로젝트 · 5인 팀 · 2026.11.17 ~ 12.23

지금 자전거가 0대인 대여소와 두 시간 안에 자전거가 부족해질 대여소를 어떻게 구분할 수 있을까요? 공차는 **5분마다 들어오는 재고**와 과거 대여·반납 패턴을 한 지도에 표시합니다. 운영자는 보충할 대여소를 선택하고, 자전거를 가져올 수 있는 주변 대여소를 함께 확인합니다.

[![공차 재배치 지도와 대여소별 재고·보충 우선순위](https://raw.githubusercontent.com/MainHHH/gongcha-portfolio/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/relocation.jpg)](https://github.com/MainHHH/gongcha-portfolio/blob/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/relocation.jpg)

[시연 영상 · 1분 31초](https://github.com/MainHHH/gongcha-portfolio/blob/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/demo.mp4) · [팀 프로젝트](https://github.com/MainHHH/sesac-gongcha) · [발표일 병합 기록](https://github.com/MainHHH/sesac-gongcha/pull/2) · [운영 사례와 검증 자료](docs/operations.md)

## 내가 맡은 일

| 역할 | 담당 범위 | 관련 코드와 기록 |
| --- | --- | --- |
| **주 담당** | 서울시 API에서 5분마다 재고 수집, 응답 검증, 정상 회차와 결측 기록 분리 | [수집 Lambda](src/lambda/live_collector/handler.py#L117-L129) · [페이지 중복 검사](src/common/gongcha_openapi.py#L109-L149) |
| **주 담당** | 최신 재고와 시간대별 분석 기준을 결합해 재배치 지도 갱신 | [지도 게시 Lambda](src/lambda/map_publisher/handler.py#L332-L389) · [주변 대여소 집계](src/lambda/map_publisher/handler.py#L312-L328) |
| **지원** | 운영자 웹의 AWS 배포와 지도 조회 API·인증 연동 지원 | [배포 스크립트](https://github.com/MainHHH/sesac-gongcha/commit/055148fd7aa6239a793e12af00c23454c5525e65) · [Cognito 인증](https://github.com/MainHHH/sesac-gongcha/commit/a88a05ffe593b48b59f802b6c0d03efe167247d8) |
| **참여** | 배치 데이터를 분석에 사용할 수 있도록 정제하고 검증하는 Silver 작업 | [팀 전처리 PR #1 · Draft](https://github.com/MainHHH/sesac-gongcha/pull/1) · [전처리 사례](docs/operations.md#silver) |

팀은 과거 데이터 수집부터 분석 테이블 12개, 조회 API, 운영자 웹까지 함께 구축했습니다. 아래 코드는 제 담당 구간과 연결된 팀 구현을 발췌한 것입니다. [팀 역할표](https://github.com/MainHHH/sesac-gongcha/blob/cba7f49ede24d1ace97a53700c533fcdfce08475/README.md#6-팀원별-역할)

## 실시간 재고가 지도에 반영되는 과정

```mermaid
flowchart LR
    A["EventBridge Scheduler<br/>5분 주기"] --> B["수집 Lambda<br/>재고 검증"]
    B -->|정상| C["S3<br/>회차별 원본"]
    B -->|실패| D["S3<br/>결측 기록"]
    C -->|새 파일 알림| E["지도 갱신 Lambda"]
    G["Gold 마트<br/>시간대별 기준값"] --> E
    E --> F["S3<br/>최신 지도 JSON"]
    F --> H["인증 API<br/>운영자 지도"]
    classDef mine fill:#d7f3e8,stroke:#157657,color:#103b31
    class B,E mine
```

**5분마다** 대여소별 재고와 반경 300m·500m 안에서 자전거가 0대인 대여소 수를 갱신합니다. **매시간 첫 게시 시점**에는 요일과 날씨가 비슷한 날의 대여·반납 이력으로 두 시간 뒤 재고를 계산합니다. 그 뒤에는 같은 시간대의 판단 기준이 유지되는 동안 현재 재고만 새로 반영합니다.

예를 들어 현재 3대가 있고 앞으로 두 시간 동안 예상 대여가 8건, 반납이 3건이면 예상 재고는 `3 − (8 − 3) = −2`입니다. 지도에서는 이 대여소를 **2대가 부족할 것으로 예상되는 보충 후보**로 분류합니다. [판정 코드](src/lambda/map_publisher/handler.py#L245-L279) · [시간대별 기준값 SQL](sql/mart/station_weather_slot.sql)

## 운영 중 다룬 문제

### 재고 0대와 수집 실패를 어떻게 구분했나

수집한 자전거 수가 0이면 유효한 관측값입니다. 대여소 ID가 중복되거나 대여소 수가 직전 정상 회차 대비 **5% 넘게** 변하면 회차 전체를 실패로 기록합니다. 현재 시점만 조회할 수 있는 재고 API의 특성상, 나중에 받은 값으로 과거의 빈 회차를 채우면 관측 시각이 뒤섞입니다. 그래서 실패 시각과 원인을 별도로 보관합니다. [저장과 실패 처리](src/lambda/live_collector/handler.py#L211-L240)

### 늦게 도착한 파일이 최신 지도를 덮어쓰면 어떻게 되나

10시 5분 재고가 이미 게시된 뒤 10시 파일의 알림이 도착하면, 지도 Lambda는 회차를 비교해 이전 파일을 건너뜁니다. 동시에 두 실행이 같은 지도 파일을 읽은 경우에는 S3의 `ETag`를 확인해 읽은 이후 파일이 변경됐으면 덮어쓰기를 차단합니다. [회차 검사와 조건부 쓰기](src/lambda/map_publisher/handler.py#L332-L356)

### 재고 API가 중단되면 무엇을 보여주나

팀 운영 기록에 따르면 12월 22일에는 예정된 288회 중 221회만 재고를 수집했습니다. 중단 중에는 마지막 정상 지도가 유지됐고 API가 복구되자 수집이 재개됐습니다. CloudWatch는 지도 Lambda가 5분씩 세 구간 연속으로 정상 실행되지 않으면 경보를 보냅니다. 실행은 성공해도 게시를 건너뛸 수 있어, 실제 지도 최신성은 게시 시각으로 따로 확인해야 합니다. [장애 기록과 경보 기준](docs/operations.md#incident)

## 팀이 구현한 운영자 화면

| 재배치 | 폐쇄 검토 | 이용 패턴 |
| --- | --- | --- |
| ![보충·회수 대여소 연결](https://raw.githubusercontent.com/MainHHH/gongcha-portfolio/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/relocation-pair.jpg) | ![폐쇄 후보와 인근 대안](https://raw.githubusercontent.com/MainHHH/gongcha-portfolio/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/closure-alternatives.jpg) | ![지역·시간별 이용 패턴](https://raw.githubusercontent.com/MainHHH/gongcha-portfolio/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/usage.jpg) |
| 부족한 곳에 자전거를 어디서 가져올까? | 후보 대여소 주변에 대안이 있을까? | 언제, 어디에서 이용량이 달라질까? |

<details>
<summary>팀 전체 AWS 아키텍처와 검증 결과</summary>

![공차 AWS 아키텍처](https://raw.githubusercontent.com/MainHHH/gongcha-portfolio/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio/architecture.png)

팀은 Glue와 Athena로 매일 분석 마트를 만들고, 검증을 통과한 결과를 지도 판단과 QuickSight 그래프에 사용했습니다. 운영자 웹은 API Gateway와 Cognito를 거쳐 허용된 지도 파일을 조회합니다.

팀은 5일간 정각 120회의 대여소별 상태와 예상 재고를 Lambda와 Athena SQL로 각각 계산했습니다. 최종 비교에서 **324,890건 중 불일치 0건**을 확인했습니다. 이 검증은 두 구현의 계산 일치도를 측정했습니다. 실제 재배치가 수요 예측에 미친 영향은 별도 평가가 필요합니다. [검증 방법과 결과](docs/operations.md#validation)

</details>

## 저장소 안내

| 경로 | 내용 |
| --- | --- |
| [src/lambda](src/lambda) · [src/common](src/common) | 실시간 수집과 지도 갱신 함수, 공통 API 처리 코드 |
| [infra/catalog](infra/catalog) | 회차별 재고 원본을 Athena에서 조회하는 테이블 정의 |
| [sql/mart](sql/mart) | 기상·시간대별 수요와 대여소 간 거리 계산에 사용한 팀 SQL |
| [docs/operations.md](docs/operations.md) | 결측 처리, 장애 감지, 판정 검증과 Silver 협업 기록 |

Python과 SQL 파일은 [팀 공개 버전 `cba7f49`](https://github.com/MainHHH/sesac-gongcha/tree/cba7f49ede24d1ace97a53700c533fcdfce08475)에서 발췌했습니다. 실행에는 팀의 AWS 리소스와 원천 API 설정이 필요합니다. 화면·아키텍처·시연 영상은 [이재민 팀장의 공개 포트폴리오](https://github.com/MainHHH/gongcha-portfolio/tree/95cf6f0a2cdddec16a77a59c4d38b321e9adb081/docs/portfolio)에 연결했습니다.
