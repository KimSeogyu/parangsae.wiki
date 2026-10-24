# Signals and strategy interfaces

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies) · **English**

Strategy computation and execution use three stages: feature, target, and execution. A feature describes the market, a target specifies requested exposure, and execution owns orders, fills, and occupied state. Actual execution results determine the position and holding period. [Signal output](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs) · [Execution feedback](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## Output types

`SignalOutput` contains a decision timestamp, bar close, interval, `Decision`, and `accept`. `Decision` selects either `Target(Target)` or `Flat(FlatReason)`, which keeps a Flat reason separate from a nonzero target. A flat output for stale or missing funding records an explicit decision, whereas warmup can produce no output.

`accept` records the emitter's acceptance of a new rebalance. A change in `accept` can therefore recalculate quantity while target ticks remain unchanged. [Output definitions](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/output.rs)

Observation scores and regime features describe the market, while `Target` specifies exposure for execution. Separate types distinguish these roles, and `Target` has its own domain range and conversion boundary. Execution uses values that pass this conversion, even when the underlying numeric representation is the same. [Feature](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/feature.rs) · [Target](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/target.rs)

## Current execution contract

`TargetSignal::on_bar` receives causal bar and funding views plus an engine-created, read-only `BookState`, then returns `StrategyOutput`. `BookState` supplies admitted money, actual position, mark, and `ExecutionPhase`. The strategy uses this execution state to choose its next action instead of estimating fills from an internal timer.

| Directive | Meaning |
| --- | --- |
| `SetTarget` | Change intent according to the output target |
| `Enter { event, hold }` | H4 entry with provenance and an actual-fill holding condition |
| `Keep` | Preserve the current order and quantity, even if the diagnostic target differs |

Execution phases comprise `Flat`, `EntryPending`, `Open`, `ExitPending`, and `Adjusting`. `Open` records the actual `entered_at` time, and pending entries and exits also occupy the book. H4 requires this execution context and returns an error if context is missing or the phase is unsupported Adjusting. [TargetSignal and BookState](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [Directives and phases](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs)

## H4 funding-crowding fade

H4 compares recent funding settlement sums with a historical distribution to identify the crowded side. After price confirmation, it enters the opposite direction as a **single USD-M directional strategy**. C1 spot-long/perpetual-short carry uses a separate two-leg strategy.

H4 policy passes the feature result through `H4Opportunity` while preserving the original settlement, episode, and crowd side. `ActualHold` measures the holding period from the **actual successful entry fill**. It requests exit at the first scheduled H1 + 1ms decision after 72 or 168 hours have elapsed.

A pending entry retains its original event rather than changing to a later tail. A new entry waits until the pending exit completes. The hold also starts with an actual fill, so a zero-lot request leaves it unstarted. [H4 implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/funding_fade.rs) · [ActualHold](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/strategies/src/execution.rs) · [Frozen amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

## Warmup and study entry conditions

Before the scored start, `on_warmup_bar` fills the lookback only. The scored period handles sizing, orders, fills, funding settlement, and equity scores, starting its first decision from an actual flat book. This boundary keeps warmup and feature-level hold state separate from an actual position. [run_targets contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/engine.rs)

[PR #16](https://github.com/KimSeogyu/parangsae/pull/16) integrated several first-batch and Batch2 families. Each study still needs its own preregistration, source/use-time contract, execution rules, evaluation denominator, and history limits. Code integration alone leaves other families unauthorized for execution. H3 fails closed when its causal probe is insufficient.

## Add a new family

1. Separate the feature formula from target, entry, and exit policy.
2. Specify the required availability and complete bars.
3. Use actual execution feedback to determine fill state.
4. Add observable cases for warmup, missing or stale input, pending orders, zero lots, and terminal states.
5. Verify that changes to future inputs leave earlier outputs unchanged.
6. Record profitability evidence, study authorization, and live readiness separately from implementation status.

Next: [Backtesting and accounting](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting-English).
