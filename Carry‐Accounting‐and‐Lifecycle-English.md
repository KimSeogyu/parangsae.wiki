# Carry accounting and lifecycle

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle) · **English**

`CarryEngine` coordinates entry, hedging, and exit for one funded spot-long/USD-M-short pair. `CarryLedger` records the capital and profit or loss throughout that process. Together, they provide **a bounded foundation for accounting and lifecycle checks with synthetic inputs**, including how two legs use and release one capital pool. The final section explains the relationship to the separate C1 funding-carry research candidate. [CarryEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [C1 candidate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## One capital pool and two wallets

`Allocation` divides the total into spot quote cash, perpetual collateral, and idle cash, then verifies their sum and nonnegativity. As the sole writer of economic state, `CarryLedger` records spot BTC, the perpetual short, fees, realized and unrealized perpetual P&L, and funding separately.

The central capital rule is that **opening a perpetual short does not add its sale notional to spendable cash**. Selling owned spot BTC produces cash proceeds, while opening the perpetual short does not produce cash in the same way. An increase in spot value also remains distinct from derivative-margin cash. Portfolio equity is spot cash + marked value of owned spot + perpetual wallet + unrealized perpetual P&L + idle cash. [CarryLedger and equity](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## Hedge quantity after fees

The hedge matches **admitted fee-net owned BTC**, rather than gross order quantities. Spot-buy fees can use BTC or USDT, and a BTC fee reduces the quantity actually delivered. Spot-sell fees currently support USDT only. When grid mismatch or rounding dust prevents a match, the engine refuses the request and preserves residual account state and evidence.

Fees, slippage, lot/minimum-notional grids, wallet-local close/funding buffers, and `AssumedMarginPolicy` are explicit scenario inputs. The provenance variant `VerifiedHistorical` names an input category; actual historical verification of all inputs still requires supporting evidence. [CarrySession and fee/grid/margin types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## Entry, exit, and execution authority

The normal sequence acquires spot before opening the perpetual hedge, then closes the perpetual before selling the spot.

```text
Flat → OpeningSpot → OpeningHedge → Hedged
                                     ↓
Closed ← ClosingSpot ← ClosingPerp

Unknown or an unsupported fact → Unresolved
```

This diagram summarizes the main flow rather than every legal transition. The actual phase reflects account state, orders, and funding evidence together. The engine also separates input data from execution authority. Private `LegAuthority` binds the engine instance, full leg request, epoch, and issue time. Callers cannot clone or serialize it, and dispatch consumes it after rechecking current risk, clock, and capital conditions. [Private authority and coordinator](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

The perpetual hedge uses visible fee-net spot holdings. During exit, the engine requires a **complete perpetual-flat cut** before allowing the spot exit. A cancel acknowledgment alone cannot establish receipt of every prior fill, so the engine retains reservations until the required evidence arrives. Partial fills, duplicate or conflicting receipts, retained Unknown state, and complete priced cuts determine the next stage.

## Funding time and delayed receipts

`FundingBoundary` captures the short quantity at the effective settlement time before a rate arrives. A later `FundingReceipt` supplies the rate and an explicit charge-mark proxy. The engine then calculates cashflow with the **captured quantity**, even if the short closed partly or fully before receipt.

The engine retains observation times, receipt identities, conflicts, pending funding, and unfinished evidence to support this calculation. The charge mark is the scenario's declared proxy, with no claim that it equals the exchange-associated account charge mark. [Funding boundary and receipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [CarryFundingReceipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## Halted state and resume conditions

The engine exposes missing execution sources, legging deadlines, incomplete terminal evidence, and unsupported valuation as unfinished conditions. `GridMismatch` refuses a request, while `IncompleteCut` causes a halt. These errors alone do not always change the phase immediately to `Unresolved`, which reflects Unknown or retained unsupported facts. `EndOfInput` in an unfinished state also leaves unsupported evidence.

`Resume` requires the correct epoch, reconciliation, and compliance with the current exposure bound. After a valuation failure, the engine refreshes the phase so that the current unresolved state remains observable. These distinctions keep request refusal, halt status, and lifecycle phase separately visible. [Step and resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [Implementation and verification PR #26](https://github.com/KimSeogyu/parangsae/pull/26)

## PerpExit defect with positive slippage

[Issue #28](https://github.com/KimSeogyu/parangsae/issues/28) remained open at the 2026-10-24 check. PerpExit preflight passes the execution ceiling `max_price` as a reference quote, then applies BUY slippage again. As a result, it can refuse a valid close when perpetual slippage is positive.

This is a **source-traced finding** against the reference main, rather than a Rust regression executed during the documentation review. The existing zero-slippage fixture also leaves positive-slippage close behavior unverified. [Dispatch and account_fill](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

## The design model and C1 research candidate

`CarryCapital.tla` is a finite design model with one pair, four leg identities, small quantities, and fixed prices. It checks that short principal does not increase cash, reservations remain until a complete cut, and hedging uses visible fee-net holdings. Rust refinement for funding, moving marks, margin tiers, fixed-point rounding, persistence, and resume lies outside that verification scope. The model README records a preimplementation baseline, so its statement about a missing coordinator describes an earlier state. The current coordinator exists, and the hosted standalone TLA job does not execute this crate-local model. [Design-model scope](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md)

C1 remains a design candidate without preregistration or execution. Beyond proposed maximum holds of 7 and 14 days, entry, costs, clocks, source admission, capital/margin, and sampling/gates still need definition. Spot-clock quarantines and funding-mark gaps also remain. The current CarryEngine covers synthetic inputs, without a historical-price runner, exchange transport, or production journal. Its synthetic checks therefore remain separate from dataset approval, C1 execution or performance evidence, and permission for paper deployment. [C1 DESIGN_CANDIDATE_NOT_PREREGISTERED NOT_RUN](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

Next: [Development workflow and verification](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English).
