# parangsae technical documentation

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Home) · **English**

parangsae is a Rust project for market data collection, strategy research, and offline reproduction of order and accounting transitions. It starts with Binance USD-M BTCUSDT and targets 1-minute to 4-hour bars, with holds from tens of minutes to days. [Project overview](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

The system separates data collection, research backtests, and synthetic paper execution. The collector normalizes public archives, and backtests evaluate strategies with data available at each decision time. Paper execution uses risk approvals and fill evidence to update orders and accounting together. This Wiki explains these paths and the data and authority boundaries between them.

## Main components

| Area | Main behavior |
| --- | --- |
| Data | Collect and verify public Vision archives, then store generated partition fold results in Parquet. |
| Research | Evaluate causal signals and strategy families with fixed-point backtests and walk-forward tools. |
| Single-symbol paper | Use `RiskGate` approvals to process partial fills, accounting, and reconciliation in `PaperEngine`. |
| Paper restart | Read a bounded single-writer input journal to reconstruct engine state under the same protocol. |
| Paired carry | Use a separate `CarryLedger` to manage two legs and one capital pool through a synthetic-input `CarryEngine`. |
| Specification generation | Generate the collector's closed partition data fold for row comparison, grouping, and completion results. |

The current execution environment operates offline with synthetic inputs. [Limits and next boundaries](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap-English) describes supported scope and development needs. [Paper engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [Replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [Collector generation boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Reading order

| Page | Question it answers |
| --- | --- |
| [Specification guided development](https://github.com/KimSeogyu/parangsae/wiki/Specification%E2%80%90Guided%E2%80%90Development-English) | How does the API prevent invalid operations? |
| [Architecture and state ownership](https://github.com/KimSeogyu/parangsae/wiki/Architecture-English) | Which module owns each responsibility? |
| [Data and point in time correctness](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time-English) | Which facts can a consumer use at each time? |
| [Signals and strategy interfaces](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies-English) | How does the design separate features, order intent, and actual execution? |
| [Backtesting and accounting](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting-English) | What order applies to costs, funding, decision money, and exits? |
| [Risk and order lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle-English) | How does the engine connect approval, Unknown, and halt? |
| [Offline paper and restart replay](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay-English) | How does replay record inputs and reconstruct actual authority? |
| [Carry accounting and lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English) | How does carry connect two legs to one capital pool? |
| [Development and verification](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English) | What evidence supports accepting a change? |
| [Limits and next boundaries](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap-English) | What separates implementation, evidence, and unsupported scope? |

The [Pele model diagrams](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English) show the related states and transitions.

## Three execution paths

```text
Public archive → collector → generated partition fold → application Parquet I/O
                                   ↓
admitted tape → signals / strategies → backtest::run_targets → sim::Ledger → research reports

Synthetic PaperCommand → OfflineReplay journal → PaperEngine
                                                ├─ RiskGate approvals and reservations
                                                ├─ handwritten lifecycle
                                                └─ sim::Ledger

Synthetic CarryCommand → CarryEngine → separate CarryLedger
                            └─ spot / perpetual stages and complete receipt cuts
```

The research path derives signals and strategy intent from a tape, then calculates reports from fills, costs, and ledger updates. The paper path reproduces order progress through an input journal and risk approvals. The carry path connects spot and perpetual execution stages to one capital pool. Interpret each result under the input and execution contract for its path. [Workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [Execution layer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## Sources and documentation baseline

This documentation uses main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8` of the public repository `KimSeogyu/parangsae`. The baseline date is 2026-10-24 UTC, and the repository ID is `1431216477`. Source links refer to this snapshot.

[AGENTS.md](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) defines working rules. [ArchitecturePolicy.tla](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla) defines architecture policy. The Rust implementation and scenarios describe current behavior. When interpreting research results, use the frozen contract version and execution path for that study.

## Terms

The following terms have the same meaning throughout this Wiki. API names and code match the source.

| Term | Meaning |
| --- | --- |
| authority | Execution permission issued and controlled by the state owner. |
| admission | A boundary decision that permits an input under stated rules. |
| canonical payload | Normalized economic values used for equality. |
| causal view | A read-only view of data whose declared availability is no later than the decision. |
| complete cut | Terminal evidence that includes all required priced fills. |
| fold | An operation that combines rows while it keeps controlled state. |
| halt epoch | A version that invalidates earlier approvals after a halt. |
| ledger | The module that owns accounting balances and changes. |
| provenance | Information that identifies a fact's source and clocks. |
| reservation | Exposure or capital kept for an unfinished order. |
| snapshot | A copy that lets a caller observe state. |
| commit | apply a complete prepared state change. |
| dispatch | use valid authority to send an order to offline execution. |
| reconcile | compare required evidence before acceptance of the current state. |
