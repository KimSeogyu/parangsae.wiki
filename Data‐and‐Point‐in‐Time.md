# 데이터와 시점 정합성

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time-English)

시점 정합성은 의사결정에 필요한 값을 당시 사용할 수 있었는지 다룬다. parangsae는 이를 위해 원본 archive의 무결성, 저장된 fact의 정합성, 연구 시점의 가용성을 각각 관리한다. 이 문서는 공개 데이터 계약과 코드가 세 경계를 연결하는 방식을 설명한다.

## 수집과 저장 경계

수집기는 공개 Binance Vision archive에서 여덟 Tier-1 dataset을 읽는다. 대상은 UM kline, mark/index/premium kline, funding rate, metrics, book depth, spot kline이다. 현재 수집 경로는 API key 없이 동작하는 archive 처리이며, REST/WS 실시간 client와 주문 route는 구현 범위 밖에 있다. [collector 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [ingestion과 verify](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs)

데이터는 보통 UTC 일자별 `parquet/<dataset>/symbol=BTCUSDT/date=YYYY-MM-DD/part.parquet`에 저장한다. Application은 dataset과 물리 경로를 선택하고, 그 경로에서 읽은 baseline을 generated fold에 전달한다. 따라서 저장 경로와 loaded baseline의 일치는 application이 책임지고, fold는 전달받은 데이터의 병합을 담당한다. [storage wrapper](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/store.rs) · [generated fold 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 사건·가용성·수신 시각

| 타입 | 의미와 사용 기준 |
| --- | --- |
| `EventTs` | 사건이 발생한 시각. 실제 관측은 이보다 늦을 수 있다. |
| `AvailableTs` | 입력을 사용할 수 있다고 선언한 시각. 선언의 정확성은 데이터 계약에서 확보한다. |
| `ReceivedTs` | receipt 또는 수집 경계의 시각. 재구성 archive에서는 과거 실제 수신 시각과 구분한다. |
| `DecisionTime` | 소비자가 판단하는 시점. UTC 사건 시각과 단조 timeout 시계는 별도로 다룬다. |

`Observation::causal_at`은 `available <= decision`을 만족하는 입력에 private `Causal` view를 제공한다. `CausalWindow`는 이 view의 decision 적합성, availability 순서, 용량을 관리한다. 이 구조는 선언된 clock에 따라 접근을 제한하므로, 과거 최초 공개 시각과 availability 선언의 정확성은 별도의 출처 근거가 필요하다. [causal gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [window](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/window.rs)

## 봉의 시간 의미

Native 1분 봉은 open + 1분에 가용해진다. Resampling은 UTC 경계에 맞춰 연속된 분봉을 모으고, 모든 구성 행의 clock과 완전성을 확인한다. 누락되거나 지연된 행이 있으면 보간으로 완성 봉을 만들지 않는다. Native 완성 봉은 `end - 1ms`에 닫히고 `end`에 가용해진다. 일부 frozen SQL 파생 봉은 close를 `end - 1us`로 기록하므로, 두 경로를 비교할 때는 각각의 timestamp 규약을 적용한다. [resampling](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/resample.rs) · [재구성 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md)

## funding의 경제 시각과 지식 시각

Funding 정산은 settlement 시점의 **체결 전 포지션**을 기준으로 원장에 반영한다. 반면 rate feature는 해당 rate가 가용해진 뒤에만 값을 읽는다. Tape reader는 `max(stored_available, settlement + 60초)`로 이 시각을 정한다. 여기서 60초는 연구가 선언한 lag 가정이며, 역사적 network/publication delay를 측정한 값과 구분한다. [tape](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/tape.rs) · [시각 가정](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

이 차이는 신호와 자금에 각각 반영한다.

- `funding_visible`은 모든 행이 decision 전에 가용한 **가장 긴 저장 prefix**를 신호에 제공한다. Funding-time 순서와 availability 순서가 달라도 이 조건을 유지한다.
- 새 target engine의 `CashVisibility`는 원장에 기록된 funding 중 아직 알 수 없는 금액을 decision money에서 뺀다. Rate와 funding-notional의 **원래 mark availability의 최댓값**을 사용하며, 비단조 가용성도 처리한다. 이전 mark를 carry할 때도 원래 clock을 보존한다.

두 경로는 서로 다른 누수를 막는다. Feature gate는 숨겨진 rate의 직접 사용을 제한하고, decision-money gate는 그 rate가 늘린 cash를 sizing에 사용하는 간접 누수를 막는다. [funding prefix](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [money projection](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## 중복과 conflict

Generated partition fold는 같은 key의 canonical payload를 비교해 중복과 충돌을 구분한다. 같은 payload는 Same, 다른 payload는 Clash로 처리한다. 경제적 equality는 receipt provenance를 제외해 비교하되, complete row와 provenance의 복사본은 함께 보존한다.

충돌이 발생한 trial은 원래 baseline을 유지한 채 Refused로 끝난다. Accepted Write만 ordinary Parquet writer에 전달하고, Noop은 저장 작업 없이 끝낸다. Application은 Refused의 conflict log를 발생 순서대로 append하며, log 실패를 오류로 반환한다. 여러 log line·날짜·파일을 아우르는 atomicity는 별도 저장 계층의 과제로 남아 있다. [closed-fold 동작](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 저장 데이터 검증

Collector의 verify는 materialized coverage와 admitted archive를 기준으로 저장된 canonical fact를 비교한다. Coverage를 함께 사용하므로 partial-month에서 아직 수집하지 않은 날짜와 수집 후 삭제된 partition을 구분할 수 있다. Kline 검증은 admitted monthly/daily source union을 벗어난 surplus와 duplicate key를 거절한다. Metrics와 book depth는 normalized key와 complete canonical payload를 source archive와 대조한다. Daily archive의 날짜를 벗어난 행은 ingest write나 verify comparison에 들어가기 전에 거절한다. [verify 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs) · [coverage 수정 PR #3](https://github.com/KimSeogyu/parangsae/pull/3) · [kline PR #12](https://github.com/KimSeogyu/parangsae/pull/12) · [metrics/depth PR #21](https://github.com/KimSeogyu/parangsae/pull/21)

검증 결과의 적용 범위는 선택한 로컬 artifact와 admitted filename/partition이다. 제외된 archive, 무관한 디스크 partition, 전체 원천 coverage와 최초 공개 시각은 각각 별도 확인이 필요하다.

## 연구별 데이터 계약

| 계약 | 적용 범위 |
| --- | --- |
| wider v0.4 read path | 원래의 coverage·exclusion·출처 계약 |
| H1/H2 reconstructed snapshot | 완료된 특정 diagnostic의 새 source choice와 clock 한계 |
| H4 2026-10-24 amendment | 새 H4 연구의 actual-fill·causal money·fixed terminal 계약 |
| C1 candidate | 미등록 설계 후보이며 dataset admission 없음 |

각 연구는 해당 source와 use-time 계약에 따라 데이터를 사용한다. H1/H2에서 수용한 출처도 H4/H5/C1에서는 별도의 admission을 거치며, 특정 두 분의 mark carry 허용은 그 구간에만 적용한다. 공개 계약에는 funding settlement mark의 부재, archive ReceivedTs의 한계, 불완전한 탐색 이력이 기록되어 있다. Holdout은 `2025-10-01 00:00 UTC`부터 닫혀 있으므로, 문서와 source checksum을 확인한 뒤에도 접근·실행에는 별도 승인이 필요하다. [read path](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/research-read-path.md) · [H1/H2 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 상태](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

다음: [신호와 전략 인터페이스](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies).
