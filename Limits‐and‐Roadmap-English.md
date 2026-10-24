# Current limits and next boundaries

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap) · **English**

This page distinguishes plans, source-level implementation, observed verification, and unsupported scope. If older source or model descriptions differ from the current runtime, verify the reference commit. Verify the applicable scope. The reference is main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8` as checked on 2026-10-24.

## Implementation and guarantee boundaries

| Area | Implemented | Remaining boundary |
| --- | --- | --- |
| Collector fold | Generated complete-row comparison, grouping, counts, and consuming reports | Loaded-resource/writer authority and multi-file atomicity of physical storage |
| PIT | Causal views, closed-bar clocks, declared funding lag, and decision-money projection | Measured historical publication/receipt times and account-associated funding mark |
| Research execution | Actual-fill sizing/holds, Keep, fixed terminal, causal ruin, and H4 diagnostics | Source/use-time approval and study-launch decisions for each family |
| Single-symbol Risk/paper | Opaque approvals, conservative reservations, priced fills/cuts, and explicit resume | Live networking, exchange balances, and whole-engine refinement |
| Journal replay | Same-protocol single-writer restart and bounded frame validation | Concurrent writers, power-loss/I/O-failure guarantees, and protocol migration |
| Carry | Separate wallets within one pool, private leg authority, complete cuts, and captured funding quantity | Known issue #28, a historical runner, a production journal, and actual margin suitability |
| Regime | Scaffold | Classifier |
| C1 | Design-candidate document | Not preregistration, source admission, or a study run |

[README](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [Generated-code guarantee boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Paper-replay boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [C1 candidate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## Currently open defect

[Issue #28](https://github.com/KimSeogyu/parangsae/issues/28) is a source-traced P2 finding: positive perpetual slippage incorrectly causes carry close preflight to refuse the close. The issue is open at this document's reference main commit. The documentation author did not execute the proposed regression in the issue. After a fix merges, read the relevant source again. Verify the exact-head results before you update this entry.

## Descriptions that have recently changed

| Older description | Current description and evidence |
| --- | --- |
| Paper is a reject-only stub | An actual Risk-approved PaperEngine and journal replay exist. [PR #17](https://github.com/KimSeogyu/parangsae/pull/17) |
| Unknown lifecycle and Risk state can diverge | The shared transition first commits Risk Unknown. [PR #20](https://github.com/KimSeogyu/parangsae/pull/20) |
| Native replay inputs are always restartable | Replay requires decoder-equivalent admission and equality. [PR #23](https://github.com/KimSeogyu/parangsae/pull/23) |
| Verify examines only raw metrics/depth archives | It compares stored canonical keys and payloads. [PR #21](https://github.com/KimSeogyu/parangsae/pull/21) |
| The engine first sizes targets at the decision price. Terminal execution moves back to the last tradable open | run_targets uses actual-fill sizing, a fixed terminal, and technical failure. [PR #25](https://github.com/KimSeogyu/parangsae/pull/25) |
| The carry coordinator is only a proposal | The synthetic runtime foundation exists in [PR #26](https://github.com/KimSeogyu/parangsae/pull/26). The C1 strategy remains a candidate without preregistration in [PR #27](https://github.com/KimSeogyu/parangsae/pull/27) |

## Do not overstate verification

- The review observed successful current-main CI. The workflow skipped standalone TLA/Kani.
- The one-intent lifecycle-model result does not prove the interrupted two-intent search or the entire current paper engine.
- The crate-local carry model supplies finite design evidence and is outside the hosted standalone TLA discovery scope.
- The generated collector fold's supported erasure/source binding is not storage authority or a proof of arbitrary programs.
- Same-protocol restart does not verify power loss, concurrent writers, or protocol upgrades.

[CI](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml) · [Lifecycle model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md) · [Carry model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md) · [SDK integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Limits on research conclusions

The completed H1/H2 diagnostic has its own reconstructed-source contract and original execution convention. The H4 amendment corrects a new study before its results. It does not restate sealed H1/H2 results under the new convention. H4 is a directional fade. C1 is paired carry. They are different hypotheses.

Neither the C1 candidate document nor the synthetic engine admits new market data or authorizes a run.

Incomplete historical search records leave an `INCONCLUSIVE_HISTORY` ceiling even for favorable development results. Do not claim that favorable results resolve limits on the funding-publication lag, mark proxy, or source clocks. The holdout from `2025-10-01` onward remains closed. [H1/H2 contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 candidate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## Direction for subsequent changes

These are development directions derived from the current boundaries, not a committed delivery schedule:

1. Reproduce confirmed defects with observers. Fix their causes. Preserve the existing safety boundaries.
2. Reduce unnecessary mutable state, duplicated authority, and unchecked restoration paths.
3. When expanding generation, connect actual application source and effect boundaries together.
4. Verify models, runtime behavior, persistence, and market realism under separate contracts.
5. Agree on sources, clocks, execution, denominators, and history before you judge a new study. Code alone is not sufficient.

The Wiki explains these boundaries and points to the source. More checkers or lists of hashes do not substitute for better design. [Back to Home](https://github.com/KimSeogyu/parangsae/wiki/Home-English).
