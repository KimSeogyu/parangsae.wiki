# Backtesting and accounting

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting) · **English**

In the research path, `backtest` coordinates tape, decisions, and fill assumptions. `sim::Ledger` owns accounting. The current H4 causal-execution changes apply to the common **`run_targets` path**. They do not retroactively establish the same clock rules for the lower-level `run` API or sealed historical results. [Two engine entry points](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## When money exists and when it becomes known

The ledger preserves every economic funding cashflow. However, sizing, affordability, and control cannot use that cashflow while its rate or mark remains unavailable. `FundingDependency` stores the settlement, original mark identity, and later of the two availability times.

`CashVisibility` removes unavailable cashflows from its projection. It supplies that projection through private `VisibleEquity` and `BookState` boundaries. Failure does not permit a fallback to raw economic cash. [CashVisibility](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## Order at the same minute boundary

The new H4 amendment defines R2 order at minute open `T` as follows.

1. The zero-delay H1/H2 callback at `D = T` freezes decision equity and order authority before slot-T funding settlement.
2. Slot-T funding enters the economic ledger using the position before the fill.
3. Control uses the original mark clock and admitted money. A new ruin trigger can cancel pending activity. Its liquidation cannot reuse an open that the engine already processed.
4. An eligible surviving pending order uses its frozen authority. The fixed terminal rule applies where necessary.
5. The H4 callback at `T + 1ms` reads only information available then. Open `T` has already passed and cannot fill this decision.

This list describes the contract's time order. The implementation can evaluate a zero-delay callback for the next boundary in the final stage of the preceding bar. Sealed historical H1/H2 results retain their original convention. [R2 and R3 contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [run_targets](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## Pending intent and actual-fill sizing

A new sized intent preserves its target, accept value, admitted decision equity, origin clock, and refusal history. It does not first create a provisional market quantity. It calculates quantity on the lot grid at the **actual adverse modeled fill price**. An unchanged pending target/accept or `Keep` preserves the original authority. A closing order uses the actual held lots.

A minute with `count == 0` refuses the fill and preserves the pending order. An order increases the refused-fill counter only once, even if it waits through several filler minutes. Zero lots are not a fill and do not arm an H4 hold. An H4 entry records a boundary drop if its actual-fill-based exit decision reaches or exceeds the development end. [Pending intent and settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs) · [H4 execution types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## Separate terminal exits from ruin

The current H4/WF contract uses fixed exits for scored windows with `flatten_before` and for the development end. The exit key is the **scheduled one-minute open immediately before the exclusive end**, or `end - 60 seconds`. The engine does not scan future trade counts to select an earlier tradable open. At this key, it cancels pending risk even if the book is flat.

If a held position cannot close at that key, the whole trial fails technically. The engine does not return to an earlier price or cross into the holdout for a fill.

Ruin control uses admitted original marks and projected money to detect nonpositive equity. A new liquidation closes actual held lots at an eligible open strictly after its trigger. Funding and costs continue until the position is actually flat. A separately predeclared Terminal intent has the contract's same-key exception, but the engine records only one close.

Hidden-money/control divergence, unavailable required control, overflow, and failure to liquidate before the boundary remain technical failures. They do not become FLAT, zero return, or a successful partial result. [Terminal and ruin contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [Engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

## Fixed-point Ledger

`Ledger` privately owns cash, signed position, fees_paid, and funding_net. It calculates slippage, fees, and the next cash and position values before committing a valid complete state. `Costs` has no Default. Even zero costs require explicit values.

- Prices and quantities use a `10^8` tick scale.
- BUY/SELL quotes, expenditure, and proceeds use conservative integer rounding.
- The funding cashflow sign follows `-(position × mark × rate)`. With a positive rate, a long pays and a short receives funding.
- Single-position Ledger equity is cash plus the marked signed position.

This Ledger is not a carry account with separate spot cash and derivative collateral. Mixing the models can incorrectly treat perpetual short principal as available capital. Carry uses a [separate CarryLedger](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English). [Accounting implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [Carry accounting](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## Walk-forward and reports

Walk-forward selects a configuration in train and evaluates it in a separate test window. Fee scenarios and slippage stress remain explicit and separate. FLAT days stay in the denominator. Trade counts use actual settled rebalances, not signal callback counts. Exact median gates remain separate from display rounding. [Walk-forward](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/walkforward.rs) · [Batch reporting](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/wfbatch.rs) · [Integration review PR #16](https://github.com/KimSeogyu/parangsae/pull/16)

H4 reports record original crowd side, event, and episode before reduction of the raw stream. They also record actual fees, slippage, funding, forced triggers, and actual closes. Side P&L on a reset-fold cash basis differs from compounded fold concentration. Their denominators are different.

`G = N + fees + slippage - F` is an accounting addback, not a no-cost rerun. The report gives `F/G` only when `G > 0`. [H4 reducer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/h4_report.rs) · [Reporting contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

Verified accounting and reproducible reports do not establish strategy edge. Availability assumptions, incomplete search history, and the closed holdout remain separate limits. Next: [Risk and order lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle-English).
