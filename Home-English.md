# parangsae technical documentation

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Home) · **English**

parangsae is a Rust research and execution prototype for systematic trading, starting with Binance USD-M BTCUSDT. Its target horizon uses 1-minute to 4-hour bars and holds of tens of minutes to days. This Wiki explains the current code's data flow, state ownership, research accounting, offline execution, and verification limits. **The project does not implement live trading. It makes no claim of strategy profitability or operational readiness.** [Project overview](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## Distinguish the implemented components first

| Area | Current implementation | What it does not establish |
| --- | --- | --- |
| Data | Public Vision archive ingestion, verification, Parquet storage, and a generated partition fold | Historical first-publication evidence or a complete real-time collector |
| Research | Causal signals, strategy families, fixed-point backtesting, and walk-forward tooling | Permission to run or adopt a study merely because its family code exists |
| Single-symbol paper | Actual RiskGate approvals, PaperEngine partial fills, accounting, and reconciliation | An exchange paper account or live connection |
| Paper restart | Bounded single-writer input journal and same-protocol reconstruction | Multiple writers, power-loss guarantees, or protocol migration |
| Paired carry | Separate CarryLedger and a synthetic-input CarryEngine | A C1 strategy run or certification of historical margin and liquidation |
| Specification generation | The collector's closed partition data fold | Generation or proof of the entire order lifecycle or physical storage authority |

The old reject-only paper stub no longer describes the current state. The project implements risk-approved offline paper execution and journal replay. Order lifecycle transitions, however, remain handwritten. [Paper engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [Replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [Collector generation boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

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

These paths have different purposes and trust assumptions. Backtest performance, successful scripted paper execution, and synthetic carry tests are not interchangeable evidence. `regime` remains a scaffold without a classifier. [Workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [Execution layer](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## Documentation baseline and sources of truth

The target is the public repository `KimSeogyu/parangsae`, repository ID `1431216477`. This documentation uses main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`, as verified on 2026-10-24 UTC. Source links also use that snapshot. Open issue and CI statuses are observations from that date.

The Wiki explains the system. [AGENTS.md](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) gives the working rules. [ArchitecturePolicy.tla](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla) defines architecture policy. The relevant Rust implementation and scenarios define current behavior. The Wiki does not amend a study's frozen contract. If sources disagree, verify the contract version and applicable execution path. Do not use an older document as evidence of current runtime behavior.

The [CI](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457) succeeded for the baseline main. Path filters skipped the standalone `tla` and `kani` jobs. This documentation task read and compared source and remote state. It did not run strategies, open market or holdout data, or rerun Rust, TLC, or Kani.

## Terms

This Wiki uses each technical term with the meaning below. API names and code keep their original forms.

| Term | Meaning |
| --- | --- |
| authority | Permission that an owner controls. Data alone does not grant it. |
| admission | A boundary decision that permits an input under stated rules. |
| canonical payload | Normalized economic values used for equality. |
| causal view | A read-only view of data whose declared availability is no later than the decision. |
| complete cut | Terminal evidence that includes all required priced fills. |
| fold | An operation that combines rows while it keeps controlled state. |
| halt epoch | A version that invalidates earlier approvals after a halt. |
| ledger | The module that owns accounting balances and changes. |
| provenance | Information that identifies a fact's source and clocks. |
| reservation | Exposure or capital kept for an unfinished order. |
| snapshot | A copied observation of state, not authority. |
| commit | Technical verb: apply a complete prepared state change. |
| dispatch | Technical verb: use valid authority to send an order to offline execution. |
| reconcile | Technical verb: compare required evidence before acceptance of the current state. |

## Style and review limits

The English pages use ASD-STE100 Issue 9 as the style target. They use short sentences, active voice, and consistent technical terms. The Korean pages give the same meaning in short, clear sentences. STE applies to English. The Korean pages do not claim STE compliance. [Official FAQ](https://www.asd-ste100.org/STE_faq.html)

The review covered sentence length, active voice, and consistent technical terms. It did not validate every word, meaning, or part of speech against the full dictionary. These pages do not claim certification or complete compliance. Automated length checks do not replace technical review or review against the full standard. [Official tool guidance](https://asd-ste100.org/STEsoftware.html)


## Generated model diagrams

[Open the Pele model diagrams](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English). These images show stored models. They are not new verification results.
