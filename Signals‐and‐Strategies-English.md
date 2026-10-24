# Signals and strategy interfaces

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies) · **English**

A feature calculates a market property. A target specifies the requested exposure. Execution owns the actual orders, fills, and occupied state. This separation prevents feature evaluation from inventing a position or a holding period. [Signal output](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs) · [Execution feedback](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## Output types

`SignalOutput` contains a decision timestamp, bar close, interval, `Decision`, and `accept`. `Decision` is either `Target(Target)` or `Flat(FlatReason)`. A Flat reason cannot contain a nonzero target. A flat output for stale or missing funding differs from no output during warmup.

`accept` records the emitter's acceptance of a new rebalance. Thus, a change in `accept` can cause quantity recalculation without a change in target ticks. [Output definitions](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs)

A feature type is not an order target. Observation scores and regime features remain separate from exposure weights. A common numeric representation does not make these values interchangeable. `Target` has its own domain range and conversion boundary. [Feature](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/feature.rs) · [Target](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/target.rs)

## Current execution contract

`TargetSignal::on_bar` receives causal bar and funding views and an engine-created, read-only `BookState`. It returns `StrategyOutput`. BookState supplies admitted money, actual position, mark, and `ExecutionPhase`. A strategy therefore does not need to infer fills from an internal timer alone.

| Directive | Meaning |
| --- | --- |
| `SetTarget` | Change intent according to the output target |
| `Enter { event, hold }` | H4 entry with provenance and an actual-fill holding condition |
| `Keep` | Preserve the current order and quantity, even if the diagnostic target differs |

Execution phases include `Flat`, `EntryPending`, `Open`, `ExitPending`, and `Adjusting`. Open positions include an actual `entered_at` time. Pending entries and pending exits also occupy the book. H4 returns an error without execution context or for the unsupported Adjusting phase. [TargetSignal and BookState](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [Directives and phases](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## H4 is a directional fade

H4 funding-crowding fade compares recent settlement sums with a historical distribution to find a crowded side. After price confirmation, it enters the opposite direction. It is a **single USD-M directional strategy**, not C1 spot-long/perpetual-short carry.

Current H4 policy separates the feature result into `H4Opportunity`. It preserves the original settlement, episode, and crowd side. `ActualHold` calculates the holding period from the **actual successful entry fill**. It requests exit at the first scheduled H1 + 1ms decision after 72 or 168 hours have elapsed.

A pending entry does not change to a later tail event. A pending exit prevents a new entry. A zero-lot request is not a fill and does not start a hold. [H4 implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/funding_fade.rs) · [ActualHold](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs) · [Frozen amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

## Warmup and permission to run a study

Before the scored start, `on_warmup_bar` fills the lookback only. It creates no sizing, order, fill, funding settlement, or equity score. The first scored decision starts from an actual flat book. Warmup state or a feature-level hold does not imply an actual position. [run_targets contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

Several first-batch and Batch2 families have implementations. Code integration and study authorization remain separate. Integration in [PR #16](https://github.com/KimSeogyu/parangsae/pull/16) does not automatically authorize other families. H3 fails closed when its causal probe is insufficient. Each family needs its own preregistration, source/use-time contract, execution rules, evaluation denominator, and history limits.

## Add a new family

1. Separate the feature formula from target, entry, and exit policy.
2. Specify the required availability and complete bars.
3. Use actual execution feedback.
4. Do not infer fills.
5. Add observable cases for warmup, missing or stale input, pending orders, zero lots, and terminal states.
6. Verify that changes to future inputs cannot change earlier outputs.
7. Do not describe code existence as profitability, execution permission, or live readiness.

Next: [Backtesting and accounting](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting-English).
