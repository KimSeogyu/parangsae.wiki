# 백테스트와 회계

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting-English)

연구 경로에서 `backtest`는 tape, 의사결정, 체결 가정을 연결하고 `sim::Ledger`는 그 결과를 회계에 반영한다. 이 페이지는 현재 H4 causal execution 계약을 적용한 공통 **`run_targets` 경로**를 중심으로 설명한다. 저수준 `run` API와 과거 sealed 결과는 각각의 시간 규약을 유지한다. [두 engine entry point](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## 경제적 현금과 의사결정 자금

Funding은 정산 시점에 경제적 cashflow가 되지만, 전략이 그 금액을 사용할 수 있는 시점은 rate와 mark의 availability에 따라 정해진다. 원장은 모든 cashflow를 보존하고, `FundingDependency`는 settlement, original mark identity, 두 availability의 최댓값을 보관한다.

`CashVisibility`는 아직 가용하지 않은 cash를 제외한 projection을 만들고, private `VisibleEquity`/`BookState` 경계로 전달한다. Sizing, affordability, control은 이 projection을 사용한다. Projection을 만들 수 없으면 처리를 실패로 끝내며 raw economic cash로 대체하지 않는다. [CashVisibility](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## 같은 분 경계의 순서

새 H4 amendment의 R2 계약은 minute open `T`에서 의사결정, funding 정산, 체결을 다음 순서로 연결한다.

1. Delay 없는 H1/H2의 `D = T` callback이 slot-T funding 정산 전에 decision equity와 order authority를 동결한다.
2. Slot-T funding을 체결 전 포지션에 반영한다.
3. Original-mark clock과 admitted money로 control을 처리한다. 새 ruin trigger는 pending을 취소할 수 있으며, liquidation은 이미 처리한 open보다 뒤에서 실행한다.
4. 살아 있는 eligible pending order를 frozen authority로 처리한다. Fixed terminal boundary에서는 해당 종료 규칙을 적용한다.
5. H4의 `T + 1ms` callback이 그때 가용한 정보를 읽는다. 이 결정의 fill은 이미 지난 `T` open보다 뒤에서 가능하다.

이는 계약이 정의한 시간 순서다. 구현 loop는 이전 bar의 마지막 단계에서 다음 boundary의 zero-delay callback을 평가할 수 있다. 과거 sealed H1/H2 결과를 읽을 때는 그 결과에 적용한 원래 convention을 따른다. [R2/R3 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [run_targets](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## Pending intent와 실제 체결 가격

새 sized intent는 target, accept, admitted decision equity, origin clock, refusal history를 함께 보존한다. Quantity는 잠정 market quantity를 미리 만드는 대신 **실제 adverse modeled fill price**에서 lot step에 맞춰 계산한다. Pending target/accept가 같거나 `Keep`을 받으면 원래 authority를 유지하고, 청산 주문에는 실제 held lots를 사용한다.

`count == 0`인 분에는 pending order를 유지한 채 체결을 거절한다. 여러 filler minute을 기다리더라도 refused-fill counter는 주문당 한 번만 증가한다. H4 hold는 실제 fill에서 시작하므로 0-lot은 hold를 시작하지 않는다. 실제 진입을 기준으로 계산한 exit decision이 development end 이상이면 해당 진입을 boundary drop으로 기록한다. [pending과 settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs) · [H4 execution types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## 예정 종료와 Ruin 청산

현재 H4/WF 계약은 `flatten_before`가 있는 scored window와 development 종료의 exit key를 미리 고정한다. Key는 **exclusive end 직전의 예정된 1분 open**, 즉 `end - 60초`다. 이 시각은 미래 trade count와 관계없이 유지되며, book이 flat이어도 남은 pending risk를 취소한다. 보유 포지션을 이 key에서 청산할 수 없으면 전체 trial을 technical failure로 처리한다. 종료 가격을 과거로 옮기거나 holdout으로 체결을 넘기는 방식은 허용하지 않는다.

Ruin control은 original mark와 projected money가 admitted된 뒤 nonpositive equity를 감지한다. 새 liquidation은 trigger보다 엄격히 늦은 eligible open에서 실제 held lots를 닫는다. Funding과 비용은 실제 flat이 될 때까지 계속 반영한다. 미리 독립적으로 정한 Terminal intent에는 계약상 same-key 예외를 적용하되, close는 한 번만 기록한다.

Hidden-money/control divergence, 필요한 control 부재, overflow, 경계 전 청산 불가는 모두 technical failure로 반환한다. 보고서는 이를 FLAT, 0 수익률 또는 성공한 부분 결과와 구분한다. [terminal/ruin 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## fixed-point Ledger

`Ledger`는 cash, signed position, fees_paid, funding_net을 private 상태로 관리한다. Fill마다 slippage, fee, 다음 cash/position을 먼저 계산하고, 전체 상태가 유효하면 함께 commit한다. `Costs`는 Default 없이 명시적으로 구성하므로, 0 비용 시나리오도 값으로 지정한다.

- 가격·수량은 `10^8` tick scale을 따른다.
- BUY/SELL quote와 지출·수입은 보수적인 정수 rounding을 적용한다.
- funding cash change의 부호는 `-(position × mark × rate)`다. 양의 rate에서 long은 지급하고 short는 수취한다.
- 단일 Ledger equity는 cash + marked signed position이다.

Carry 회계는 spot cash와 derivative collateral을 분리하는 [별도 CarryLedger](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle)를 사용한다. 이 구분은 perpetual short principal을 가용 자본으로 잘못 계산하는 일을 막는다. 단일 Ledger와 carry account의 잔액은 각각의 회계 모델에 따라 해석한다. [회계 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [carry 회계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## walk-forward와 보고서

Walk-forward는 train 구간에서 config를 선택한 뒤 분리된 test 구간에서 평가한다. Fee scenario와 slippage stress는 명시적으로 구분하며, FLAT days도 평가 분모에 포함한다. Trade count는 실제 settled rebalance를 세고, signal callback 횟수는 별도로 다룬다. 판정에는 exact median gate를 사용하고, 표시할 때만 rounding을 적용한다. [walk-forward](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/walkforward.rs) · [batch reporting](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/wfbatch.rs) · [통합 검토 PR #16](https://github.com/KimSeogyu/parangsae/pull/16)

H4 보고서는 raw stream을 축약하기 전에 원래 crowd side/event/episode와 actual fees/slippage/funding을 보존한다. Forced trigger와 actual close도 따로 기록해 청산 요청과 실제 종료를 구분한다. Reset-fold cash basis의 side P&L과 compounded fold concentration은 서로 다른 분모를 사용한다.

`G = N + fees + slippage - F`는 기록된 손익에서 비용과 funding을 더하고 빼는 accounting addback이다. 비용이 없는 조건으로 전략을 다시 실행한 결과와 구분하며, `F/G`는 `G > 0`일 때만 정의한다. [H4 reducer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/h4_report.rs) · [보고 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

전략 edge를 평가할 때는 회계와 보고서의 재현성에 더해 availability 가정, 불완전한 탐색 이력, 닫힌 holdout을 함께 고려한다. 다음: [Risk와 주문 lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle).
