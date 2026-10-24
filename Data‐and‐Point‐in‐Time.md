# 데이터와 시점 정합성

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time-English)

숫자가 파일과 일치한다는 것과 의사결정 당시 알 수 있었다는 것은 다른 주장이다. parangsae는 archive 무결성, 저장된 fact의 정합성, 연구 시점의 가용성을 구분한다. 이 문서는 실데이터 재검사 결과가 아니라 코드와 공개 데이터 계약을 설명한다.

## 수집과 저장 경계

현재 작동하는 수집 경로는 공개 Binance Vision archive다. UM kline, mark/index/premium kline, funding rate, metrics, book depth, spot kline의 여덟 Tier-1 dataset을 처리한다. REST/WS 모듈의 존재는 작동하는 실시간 client를 뜻하지 않는다. API key나 주문 route는 사용하지 않는다. [collector 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [ingestion과 verify](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs)

일반 저장 layout은 UTC 일자별 `parquet/<dataset>/symbol=BTCUSDT/date=YYYY-MM-DD/part.parquet`다. 물리 경로, dataset 선택, loaded baseline이 올바른지는 application boundary 책임이다. generated fold가 그 경로의 권한까지 보장하지 않는다. [storage wrapper](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/store.rs) · [generated fold 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 세 시각

| 타입 | 뜻 | 주의점 |
| --- | --- | --- |
| `EventTs` | 사건의 시각 | 곧바로 관측 가능했다는 뜻이 아님 |
| `AvailableTs` | 입력으로 사용할 수 있다고 선언한 시각 | 잘못된 선언을 Causal이 스스로 복구하지 못함 |
| `ReceivedTs` | receipt 또는 수집 경계의 시각 | 재구성 archive에서 과거 실제 수신 시각이 아닐 수 있음 |
| `DecisionTime` | 소비자의 판단 시점 | UTC 사건과 단조 timeout 시계를 구분해야 함 |

`Observation::causal_at`은 `available <= decision`일 때만 private `Causal` view를 만든다. `CausalWindow`는 view의 decision 적합성, availability 순서, cap을 다룬다. 이 보장은 **선언된 clock에 대한 접근 제어**이지 과거 최초 공개의 입증이 아니다. [causal gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [window](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/window.rs)

## 봉의 시간 의미

native 1분 봉의 availability는 open + 1분이다. native resampling은 완전하고 연속인 UTC-aligned 분봉과 구성 행의 clock을 요구한다. 누락·지연 행을 임의로 보간해 완성 봉으로 만들지 않는다. native 완성 봉의 close는 `end - 1ms`, availability는 `end`다. frozen SQL의 일부 파생 close는 `end - 1us`이므로 동일 timestamp 규약으로 취급하면 안 된다. [resampling](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/resample.rs) · [재구성 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md)

## funding의 경제 시각과 지식 시각

funding은 settlement 시점의 **체결 전 포지션**에 경제적으로 반영한다. rate feature는 effective availability 이후에만 읽는다. tape reader는 `max(stored_available, settlement + 60초)`를 사용한다. 60초는 이 연구의 선언된 lag 가정이지 측정된 역사적 network/publication delay가 아니다. [tape](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/tape.rs) · [시각 가정](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

두 가시성 경로를 구분한다.

- `funding_visible`은 모든 행이 decision 전에 가용한 **가장 긴 저장 prefix**를 신호에 제공한다. funding-time 정렬만으로 availability 정렬을 가정하지 않는다.
- 새 target engine의 `CashVisibility`는 이미 경제 원장에 기록된 funding 중 아직 알 수 없는 금액을 decision money에서 뺀다. rate와 funding-notional의 **원래 mark availability의 최댓값**을 사용하며 비단조 가용성도 처리한다. carry한 mark의 원래 clock을 보존한다.

즉 숨겨진 rate를 직접 읽지 않더라도, 그 rate로 이미 불어난 cash를 sizing에 쓰면 누수가 생긴다. feature gate와 decision-money gate가 모두 필요하다. [funding prefix](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [money projection](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## 중복과 conflict

generated partition fold는 같은 key·같은 canonical payload를 Same으로, 다른 payload를 Clash로 다룬다. receipt provenance는 경제적 equality에서 제외되지만 complete row/provenance 복사는 보존한다. conflict가 있으면 해당 trial을 Refused로 끝내고 원래 baseline을 유지한다. accepted Write만 ordinary Parquet writer에 전달한다. Noop은 물리 write를 하지 않는다. Refused의 conflict log는 순서대로 append하며 log 실패는 오류다. 여러 log line·날짜·파일에 대한 atomicity는 없다. [closed-fold 동작](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## verify가 확인하는 범위

현재 검증은 materialized coverage와 admitted archive들을 바탕으로 저장된 canonical fact를 비교한다. partial-month의 미수집 날짜와 실제 수집 partition 삭제를 구분한다. kline은 admitted monthly/daily source union에 없는 surplus와 duplicate key를 거절한다. metrics와 book depth도 normalized key와 complete canonical payload를 source archive와 비교한다. daily archive의 날짜와 다른 행은 ingest write 또는 verify comparison 전에 거절한다. [verify 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs) · [coverage 수정 PR #3](https://github.com/KimSeogyu/parangsae/pull/3) · [kline PR #12](https://github.com/KimSeogyu/parangsae/pull/12) · [metrics/depth PR #21](https://github.com/KimSeogyu/parangsae/pull/21)

성공은 선택한 로컬 artifact와 admitted filename/partition 범위의 성공이다. 제외된 archive 이름, 무관한 디스크 partition, 전체 원천 완전성, 최초 공개 시각을 인증하지 않는다.

## 연구별 계약을 섞지 않기

| 계약 | 적용 범위 |
| --- | --- |
| wider v0.4 read path | 원래의 coverage·exclusion·출처 계약 |
| H1/H2 reconstructed snapshot | 완료된 특정 diagnostic의 새 source choice와 clock 한계 |
| H4 2026-10-24 amendment | 새 H4 연구의 actual-fill·causal money·fixed terminal 계약 |
| C1 candidate | 미등록 설계 후보이며 dataset admission 없음 |

H1/H2의 source acceptance를 H4/H5/C1에 자동 적용하지 않는다. 두 분의 특정 mark carry는 generic gap permission이 아니다. funding associated settlement mark 부재, archive ReceivedTs의 한계, 불완전한 탐색 이력은 공개 계약에 남아 있다. holdout은 `2025-10-01 00:00 UTC`부터 닫혀 있다. 문서 설명이나 source checksum은 접근·실행 승인을 대신하지 않는다. [read path](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/research-read-path.md) · [H1/H2 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 상태](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

다음: [[신호와 전략 인터페이스|Signals%E2%80%90and%E2%80%90Strategies]].
