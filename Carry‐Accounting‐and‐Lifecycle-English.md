# Carry accounting and lifecycle

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle) · **English**

The current carry implementation provides **bounded accounting and lifecycle support for synthetic inputs**. It handles one funded spot-long/USD-M-short pair. `CarryEngine` and `CarryLedger` exist in the source. There is no historical-price runner, exchange transport, or production journal. The separate C1 funding-carry strategy is a design candidate, not a preregistered or executed study. [CarryEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [C1 candidate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## One capital pool and two wallets

`Allocation` separates the total into spot quote cash, perpetual collateral, and idle cash. It verifies their sum and nonnegativity. `CarryLedger` is the sole writer of all economic state. It records spot BTC, the perpetual short, fees, realized and unrealized perpetual P&L, and funding separately.

The central rule is that **opening a perpetual short does not add its sale notional to spendable cash**. An actual sale of owned spot BTC produces cash proceeds. An increase in spot value does not automatically become derivative-margin cash. Portfolio equity is spot cash + marked value of owned spot + perpetual wallet + unrealized perpetual P&L + idle cash. [CarryLedger and equity](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## Gross orders and a fee-net hedge

Spot-buy fees can use BTC or USDT. Currently, spot-sell fees support USDT only. A BTC fee reduces the BTC actually delivered.

The hedge must match **admitted fee-net owned BTC**, not equal gross orders. If grids do not match or rounding dust remains, do not call the result an exact hedge. The engine refuses the operation and preserves residual account state and evidence. These errors alone do not always change the phase immediately to `Unresolved`.

Fees, slippage, lot/minimum-notional grids, wallet-local close/funding buffers, and `AssumedMarginPolicy` are explicit scenario inputs. The provenance type includes a variant named `VerifiedHistorical`. This name does not prove historical verification of every actual input. [CarrySession and fee/grid/margin types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## Phases and authority

```text
Flat → OpeningSpot → OpeningHedge → Hedged
                                     ↓
Closed ← ClosingSpot ← ClosingPerp

Unknown or an unsupported fact → Unresolved
```

This diagram helps explain the normal flow. It does not show every legal transition. The actual phase reflects the account, orders, and funding evidence.

Inputs contain data, not permits. `LegAuthority` provides private authority. Callers cannot clone or serialize it. The engine binds it to the instance, full leg request, epoch, and issue time. Dispatch consumes this authority. It rechecks current risk, clock, and capital conditions. [Private authority and coordinator](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

The perpetual hedge proceeds only against visible fee-net spot. Exit closes the perpetual first. The engine permits the spot exit only after it confirms a **complete perpetual-flat cut**. A cancel acknowledgment does not prove receipt of every prior fill. The engine does not release reservations prematurely. Partial fills, duplicate/conflicting receipts, retained Unknown state, and complete priced cuts determine the next stage.

## Funding boundaries and delayed receipts

`FundingBoundary` first captures the short quantity at the effective settlement time without a rate. A later `FundingReceipt` supplies the rate and an explicit charge-mark proxy. The engine calculates the cashflow with the **captured quantity**. The engine does not recalculate a prior settlement from the current balance. This applies even after partial or full short closure before receipt.

The engine retains observation times, receipt identities, conflicts, pending funding, and unfinished evidence. The charge mark is a declared proxy, not a claimed exchange-associated account charge mark. [Funding boundary and receipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [CarryFundingReceipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## Halting and unresolved state

The engine does not report these conditions as normal completion: missing execution source, legging deadline, incomplete terminal evidence, or unsupported valuation. `GridMismatch` refuses the request. `IncompleteCut` causes a halt. These errors alone do not always change the phase immediately to `Unresolved`.

The engine shows Unknown or a retained unsupported fact as `Unresolved`. In an unfinished state, `EndOfInput` also retains unsupported evidence. `Resume` requires the correct epoch, reconciliation, and compliance with the current exposure bound. After a valuation failure, the engine also refreshes the current phase. This makes the unresolved state observable. [Step and resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [Implementation and verification PR #26](https://github.com/KimSeogyu/parangsae/pull/26)

## Current known defect

[Issue #28](https://github.com/KimSeogyu/parangsae/issues/28) was open when checked on 2026-10-24. PerpExit preflight passes the execution ceiling `max_price` as if it were a reference quote, then reapplies BUY slippage. This can refuse a valid close when perpetual slippage is positive. It is a **source-traced finding** on current main, not the result of a Rust regression executed during this documentation work. A passing zero-slippage fixture does not verify a positive-slippage close. [Dispatch and account_fill](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

## Distinguishing the model from the research candidate

`CarryCapital.tla` is a finite design model with one pair, four leg identities, small quantities, and fixed prices. The model verifies three rules. Short principal does not increase cash. Reservations remain until a complete cut. The hedge uses visible fee-net holdings.

It is not a Rust refinement proof for funding, moving marks, margin tiers, fixed-point rounding, persistence, or resume. Its README records a baseline from before implementation. Do not repeat its historical statement that the coordinator does not yet exist as a description of current code. Do not claim that the hosted standalone TLA job executes this crate-local model. [Design-model scope](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md)

C1's proposed maximum holds of 7 and 14 days are not a complete strategy contract. Entry, costs, clocks, source admission, capital/margin, and sampling/gates remain unsettled. Spot-clock quarantines and funding-mark gaps remain. A passing synthetic foundation does not approve a dataset or authorize a C1 run. It does not establish performance or authorize paper deployment. [C1 DESIGN_CANDIDATE_NOT_PREREGISTERED NOT_RUN](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

Next: [Development workflow and verification](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English).
