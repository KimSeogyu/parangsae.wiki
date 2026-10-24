# Specification guided development

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Specification%E2%80%90Guided%E2%80%90Development) · **English**

The project does not aim to add verification documents and checkers without limit. The project uses **types and state ownership to prevent callers from expressing or performing operations that the specification forbids**. An agent uses small APIs with clear meanings. It does not change internal state freely. Formal verification and tests examine these boundaries. [Design direction](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## From a source of truth to an executable boundary

```text
Define permitted states and transitions
  → choose actual domain values and their owners
  → private state and narrow APIs, or supported generated APIs
  → dynamic-input admission and error handling
  → observer, property, and model checks that can fail
```

Hashes and source receipts connect an artifact to the source and tools used to produce it. They do not create order authority or correct accounting. A `Write` report supplies observations, not physical writer authority. A serialized snapshot is not an approval token.

## Boundaries already implemented

| Intention | Current structure | Remaining verification responsibility |
| --- | --- | --- |
| Prevent direct reads of future observations | `Causal` without a public constructor, and a decision-bound window | Truth of the source's declared availability |
| Mutate accounting state in one place | Private `Ledger` and `CarryLedger`, with prepared updates | Rounding, economic equations, and every calling path |
| Prevent unapproved paper dispatch | Opaque single-use `ApprovedOrder`, bound to issuer, payload, epoch, and age | Dynamic moving-mark, expiry, and reconciliation checks |
| Remove arbitrary lifecycle setters | Private `OrderProgress`, `transition`, and checkpoint validation | Correctness of handwritten transitions and restore boundaries |
| Remove duplicate collector row-fold logic | Generated closed partition fold and sealed projections | Physical paths, loaded baselines, and write/log effects |

[Causal](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk authority](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [Lifecycle](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs) · [Fact pilot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## The current generator produces the collector fold

The current `spec/sgd` integration uses the supported v6 partition composition.

1. `ManifestWrite.tla` supplies the abstract per-key payload contract.
2. `FactWriteEnvelope.tla` and source binding connect actual Rust Fact equality, complete rows, and payload/provenance copying.
3. `PartitionMergeControl.tla` governs Insert/Same/Clash observations, the close choice, and one-time consumption.
4. `PartitionFamilies.tla` supplies literal key, symbol, timestamp, calendar, and dataset metadata.
5. The generated fold produces grouping, checked counts, complete conflict pairs, whole-trial refusal, and a consuming report.

The application still selects physical paths, reads and writes Parquet, and appends conflict logs. `Write`, `Noop`, and `Refused` are **unbound data**, not storage permissions. The fold checks supplied rows for symbol/day agreement but does not authenticate that those rows were legitimately loaded from a particular path. [Generation contract and guarantee boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Composition](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/partition.json)

The generator does not produce the entire system from TLA+. The current order lifecycle uses handwritten code. The collector's supported equality-and-copy erasure is not a proof of arbitrary TLA+, every Cargo target/feature, storage atomicity, or crash recovery.

## What to remove statically and what to reject at runtime

Static boundaries prevent direct assignment to private fields, copies of approvals, and invalid enum combinations. Current price, approval expiry, available cash, receipt conflicts, source clocks, and capacity depend on runtime input. These conditions require runtime checks.

Do not use a type alone to declare a dynamic fact true. Use private ownership when it can establish the boundary. Do not use only external hashes and assertions instead. Storage effects and source-time assumptions absent from the model remain separate contracts with observable tests.

## Change workflow

1. Describe the failing observation or required behavior first. Include output values, error types, remaining capital, and retained reservations.
2. Find the owner's API that permitted the incorrect behavior.
3. Change the specification and types together. For a generated path, review the model, binding, and generated native code together.
4. Retain positive and broken controls. Verify that the actual counterexample no longer occurs.
5. Record the checks that ran. Record unexecuted or skipped scope separately.

The `spec/sgd` command `npm --prefix spec/sgd run verify` performs a readonly freshness check. It does not rewrite tracked generated output. For an intended contract change, run `update` separately. Then review its diff. The SDK uses an exact Git revision. It does not use an adjacent checkout without an explicit setting. [Pilot workflow](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Agent rules](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## Questions for evaluating a stronger boundary

- Did the change merely add a checker for invalid state, or make that state unavailable to callers?
- Do two owners independently mutate the same fact?
- Does restart reconstruct authority from original inputs, or trust a snapshot to restore authority?
- Does the generated API leave an unchecked writer or restoration path?
- Does the check actually fail on the broken implementation?

The answer must identify the removed invalid paths and the remaining assumptions. It must not claim a proof of the entire system. Next: [Development and verification](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English).
