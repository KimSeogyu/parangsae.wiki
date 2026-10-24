# Architecture and state ownership

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Architecture) · **English**

The purpose of separate crates is not to create more directories. The design **limits the actors that can change state and the places where external effects occur**. A read-only value or snapshot does not give authority to change the original state. [Workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [Design direction](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## Responsibility map

| Module | Owned responsibility | Outside its boundary |
| --- | --- | --- |
| `core` | Fixed-point values, timestamps, Causal views, bars, and instrument rules | I/O and order transmission |
| `collector` | Public archive boundaries, normalization, materialized coverage, and physical storage | Signed account and order routes |
| Generated Fact crate | Complete-row comparison, key grouping, and partition-trial results | Path selection, file permissions, and actual writes |
| `signals` | Causal features and targets | Ledger or order-state mutation |
| `strategies` | Family policy and interpretation of execution feedback | Inventing actual fills internally |
| `regime` | Permission-layer scaffold | A complete classifier |
| `sim` | Accounting state in `Ledger` and the separate `CarryLedger` | Network access and exchange-account truth |
| `risk` | Single-symbol `RiskGate` approvals, reservations, and halt epochs | File storage and networking |
| `execution` | PaperEngine, handwritten lifecycle, CarryEngine, and offline demo codec | Exchange transport |
| `backtest` | Tape, research loop, reports, walk-forward, and paper journal/CLI | Live orders |
| `xtask` | Architecture-model validation, generation, and source enforcement | A proof of all Rust semantics |

[README component table](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [Current policy](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

## Dependencies and execution flow

The policy permits the following main internal dependencies. An arrow means that the module on the left uses the module on the right. It does not show runtime processing order.

```text
collector  → core, generated Fact crate
signals    → core
strategies → core, signals
sim        → core
risk       → core
execution  → core, risk, sim
backtest   → core, signals, strategies, sim, risk, execution
```

The `backtest → execution` boundary supports journaled paper replay. It does not mean that every strategy backtest uses PaperEngine. CarryEngine is not a renamed PaperEngine. It has a separate paired-account contract. [AllowedDependencies](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla) · [Paper replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## Receiving a value versus receiving authority

- `Price`, `Qty`, `Amount`, and `Ratio` are fixed-point types with distinct meanings. They generally use a `10^8` scale and checked arithmetic. Do not confuse zero allowed by a general `Price`/`Qty` type with a positive value required at an order boundary.
- `EventTs`, `AvailableTs`, and `ReceivedTs` have distinct roles even when they contain the same UTC integer. `Mono` is an injected monotonic clock, separate from UTC decisions.
- `Causal<T>` has no public constructor, so signals receive a view that has passed an observation's availability gate.
- `ApprovedOrder` has private fields and no `Clone`, `Copy`, `Default`, or parser. `SpentApproval` provides readable evidence. It cannot authorize another dispatch.
- `PaperSnapshot` and `CarryAccountState` are copied observations. They are not mutable authority for restoring arbitrary state into an engine.

[Fixed types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/fixed.rs) · [Causal access](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk approval type](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [Carry snapshot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## Important single owners

| State | Owner and mutation boundary |
| --- | --- |
| Single-position accounting | Private cash/position/fees/funding in `sim::Ledger`; commit after validation |
| Paper risk authority | `RiskGate.portfolio`, per-instance approvals, and prepared dispatch/settlement |
| Paper coordination | `PaperEngine` owns the gate, ledger, orders, and receipt history together |
| Carry capital pool | `CarryLedger.account_state`, separating spot, perpetual, and idle accounts |
| Carry coordination | Private approvals, stages, and receipt/funding boundaries in `CarryEngine` |
| Collector trial | The generated fold owns comparison, grouping, and terminal results; the storage wrapper owns I/O |

The preparation phase completes checks that can fail before commit. This sequence reduces the risk of a partial accounting change. It does not automatically provide a multi-file transaction or crash atomicity. [Ledger](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [PreparedSettlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [PaperEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [Generated fold limits](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## The role of policy

`ArchitecturePolicy.tla` is the only source of policy for modules, dependencies, writers, effects, capabilities, and path owners. TLC verifies the structure of the declared sets. `xtask` verifies the source rules that it supports. Neither is a behavioral refinement proof. They do not replace compiler privacy and ownership or tests of the actual boundaries.

Declaring `network_order_submit` in policy does not mean an actual function or transport exists. Some broader effect permissions reflect dev dependencies and examples. Read the allowlist separately from implemented functionality. Review policy changes in the `.tla`. Do not replace them with an `#[allow]` or a Wiki sentence. [Policy and explicit limits](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

Next: [Data and point in time correctness](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time-English).
