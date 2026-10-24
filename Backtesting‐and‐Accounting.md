# 백테스트와 회계

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting-English)

연구 경로는 `backtest`가 tape·의사결정·체결 가정을 조정하고 `sim::Ledger`가 회계를 소유한다. 현재 H4 causal execution 수정은 공통 **`run_targets` 경로**에 적용된다. 저수준 `run` API와 과거 sealed 결과까지 같은 시간 규약을 따랐다고 소급하지 않는다. [두 engine entry point](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## 돈이 발생한 시각과 알 수 있는 시각

원장은 모든 경제적 funding cashflow를 보존한다. 그러나 그 cashflow를 만든 rate 또는 mark가 decision에 아직 보이지 않으면 sizing·affordability·control에 쓸 수 없다. `FundingDependency`는 settlement와 original mark identity 및 두 availability의 최댓값을 보관한다. `CashVisibility`가 미가용 cash를 제외한 projection을 만들어 private `VisibleEquity`/`BookState` 경계로 전달한다. 실패하면 raw economic cash를 fallback으로 쓰지 않는다. [CashVisibility](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## 같은 분 경계의 순서

새 H4 amendment의 R2 계약에서 minute open `T`를 다음처럼 읽는다.

1. delay 없는 H1/H2의 `D = T` callback은 slot-T funding 정산 전에 decision equity와 order authority를 동결한다.
2. slot-T funding은 체결 전 포지션에 경제적으로 반영한다.
3. original-mark clock과 admitted money에 따른 control을 처리한다. 새 ruin trigger는 pending을 취소할 수 있으나 이미 처리한 open을 다시 쓰지 않는다.
4. 살아 있는 eligible pending order를 frozen authority로 처리한다. fixed terminal boundary가 있으면 그 규칙이 적용된다.
5. H4의 `T + 1ms` callback은 그때 가용한 정보만 읽는다. `T` open은 이미 지나갔으므로 이 결정의 fill이 될 수 없다.

이 설명은 계약상의 시간 순서다. 구현 loop의 이전 bar 마지막 단계에서 다음 boundary의 zero-delay callback을 평가하는 표현과 혼동하지 않는다. 과거 sealed H1/H2 결과는 원래 convention을 유지한다. [R2/R3 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [run_targets](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## pending과 actual-fill sizing

새 sized intent는 target, accept, admitted decision equity, origin clock과 refusal history를 보존한다. provisional market quantity를 먼저 만들지 않고 **실제 adverse modeled fill price**에서 lot step에 맞춰 quantity를 계산한다. 같은 pending target/accept 또는 `Keep`은 원래 authority를 보존한다. 이미 열린 포지션의 청산은 실제 held lots를 사용한다.

`count == 0` minute에서는 체결을 거절하고 pending을 유지한다. 같은 주문이 여러 filler minute을 기다려도 refused-fill counter는 주문당 한 번 증가한다. 0-lot은 fill이 아니며 H4 hold를 arm하지 않는다. H4 실제 진입에서 계산한 exit decision이 development end 이상이면 경계 drop으로 기록한다. [pending과 settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs) · [H4 execution types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## terminal과 ruin을 구분하기

현재 H4/WF 계약에서 `flatten_before`로 지정한 scored window와 development 종료는 **exclusive end 직전의 예정된 1분 open**, 즉 `end - 60초`로 미리 정한다. 미래의 trade count를 스캔해 더 이른 tradable open을 선택하지 않는다. 이 시점에는 flat이어도 pending risk를 취소한다. held position의 그 close가 unfillable이면 전체 trial을 technical failure로 남긴다. 이전 가격으로 되돌리거나 holdout을 넘어 체결하지 않는다.

ruin control은 original mark와 projected money가 admitted된 뒤 nonpositive equity를 감지한다. 새 liquidation은 trigger보다 엄격히 늦은 eligible open에서 실제 held lots를 닫으며, 실제 flat까지 funding·비용이 계속된다. 독립적으로 미리 정해진 Terminal intent는 계약상 같은 key 예외가 있으나 close는 한 번만 기록한다. hidden-money/control divergence, 필요한 control 부재, overflow, 경계 전 청산 불가를 FLAT·0 수익률·성공한 부분 결과로 바꾸지 않는다. [terminal/ruin 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## fixed-point Ledger

`Ledger`는 cash, signed position, fees_paid, funding_net을 private하게 소유한다. fill의 slippage, fee, 다음 cash/position을 계산한 뒤 유효한 전체 상태를 commit한다. `Costs`에는 Default가 없어 0 비용도 명시해야 한다.

- 가격·수량은 `10^8` tick scale을 따른다.
- BUY/SELL quote와 지출·수입은 보수적인 정수 rounding을 적용한다.
- funding cash change의 부호는 `-(position × mark × rate)`다. 양의 rate에서 long은 지급하고 short는 수취한다.
- 단일 Ledger equity는 cash + marked signed position이다.

이 Ledger는 별도 spot cash와 derivative collateral을 가진 carry account가 아니다. 서로 다른 회계 모델을 섞으면 perpetual short principal을 가용 자본으로 잘못 계산할 수 있다. carry에는 [[별도 CarryLedger|Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle]]를 사용한다. [회계 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [carry 회계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## walk-forward와 보고서

walk-forward는 train에서 config를 선택하고 분리된 test에서 평가한다. fee scenario와 slippage stress는 명시적으로 구분한다. FLAT days를 denominator에서 빼거나 실제 settled rebalance 대신 signal callback 수를 trade count로 쓰지 않는다. exact median gate와 표시용 rounding도 구별한다. [walk-forward](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/walkforward.rs) · [batch reporting](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/wfbatch.rs) · [통합 검토 PR #16](https://github.com/KimSeogyu/parangsae/pull/16)

H4 보고서는 raw stream이 축약되기 전에 원래 crowd side/event/episode, actual fees/slippage/funding, forced trigger와 actual close를 기록한다. reset-fold cash basis의 side P&L과 compounded fold concentration은 분모가 다르다. `G = N + fees + slippage - F`는 accounting addback이며 no-cost 재실행이 아니다. `F/G`는 `G > 0`일 때만 정의한다. [H4 reducer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/h4_report.rs) · [보고 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

검증된 회계와 재현 가능한 보고는 전략 edge의 증거가 아니다. 가용성 가정·불완전한 탐색 이력·닫힌 holdout은 별도의 한계로 남는다. 다음: [[Risk와 주문 lifecycle|Execution%E2%80%90Lifecycle]].
