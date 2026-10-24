# 신호와 전략 인터페이스

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies-English)

전략의 계산과 실행은 feature, target, execution의 세 단계로 나뉜다. Feature가 시장의 성질을 계산하면 target이 원하는 노출을 나타내고, execution이 실제 주문·체결·점유 상태를 관리한다. 포지션과 보유 시간은 이 마지막 단계의 실행 결과에서 정해진다. [signals output](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs) · [execution feedback](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## 출력 타입

`SignalOutput`은 decision timestamp, bar close, interval, `Decision`, `accept`를 담는다. `Decision`은 `Target(Target)`과 `Flat(FlatReason)` 중 하나를 선택하므로, Flat reason과 nonzero target이 한 출력에 섞이지 않는다. Funding의 stale/missing slot로 내보낸 flat은 명시적인 판단 결과이고, warmup 중 출력이 없는 상태와 구분한다.

`accept`는 emitter가 새 rebalance를 수용했음을 나타낸다. 따라서 target ticks가 같아도 `accept`가 바뀌면 quantity를 다시 산출할 수 있다. [출력 정의](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs)

관측 점수와 regime feature는 시장을 설명하는 값이고, `Target`은 실행할 거래 비중을 나타내는 값이다. 구현은 두 역할을 별도 타입으로 나누며, `Target`에 고유한 도메인 범위와 변환 경계를 둔다. 같은 숫자 표현을 쓰더라도 실행에는 이 변환을 거친 값이 들어간다. [feature](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/feature.rs) · [Target](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/target.rs)

## 현재 실행 계약

`TargetSignal::on_bar`는 causal bar/funding view와 engine이 만든 읽기 전용 `BookState`를 받아 `StrategyOutput`을 반환한다. `BookState`에는 admitted money, 실제 position, mark, `ExecutionPhase`가 담긴다. 전략은 내부 timer의 추정 대신 이 실행 상태를 기준으로 다음 동작을 정한다.

| Directive | 동작 |
| --- | --- |
| `SetTarget` | 출력 target에 맞춰 주문 의도를 변경한다. |
| `Enter { event, hold }` | Provenance와 actual-fill hold 조건을 담아 H4 진입을 요청한다. |
| `Keep` | 진단용 target 값과 관계없이 현재 order/quantity를 유지한다. |

실행 phase는 `Flat`, `EntryPending`, `Open`, `ExitPending`, `Adjusting`으로 나뉜다. `Open`은 실제 `entered_at`을 가지며, pending 진입과 pending 청산도 book을 점유한다. H4는 이 실행 맥락을 요구하므로 context가 없거나 지원하지 않는 Adjusting 상태를 만나면 오류를 반환한다. [TargetSignal과 BookState](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [directive와 phase](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## H4 funding-crowding fade

H4는 최근 funding settlement의 합을 과거 분포와 비교해 crowded side를 찾는다. 가격 확인 조건을 만족하면 반대 방향으로 진입하는 **단일 USD-M 방향성 전략**이다. C1의 spot-long/perp-short carry는 별도의 두-leg 전략에 해당한다.

H4 정책은 feature 결과를 `H4Opportunity`로 전달하면서 원래 settlement, episode, crowd side를 보존한다. 진입 후에는 `ActualHold`가 **실제 성공한 entry fill**부터 보유 시간을 센다. 72/168시간이 지난 첫 scheduled H1 + 1ms decision에서 exit를 요청한다.

Pending entry는 원래 event를 유지하고, 새로운 tail로 교체하지 않는다. Pending close가 끝나야 다시 진입할 수 있다. 보유 시간도 실제 fill을 기준으로 시작하므로, 0-lot 요청은 hold를 시작하지 않는다. [H4 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/funding_fade.rs) · [ActualHold](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs) · [frozen amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

## Warmup과 연구 시작 조건

Scored start 이전에는 `on_warmup_bar`가 lookback만 채운다. Sizing, order, fill, funding settlement, equity score는 scored 구간에서 처리하며, 첫 scored 결정은 실제 flat book에서 시작한다. 따라서 warmup이나 feature 내부의 hold 상태와 실제 보유 포지션을 구분할 수 있다. [run_targets 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

First-batch와 Batch2의 여러 family가 [PR #16](https://github.com/KimSeogyu/parangsae/pull/16)을 통해 통합되었다. 연구를 시작하려면 각 family의 prereg, source/use-time 계약, 실행 규칙, 평가 분모와 이력 한계를 별도로 확인해야 한다. 코드 통합만으로 다른 family의 실행이 허용되지는 않으며, H3는 causal probe가 부족하면 fail-closed로 처리한다.

## 새 family를 추가할 때

1. Feature 식과 target·entry·exit 정책을 분리한다.
2. 필요한 availability와 complete bar 조건을 정의한다.
3. 실제 execution feedback을 사용해 체결 상태를 판단한다.
4. Warmup, missing/stale input, pending/zero-lot/terminal 상태를 관찰 가능한 case로 만든다.
5. 미래 입력을 바꿔도 앞선 출력이 유지되는지 확인한다.
6. 수익성 근거, 연구 실행 승인, 실거래 준비 상태를 구현 상태와 구분해 기록한다.

다음: [백테스트와 회계](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting).
