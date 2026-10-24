# 신호와 전략 인터페이스

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies-English)

feature는 시장의 성질을 계산하고, target은 원하는 노출을 말하며, execution은 실제 주문·체결·점유 상태를 소유한다. 이 세 가지를 분리해야 feature 평가만으로 가상의 포지션이나 보유 시간이 생기지 않는다. [signals output](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs) · [execution feedback](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## 출력 타입

`SignalOutput`은 decision timestamp, bar close, interval, `Decision`, `accept`를 담는다. `Decision`은 `Target(Target)` 또는 `Flat(FlatReason)`다. Flat reason에 nonzero target을 함께 담는 조합은 없다. funding stale/missing slot로 flat을 출력하는 것과 warmup으로 아직 출력이 없는 것은 다른 사건이다. `accept`는 emitter가 새 rebalance를 수용했음을 나타내므로 target ticks가 같아도 quantity 재산출의 계기가 될 수 있다. [출력 정의](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs)

feature 타입은 주문 목표가 아니다. 예를 들어 관측의 점수·regime feature와 거래 비중을 분리하여 같은 숫자형이라는 이유로 실행에 흘려 넣지 않는다. `Target`은 별도의 도메인 범위와 변환 경계를 가진다. [feature](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/feature.rs) · [Target](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/target.rs)

## 현재 실행 계약

`TargetSignal::on_bar`는 causal bar/funding view와 engine-created read-only `BookState`를 받고 `StrategyOutput`을 돌려준다. BookState는 admitted money, 실제 position, mark, `ExecutionPhase`를 제공한다. 전략이 자기 내부 timer만으로 체결을 추정하지 않게 한다.

| directive | 의미 |
| --- | --- |
| `SetTarget` | 출력 target에 따른 의도 변경 |
| `Enter { event, hold }` | provenance와 actual-fill hold 조건이 있는 H4 진입 |
| `Keep` | 진단용 target 값이 달라도 현재 order/quantity를 바꾸지 않음 |

실행 phase는 `Flat`, `EntryPending`, 실제 `entered_at`을 가진 `Open`, `ExitPending`, `Adjusting`이다. pending 진입과 pending 청산도 점유 상태다. H4는 execution context가 없거나 지원하지 않는 Adjusting 상태면 오류를 낸다. [TargetSignal과 BookState](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [directive와 phase](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## H4는 directional fade다

H4 funding-crowding fade는 최근 settlement 합을 과거 분포와 비교해 crowded side를 찾고, 가격 확인 뒤 반대 방향으로 진입하는 **단일 USD-M 방향성 전략**이다. spot-long/perp-short carry인 C1과 다르다.

현재 H4 정책은 feature 결과를 `H4Opportunity`로 분리하고 원래 settlement/episode/crowd side를 보존한다. `ActualHold`는 **실제 성공한 entry fill**에서 보유 시간을 계산한다. 72/168시간이 지난 첫 scheduled H1 + 1ms decision에 exit를 요청한다. pending entry는 새로운 tail로 교체하지 않고, pending close 중에는 재진입하지 않는다. 0-lot 요청은 fill이 아니므로 hold를 시작하지 않는다. [H4 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/funding_fade.rs) · [ActualHold](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs) · [frozen amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

## warmup과 연구 실행 허용

scored start 이전에는 lookback을 채우는 `on_warmup_bar`만 사용한다. sizing, order, fill, funding settlement, equity score를 만들지 않는다. 첫 scored 결정은 실제 flat book에서 시작한다. warmup 상태나 feature상 hold가 실제 보유 포지션을 뜻하지 않는다. [run_targets 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

여러 first-batch/Batch2 family 구현이 존재하지만 코드 통합과 연구 시작 허용은 다르다. [PR #16](https://github.com/KimSeogyu/parangsae/pull/16)의 통합은 다른 family의 자동 실행 허가가 아니며 H3의 부족한 causal probe는 fail-closed다. family마다 prereg, source/use-time 계약, 실행 규칙, 평가 분모와 이력 한계를 확인해야 한다.

## 새 family를 추가할 때

1. feature 식과 target·entry·exit 정책을 구분한다.
2. 어떤 availability와 complete bar를 요구하는지 정한다.
3. actual execution feedback을 소비하고 fill을 추측하지 않는다.
4. warmup, missing/stale input, pending/zero-lot/terminal 상태를 관찰 가능한 case로 만든다.
5. 미래 입력 변경이 앞선 출력에 영향을 주지 않는지 확인한다.
6. 코드의 존재를 수익성·실행 허가·실거래 준비로 표현하지 않는다.

다음: [[백테스트와 회계|Backtesting%E2%80%90and%E2%80%90Accounting]].
