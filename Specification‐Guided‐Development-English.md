# Specification guided development

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Specification%E2%80%90Guided%E2%80%90Development) · **English**

parangsae expresses permitted state transitions through types and APIs. The module that owns a state controls its changes, while callers compose small APIs with defined meanings. The design aims to remove forbidden operations from calling paths. Formal verification and tests examine how each implemented boundary meets that goal. [Design direction](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## Connect the specification to execution boundaries

```text
Define permitted states and transitions
  → choose actual domain values and their owners
  → private state and narrow APIs, or supported generated APIs
  → dynamic-input admission and error handling
  → observer, property, and model checks that can fail
```

Design starts with permitted states, transitions, and their owners. Private fields and narrow APIs restrict the operations available to callers. For supported generation paths, models and source bindings produce these APIs. Admission then checks facts that arrive during execution, such as prices and times.

Hashes and source receipts trace generated artifacts to their origins. State owners control execution authority. A `Write` report therefore supplies a storage result, while the storage layer performs the physical write. A serialized snapshot also supplies observations; the original approval path issues approvals.

## Implemented ownership boundaries

| Intention | Current structure | Remaining verification responsibility |
| --- | --- | --- |
| Prevent direct reads of future observations | `Causal` without a public constructor, and a decision-bound window | Truth of the source's declared availability |
| Mutate accounting state in one place | Private `Ledger` and `CarryLedger`, with prepared updates | Rounding, economic equations, and every calling path |
| Prevent unapproved paper dispatch | Opaque single-use `ApprovedOrder`, bound to issuer, payload, epoch, and age | Dynamic moving-mark, expiry, and reconciliation checks |
| Remove arbitrary lifecycle setters | Private `OrderProgress`, `transition`, and checkpoint validation | Correctness of handwritten transitions and restore boundaries |
| Remove duplicate collector row-fold logic | Generated closed partition fold and sealed projections | Physical paths, loaded baselines, and write/log effects |

[Causal](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk authority](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [Lifecycle](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs) · [Fact pilot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## How the collector fold is generated

The current `spec/sgd` integration generates collector row merging through v6 partition composition. Each model has a separate responsibility, and composition connects them into one fold.

1. `ManifestWrite.tla` defines the abstract per-key payload contract.
2. `FactWriteEnvelope.tla` and source binding connect actual Rust Fact equality with complete-row payload and provenance copying.
3. `PartitionMergeControl.tla` controls Insert/Same/Clash observations, the close choice, and one-time consumption.
4. `PartitionFamilies.tla` supplies literal key, symbol, timestamp, calendar, and dataset metadata.
5. The generated fold produces grouping, checked counts, complete conflict pairs, whole-trial refusal, and a consuming report.

The fold checks symbol/day agreement in supplied rows and returns `Write`, `Noop`, or `Refused`. These results are **unbound data**, with no physical path binding. The application selects paths, reads and writes Parquet, and appends conflict logs. This layer also remains responsible for legitimate loading of the baseline from the selected path. [Generation contract and guarantee boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Composition](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/partition.json)

Generation currently covers the supported equality-and-copy erasure. The order lifecycle uses handwritten code. Arbitrary TLA+, every Cargo target/feature, storage atomicity, and crash recovery remain outside this generation contract.

## Static structure and runtime checks

Private ownership prevents structurally removable paths, including direct field assignment, approval copying, and unnecessary enum combinations. Current price, approval expiry, available cash, receipt conflicts, source clocks, and capacity depend on execution inputs. Runtime checks evaluate these changing conditions.

The two mechanisms have complementary roles. Types define the permitted operations, and runtime checks establish the current facts required by those operations. Separate contracts and observable tests cover storage effects and source-time assumptions absent from the model.

## Change workflow

1. Describe required behavior or a failing observation through output values, error types, remaining capital, and retained reservations.
2. Find the owner's API that permits that behavior.
3. Change the specification and types together.
4. For generated paths, review the model, binding, and generated native code together.
5. Use positive and broken controls to verify removal of the counterexample.
6. Record executed checks separately from unexecuted or skipped scope.

`npm --prefix spec/sgd run verify` performs a readonly freshness check and preserves tracked generated output. For a contract change, run `update` separately. Then review the generated diff. The SDK uses an exact Git revision. An adjacent checkout requires an explicit setting. [Pilot workflow](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Agent rules](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## Design review criteria

Describe an improved boundary through the operations available to callers. Review these questions:

- Has the API removed the path that creates invalid state?
- Does each fact have one owner that controls its changes?
- Does restart reconstruct authority through the original inputs?
- Do writers and restoration paths behind the generated API enforce the same boundary?
- Does verification fail on the broken control?

Record the removed invalid paths and the assumptions that remain. Next: [Development and verification](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English).
