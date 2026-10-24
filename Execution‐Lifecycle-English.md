# Risk and the order lifecycle

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle) · **English**

The current single-symbol paper path connects the actual `RiskGate` and `PaperEngine`. An order request is data. An approval token is authority. A new order state does not prove that accounting includes every economic fill. There is no network order client. [Execution layer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## What RiskGate owns

RiskGate owns the position, conservative reservations, and halt epoch for the single BTCUSDT symbol. It also owns retained receipt identities and the session-loss anchor based on initial equity. `Limits` explicitly specifies order, position, notional, loss, approval-age, mark-age, and capacity bounds. There is no arbitrary daily rollover or automatic reset.

The issuing gate binds `ApprovedOrder` to its identity, the full request and intent/attempt, ticket, halt epoch, and issue time. Callers cannot construct, clone, or deserialize it through a public API. Dispatch rechecks the current causal valuation and instrument rules. It consumes the authority. Two opposing reservations cannot net against each other to hide exposure. The gate also retains bindings for refused IDs. [Authority and gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [Limits and requests](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/types.rs)

This is not a system that eliminates every risk. Prices, equity, and receipts change, so dynamic checks remain necessary. After a moving-mark breach, a fresh, strictly reducing protective order may reduce known exposure. This order does not automatically clear the halt latch. Portfolio reconciliation and an explicit resume epoch are separate steps. [Risk implementation PR #15](https://github.com/KimSeogyu/parangsae/pull/15)

## The handwritten lifecycle

`OrderProgress` keeps its state, cumulative quantity, attempt, sent/acked flags, and fill IDs private. It has no public setter or Default. The `transition` function computes the next state from the existing state. Checkpoint restoration also validates its input. There are nine states:

```text
PendingNew, Acked, PartiallyFilled, Filled,
PendingCancel, Canceled, Rejected, Expired, Unknown
```

A simplified normal path is `PendingNew → Acked → PartiallyFilled → Filled`. Cancel, timeout, and recovery paths branch. This line is not the complete transition table. The lifecycle refuses an overfill, an invalid attempt, or Acked without an acknowledgment. It does not clamp these inputs into valid states. The fill-ID buffer has a cap and does not silently evict evidence to make room for more. [Lifecycle code](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs)

## Unknown does not mean flat or no order

Unknown means there is insufficient evidence of the order's actual state. The engine must retain conservative reservations and exposure. It must restrict authority to take new risk.

The current PaperEngine uses a shared transition boundary. If the next lifecycle state is Unknown, **the boundary commits `Settlement::Unknown` to RiskGate before it publishes that state**. The same rule applies to Timeout and to cancellation denied without a prior acknowledgment or fill. [PR #20](https://github.com/KimSeogyu/parangsae/pull/20) fixed the earlier gap where the lifecycle could be Unknown while Risk remained Known. [Shared change boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

A cancellation acknowledgment alone does not establish that no earlier, unseen fill exists. Accounting settlement requires a complete terminal cut with prices and receipts, not a quantity-only snapshot. The engine refuses incomplete or conflicting evidence. Unfinished terminal evidence blocks portfolio reconciliation and resume. [Terminal-cut types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs) · [Settlement boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## Committing three states together

PaperEngine owns RiskGate, Ledger, and the lifecycle together. For partial fills and terminal recovery, it first validates the fallible ledger, progress, and risk candidates. Then it commits the prepared settlement. Identical fill evidence is idempotent. Changed evidence with the same identity is a conflict. The engine applies configured slippage and fees exactly once to the source reference price.

Risk observes every valid mark before action processing. A duplicate receipt cannot hide a loss or notional breach at that instant. Monotonic time, UTC decisions, and event/availability/receipt admission remain distinct. [PaperEngine step and settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## Model evidence and runtime evidence

The OrderLifecycle v3.1 record reports a completed pinned TLC run within a **one-intent** scope. The two-intent safety search stopped early. It is not a completed proof. Read the model's fairness assumptions and its abstract prices, quantities, and clocks. Verify the scope of its reachable cells.

No evidence establishes that the current moving-mark RiskGate or actual partial priced settlement refines that model. The same limit applies to the entire PaperEngine and journal restart. A generated transition table does not imply generation of the Rust transition API itself. Model mutations and runtime observers provide different kinds of evidence. [Model scope and results](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## The offline demo codec and remaining boundaries

Execution also contains a codec that builds signed USD-M demo query/cancel data, but no transport. Do not describe payload and signature generation as actual account access or order submission. The paper engine does not support late priced recovery for an expired order. It safely refuses this recovery. The handwritten checkpoint path validates the lifecycle. It does not restore full portfolio authority. [Module description](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs) · [Paper errors](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

Next: [Offline paper execution and restart](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay-English).
