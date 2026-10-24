# Architecture and state ownership

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Architecture) · **English**

The crates in parangsae separate data calculations, state changes, and external effects. Each state has an owner that controls its changes. Other modules use that state through read-only values or restricted APIs. This structure reduces paths that allow independent changes to accounting and approval information. [Workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [Design direction](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## Responsibility map

| Module | Owned responsibility | Separate responsibilities |
| --- | --- | --- |
| `core` | Fixed-point values, timestamps, Causal views, bars, and instrument rules | I/O and order transmission |
| `collector` | Public archive boundaries, normalization, materialized coverage, and physical storage | Signed account and order routes |
| Generated Fact crate | Complete-row comparison, key grouping, and partition-trial results | Path selection, file permissions, and actual writes |
| `signals` | Causal features and targets | Ledger or order-state mutation |
| `strategies` | Family policy and interpretation of execution feedback | Actual fills belong to execution |
| `regime` | Permission-layer scaffold | A complete classifier |
| `sim` | Accounting state in `Ledger` and the separate `CarryLedger` | Network access and account state supplied by the exchange |
| `risk` | Single-symbol `RiskGate` approvals, reservations, and halt epochs | File storage and networking |
| `execution` | PaperEngine, handwritten lifecycle, CarryEngine, and offline demo codec | Exchange transport |
| `backtest` | Tape, research loop, reports, walk-forward, and paper journal/CLI | Live orders |
| `xtask` | Architecture-model validation, generation, and source enforcement | A proof of all Rust semantics |

[README component table](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [Current policy](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

## Dependencies and execution flow

Each arrow below means that the module on the left uses the module on the right. The diagram shows major dependencies permitted by policy, rather than runtime processing order.

```text
collector  → core, generated Fact crate
signals    → core
strategies → core, signals
sim        → core
risk       → core
execution  → core, risk, sim
backtest   → core, signals, strategies, sim, risk, execution
```

The `backtest → execution` dependency supports journaled paper replay. Research backtests use their own loop and `sim::Ledger`, so research execution does not always pass through `PaperEngine`. Within execution, `PaperEngine` handles a single symbol, while `CarryEngine` has a separate paired-account contract. [AllowedDependencies](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla) · [Paper replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## Values and execution authority

`Price`, `Qty`, `Amount`, and `Ratio` are fixed-point types with distinct meanings. They generally use a `10^8` scale and checked arithmetic. General `Price` and `Qty` values can include zero; order boundaries apply their own positive-value requirements.

Time types also separate responsibilities. `EventTs`, `AvailableTs`, and `ReceivedTs` describe event, availability, and receipt times, even when they contain the same UTC integer. The injected monotonic clock, `Mono`, serves a separate purpose from UTC-based decisions. `Causal<T>` has no public constructor, so signals receive views through the observation's availability gate.

Execution authority has a narrower interface than ordinary values. `ApprovedOrder` uses private fields and omits `Clone`, `Copy`, `Default`, and a parser to constrain approval creation and consumption. After consumption, `SpentApproval` remains as readable evidence. `PaperSnapshot` and `CarryAccountState` also provide copied observations; they cannot authorize arbitrary restoration of engine state. [Fixed types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/fixed.rs) · [Causal access](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk approval type](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [Carry snapshot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## One owner for each state

| State | Owner and mutation boundary |
| --- | --- |
| Single-position accounting | Private cash/position/fees/funding in `sim::Ledger`; commit after validation |
| Paper risk authority | `RiskGate.portfolio`, per-instance approvals, and prepared dispatch/settlement |
| Paper coordination | `PaperEngine` owns the gate, ledger, orders, and receipt history together |
| Carry capital pool | `CarryLedger.account_state`, separating spot, perpetual, and idle accounts |
| Carry coordination | Private approvals, stages, and receipt/funding boundaries in `CarryEngine` |
| Collector trial | The generated fold owns comparison, grouping, and terminal results; the storage wrapper owns I/O |

State changes have preparation and commit phases. Preparation completes checks that can fail, then commit applies the validated change together. This sequence reduces partial updates to accounting fields within the owned memory state. Multi-file transactions and crash atomicity require a separate storage contract. [Ledger](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [PreparedSettlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [PaperEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [Generated fold limits](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Applying architecture policy

`ArchitecturePolicy.tla` defines modules, dependencies, writers, effects, capabilities, and path owners. TLC verifies the structure of the declared sets, while `xtask` enforces supported source rules. Compiler privacy, ownership, and tests of actual boundaries complement these structural checks. Behavioral refinement of the full runtime remains a separate verification task.

Read the policy allowlist separately from the implementation inventory. For example, `network_order_submit` names a declared capability; the current implementation has no corresponding order function or transport. Some broader effect permissions also cover dev dependencies and examples. Review policy changes in the `.tla` source. Keep `#[allow]` attributes and Wiki text from bypassing that policy. [Policy and explicit limits](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

Next: [Data and point in time correctness](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time-English).
