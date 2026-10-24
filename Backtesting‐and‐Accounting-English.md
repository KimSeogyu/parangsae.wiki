# Backtesting and accounting

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting) · **English**

In the research path, `backtest` connects tape, decisions, and fill assumptions, while `sim::Ledger` records their accounting effects. This page focuses on the common **`run_targets` path** under the current H4 causal-execution contract. The lower-level `run` API and sealed historical results retain their respective clock conventions. [Two engine entry points](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## Economic cash and decision money

Funding becomes an economic cashflow at settlement, while rate and mark availability determine when a strategy can use that money. The ledger preserves every cashflow. `FundingDependency` records the settlement, original mark identity, and later of the two availability times.

`CashVisibility` projects cash after removing unavailable cashflows, then supplies the result through private `VisibleEquity` and `BookState` boundaries. Sizing, affordability, and control use this projection. If projection fails, processing fails rather than substituting raw economic cash. [CashVisibility](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## Order at the same minute boundary

The new H4 amendment defines R2 order at minute open `T`, connecting decisions, funding settlement, and fills as follows.

1. The zero-delay H1/H2 callback at `D = T` freezes decision equity and order authority before slot-T funding settlement.
2. Slot-T funding enters the economic ledger using the position before the fill.
3. Control uses the original mark clock and admitted money. A new ruin trigger can cancel pending activity; liquidation uses an open after any already processed open.
4. An eligible surviving pending order uses its frozen authority. The fixed terminal rule applies at the relevant boundary.
5. The H4 callback at `T + 1ms` reads information available then. Its fill must occur after the already-processed open `T`.

This sequence describes the contract's time order. The implementation can evaluate the next boundary's zero-delay callback in the preceding bar's final stage. Sealed historical H1/H2 results retain the original convention used for those results. [R2 and R3 contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [run_targets](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## Pending intent and actual fill price

A new sized intent preserves its target, accept value, admitted decision equity, origin clock, and refusal history. Quantity calculation uses the lot grid at the **actual adverse modeled fill price**, rather than a provisional market quantity. An unchanged pending target/accept or `Keep` preserves the original authority, while a closing order uses actual held lots.

A minute with `count == 0` refuses the fill and preserves the pending order. The refused-fill counter increases once per order, including orders that wait through several filler minutes. An H4 hold starts with an actual fill, so zero lots leave the hold unstarted. An entry becomes a boundary drop if its actual-fill-based exit decision reaches or exceeds the development end. [Pending intent and settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs) · [H4 execution types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## Scheduled exits and ruin liquidation

The current H4/WF contract fixes an exit key for scored windows with `flatten_before` and for the development end. This key is the **scheduled one-minute open immediately before the exclusive end**, or `end - 60 seconds`. It stays fixed regardless of future trade counts. At this key, the engine cancels pending risk even when the book is flat.

If a held position cannot close at this key, the whole trial fails technically. The fixed boundary excludes backdated fills at an earlier price and fills beyond the holdout boundary.

Ruin control detects nonpositive equity after admission of original marks and projected money. A new liquidation closes actual held lots at an eligible open strictly after its trigger. Funding and costs continue until the position is actually flat. An independently predeclared Terminal intent has the contract's same-key exception, with only one recorded close.

Hidden-money/control divergence, unavailable required control, overflow, and failure to liquidate before the boundary return technical failures. Reports keep these failures separate from FLAT, zero return, and successful partial results. [Terminal and ruin contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [Engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## Fixed-point Ledger

`Ledger` privately owns cash, signed position, fees_paid, and funding_net. For each fill, it calculates slippage, fees, and the next cash and position values, then commits the complete valid state. `Costs` requires explicit construction without Default, including explicit values for a zero-cost scenario.

- Prices and quantities use a `10^8` tick scale.
- BUY/SELL quotes, expenditure, and proceeds use conservative integer rounding.
- The funding cashflow sign follows `-(position × mark × rate)`. With a positive rate, a long pays and a short receives funding.
- Single-position Ledger equity is cash plus the marked signed position.

Carry accounting uses a [separate CarryLedger](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English) that separates spot cash from derivative collateral. This distinction prevents perpetual short principal from appearing as available capital. Interpret single-position Ledger balances and carry balances under their respective accounting models. · [Accounting implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [Carry accounting](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## Walk-forward and reports

Walk-forward selects a configuration in train and evaluates it in a separate test window. Fee scenarios and slippage stress remain explicit and separate, and FLAT days stay in the evaluation denominator. Trade counts measure actual settled rebalances rather than signal callbacks. Exact median gates determine acceptance; display rounding controls presentation. [Walk-forward](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/walkforward.rs) · [Batch reporting](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/wfbatch.rs) · [Integration review PR #16](https://github.com/KimSeogyu/parangsae/pull/16)

H4 reports preserve original crowd side, event, episode, and actual fees, slippage, and funding before reducing the raw stream. Separate forced-trigger and actual-close records distinguish a liquidation request from its completion. Side P&L on a reset-fold cash basis and compounded fold concentration use different denominators.

`G = N + fees + slippage - F` is an accounting addback based on recorded P&L, costs, and funding. It differs from a strategy rerun under zero costs. The report defines `F/G` only when `G > 0`. [H4 reducer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/h4_report.rs) · [Reporting contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

Strategy-edge evaluation requires accounting and report reproducibility together with consideration of availability assumptions, incomplete search history, and the closed holdout. Next: [Risk and order lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle-English).
