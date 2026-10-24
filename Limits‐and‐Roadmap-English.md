# Current limits and next boundaries

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap) · **English**

The current implementation connects data collection, research accounting, and execution with synthetic inputs. This page describes the assumptions behind these capabilities and the work needed next. Its baseline is main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`, checked on 2026-10-24. Open issue and CI statuses also refer to that date.

## Supported scope and development needs

| Area | Current capability | Further work or evidence |
| --- | --- | --- |
| Collector fold | Generated complete-row comparison, grouping, counts, and consuming reports | Loaded-resource/writer authority and multi-file atomicity of physical storage |
| PIT | Causal views, closed-bar clocks, declared funding lag, and decision-money projection | Measured historical publication/receipt times and account-associated funding mark |
| Research execution | Actual-fill sizing/holds, Keep, fixed terminal, causal ruin, and H4 diagnostics | Source/use-time approval and study-launch decisions for each family |
| Single-symbol Risk/paper | Opaque approvals, conservative reservations, priced fills/cuts, and explicit resume | Live networking, exchange balances, and whole-engine refinement |
| Journal replay | Same-protocol single-writer restart and bounded frame validation | Concurrent writers, power-loss/I/O-failure guarantees, and protocol migration |
| Carry | Separate wallets within one pool, private leg authority, complete cuts, and captured funding quantity | Known issue #28, a historical runner, a production journal, and historical margin and liquidation suitability |
| Regime | Scaffold | Classifier |
| C1 | Design-candidate document | Preregistration, source admission, and a study run |

[README](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [Generated-code guarantee boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Paper-replay boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [C1 candidate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

Paper execution uses a synthetic environment without an exchange paper account, and live-order transport remains unimplemented. Strategy profitability and operational readiness require separate research results and operational verification. Generated collector results are data without path bindings, so the application controls physical file access and storage effects.

## Open carry-close defect

[Issue #28](https://github.com/KimSeogyu/parangsae/issues/28) describes a P2 defect where positive perpetual slippage causes carry-close preflight to refuse a valid close. The issue remains open at the baseline main. Its evidence comes from source tracing; the documentation work did not execute the proposed regression. A fix requires review of the changed code and its exact-head verification results.

## Recent implementation changes

| Change | Current behavior and evidence |
| --- | --- |
| Replacement of the reject-only paper stub | Actual Risk approvals, `PaperEngine`, and journal replay are available. [PR #17](https://github.com/KimSeogyu/parangsae/pull/17) |
| Synchronization of Unknown state | The shared transition commits Risk Unknown first and connects it to lifecycle state. [PR #20](https://github.com/KimSeogyu/parangsae/pull/20) |
| Stronger replay admission | Native inputs also require decoder-equivalent admission and equality. [PR #23](https://github.com/KimSeogyu/parangsae/pull/23) |
| Broader collector verification | Verification compares raw metrics/depth archives with stored canonical keys and payloads. [PR #21](https://github.com/KimSeogyu/parangsae/pull/21) |
| Corrected target execution timing | `run_targets` uses actual-fill sizing instead of decision-price sizing, with technical failure for an unfillable fixed terminal. [PR #25](https://github.com/KimSeogyu/parangsae/pull/25) |
| Implemented carry runtime foundation | [PR #26](https://github.com/KimSeogyu/parangsae/pull/26) implements the synthetic coordinator. C1 remains a design candidate without preregistration in [PR #27](https://github.com/KimSeogyu/parangsae/pull/27). |

## Scope of verification results

The baseline main's [CI run](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457) succeeded; path filters skipped the standalone `tla` and `kani` jobs. Documentation work compared source and remote state. It excluded Rust, TLC, and Kani reruns, strategy execution, and access to market or holdout data.

Lifecycle evidence includes a completed one-intent result and an interrupted two-intent search. Interpret each result within the state space of its model. Refinement of the full current `PaperEngine` remains separate work. The crate-local carry model also supplies evidence for a finite design, separate from hosted standalone TLA discovery.

The collector generation contract covers supported erasure and source binding. Arbitrary programs, every Cargo target/feature, physical writer authority, and storage effects remain outside that scope. Same-protocol journal restart assumes a single writer. Power loss, concurrent writers, I/O failures, and protocol upgrades require further verification. [CI](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml) · [Lifecycle model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md) · [Carry model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md) · [SDK integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Conditions for interpreting research

The completed H1/H2 diagnostic follows its reconstructed-source contract and original execution convention. The H4 amendment applies a pre-results correction to a new study, while sealed H1/H2 results retain their original convention. H4 directional fade and C1 paired carry address different hypotheses. C1 remains a design candidate awaiting source admission, preregistration, and a launch decision.

Incomplete historical search records impose an `INCONCLUSIVE_HISTORY` ceiling even on favorable development results. Funding-publication lag, mark proxies, and source clocks also remain assumptions when interpreting results. The holdout from `2025-10-01` onward remains closed. Candidate documents and synthetic engines alone authorize neither new market-data use nor a study run. [H1/H2 contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 candidate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## Direction for subsequent development

Current priorities are defect reproduction, stronger state ownership, and closer connections between models and actual effects. The following items describe development directions rather than a committed delivery schedule.

1. Reproduce confirmed defects with observers.
2. Fix their causes while preserving existing safety boundaries.
3. Reduce unnecessary mutable state, duplicated authority, and unchecked restoration.
4. Connect actual application source and effect boundaries when expanding generation.
5. Verify models, runtime behavior, persistence, and market realism under their respective contracts.
6. Agree on sources, clocks, execution, denominators, and history before judging a new study or its results.

Better design adds necessary checks while reducing paths that permit invalid operations. [Back to Home](https://github.com/KimSeogyu/parangsae/wiki/Home-English).

Style references: [ASD-STE100 official FAQ](https://www.asd-ste100.org/STE_faq.html) · [Official tool guidance](https://asd-ste100.org/STEsoftware.html).
