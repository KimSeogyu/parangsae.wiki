# Risk and the order lifecycle

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle) · **English**

`PaperEngine` coordinates approval, fills, and accounting for single-symbol paper orders. `RiskGate` reviews each request and issues authority for execution. The engine then uses that authority to update order progress and economic balances together. Order requests, approval tokens, and settled accounting state serve distinct roles in this process. [Execution layer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## Approval and exposure in RiskGate

RiskGate owns the BTCUSDT position, conservative reservations, and halt epoch. It also retains receipt identities and the session-loss anchor based on initial equity. `Limits` specifies bounds for orders, positions, notional, loss, approval age, mark age, and capacity. Session state continues without an arbitrary daily rollover or automatic reset.

The gate binds each `ApprovedOrder` to its identity, the full request and intent/attempt, ticket, halt epoch, and issue time. Callers have no public API to construct, clone, or deserialize this authority. At dispatch, the gate rechecks causal valuation and instrument rules before consuming the approval. It retains opposing reservations separately and preserves bindings for refused IDs. Opposing orders or reused IDs therefore cannot hide existing exposure. [Authority and gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [Limits and requests](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/types.rs)

Changes in prices, equity, and receipts require dynamic checks after approval. Following a moving-mark breach, a fresh protective order may strictly reduce known exposure while the halt latch remains set. Normal processing resumes through two separate steps: portfolio reconciliation and an explicit resume epoch. [Risk implementation PR #15](https://github.com/KimSeogyu/parangsae/pull/15)

## Order progress and transitions

The handwritten lifecycle keeps state, cumulative quantity, attempt, sent/acked flags, and fill IDs in private `OrderProgress` fields. The `transition` function calculates the next state in place of public setters or Default, while checkpoint restoration validates its input. The lifecycle uses nine states:

```text
PendingNew, Acked, PartiallyFilled, Filled,
PendingCancel, Canceled, Rejected, Expired, Unknown
```

The usual fill sequence is `PendingNew → Acked → PartiallyFilled → Filled`, with separate branches for cancellation, timeout, and recovery. This sequence summarizes only part of the transition table. Each transition refuses overfills, invalid attempts, and Acked without an acknowledgment rather than clamping them into valid states. The fill-ID buffer has a fixed cap and retains existing evidence instead of silently evicting it. [Lifecycle code](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs)

## Unknown and complete settlement evidence

Unknown represents insufficient evidence about an order's actual state. The engine retains conservative reservations and exposure while restricting authority to take new risk. Treating this state as a flat position or an absent order would discard that uncertainty.

When a transition produces Unknown, **PaperEngine commits `Settlement::Unknown` to RiskGate before publishing the lifecycle state**. The shared boundary applies this rule to Timeout and cancellation denied without a prior acknowledgment or fill. [PR #20](https://github.com/KimSeogyu/parangsae/pull/20) closed the earlier path that could leave the lifecycle Unknown while Risk remained Known. [Shared change boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

Settlement requires a complete terminal cut containing prices and receipts. A cancellation acknowledgment cannot account for earlier unseen fills, and a quantity-only snapshot cannot establish their economic effect. The engine refuses incomplete or conflicting evidence and blocks portfolio reconciliation and resume until the terminal evidence is complete. [Terminal-cut types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs) · [Settlement boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## Consistent updates across risk, accounting, and lifecycle

PaperEngine owns RiskGate, Ledger, and the lifecycle together. For partial fills and terminal recovery, it validates the fallible ledger, progress, and risk candidates before committing the prepared settlement. Identical fill evidence has an idempotent effect, while changed evidence under the same identity produces a conflict. The engine applies configured slippage and fees exactly once to the source reference price.

Risk observes each valid mark before action processing, including when the action contains a duplicate receipt. This order keeps loss and notional breaches visible at that instant. Time checks distinguish monotonic time, UTC decisions, and event/availability/receipt admission. [PaperEngine step and settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## Model and runtime verification

The OrderLifecycle v3.1 record provides a completed pinned TLC run for **one intent**. The two-intent safety search remains a partial result because it stopped early. Interpretation depends on the model's fairness assumptions, abstract prices, quantities, clocks, and reachable cells.

The model and runtime observers examine different layers. Evidence does not yet establish refinement for moving-mark RiskGate, partial priced settlement, the entire PaperEngine, or journal restart. The generated transition table also remains distinct from the handwritten Rust transition API. [Model scope and results](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## Offline execution scope

Execution includes a codec for signed USD-M demo query/cancel data. Its scope covers payload and signature generation, without network transport for account access or order submission. PaperEngine refuses unsupported late priced recovery for expired orders. The handwritten checkpoint path validates lifecycle state rather than restoring full portfolio authority. [Module description](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs) · [Paper errors](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

Next: [Offline paper execution and restart](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay-English).
