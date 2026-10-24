# Development workflow and verification

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification) · **English**

Development starts with the state owner, defines the expected behavior at that boundary, and verifies it through observable results. Types and private ownership remove invalid operations, while tests and models examine the remaining behavior within their respective scopes. Completion therefore combines successful compilation with evidence appropriate to the changed boundary. [AGENTS principles](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## Start at the changed boundary

1. Read AGENTS and the relevant source/model. Inspect state ownership with `cargo xtask spec inspect`.
2. Reproduce a bug through externally observable values, typed errors, and remaining reservations.
3. Limit the change to one verifiable behavior. Align production code, scenario/model, and test with that behavior.
4. Remove structurally avoidable invalid paths through types, privacy, ownership, or generated APIs.
5. Change policy in the canonical `.tla` source. Submit architecture and xtask changes for Ops/Release review.

A useful regression test observes result values and typed errors rather than reproducing call order. Keep invariants, domains, case counts, and rejection budgets intact while fixing the cause. Weakening them or clamping away the symptom removes behavior that the check should examine. [Development rules](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## Combining verification methods

Each method examines a different subject under different assumptions. Structural checks, concrete execution, generated inputs, and finite models complement one another by exposing different failure modes.

| Method | What it examines | Scope to consider |
| --- | --- | --- |
| Rust types/privacy and compile-fail tests | Prohibited construction, mutation, or duplication by callers | Truth of external sources needs separate evidence |
| Unit/Gherkin observers | Agreement between concrete values, errors, states, and the contract | Inputs and operating conditions outside the selected cases |
| proptest | Invariants within the generated domain | Inputs outside the domain and generator bias |
| Kani harness | Properties of the Rust function under harness conditions | Differences from the whole engine and economic model |
| TLC | Safety/liveness of the stated finite model and configuration | Evidence connecting the model to the actual system |
| Generated source/binding checks | Connection between supported model/source semantics and generated artifacts | Separate contracts for arbitrary Rust/TLA+ and storage effects |
| Architecture enforcement | Violations of declared owner, dependency, and effect rules | Agreement between individual behaviors and their specifications |
| Independent arithmetic/replay | Agreement with independently derived calculation and restart expectations | Market realism and operational durability |

Results apply within these scopes. Passing several checks does not by itself establish a whole-system proof or authorize a strategy run. [Verification rules](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [Generated-code guarantee boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Lifecycle-model scope](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## Standard commands and generated-contract changes

AGENTS specifies the following commands at the application root. Check the prerequisites before execution. Add the model, scenario, and harness checks that the change requires.

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo xtask spec validate --jar specs/tla/tla2tools.jar
cargo xtask spec generate --check
cargo xtask spec enforce
npm --prefix spec/sgd ci
npm --prefix spec/sgd run verify -- --jar specs/tla/tla2tools.jar
```

For an intentional generated-contract change, `npm --prefix spec/sgd run update` refreshes the artifacts before readonly verification and native checks. Verification checks freshness rather than repairing tracked generated output. Review the SDK pin, lockfile, model, binding, and native-code diffs together. [Canonical commands](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [Pilot prerequisites and update workflow](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## CI configuration and the reference result

[CI run 40084744457](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457) covers main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`, as checked on 2026-10-24.

| Job | Observed result |
| --- | --- |
| changes, fmt, clippy, test, cucumber, spec-arch, gate | success |
| standalone tla, kani | skipped |

The workflow uses `ubuntu-latest` and selects standalone TLC/Kani jobs according to changed paths. Its fail-safe rule runs both when it cannot determine the base diff. Separately, `spec-arch` performs architecture verification and the pinned SDK's readonly Fact pilot verification.

The execution scope therefore depends on both jobs and their internal steps. A skipped standalone `tla` job does not establish the absence of all TLC-related verification. Equally, the separate checks do not mean that the standalone job ran. [CI definition](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml)

## Interpreting verification records

A verification record identifies the commit, model configuration, harness, and execution version. Local-test and independent-review reports in a PR body differ from directly observed exact-head CI results. Stopped or partial searches and path-skipped jobs also differ from completed passes. A deliberate model mutant's failure provides different evidence from an observer that exposes a fault in actual Rust code. Results from different scopes cannot combine into proof of the entire current codebase.

PR verification results that a review does not reproduce retain their original recorded scope.

## Changes that require separate approval

AGENTS requires separate human approval for live-trading gates, order-submission capability, API secrets, mainnet orders, required CI checks or branch protection, force-pushes, and stored-market-data deletion. Development verification and this approval serve different purposes, so documentation or green CI cannot replace that decision. `python-legacy` remains reference-only; execution and porting fall outside its permitted use. [Approval and legacy restrictions](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

Next: [Current limits and next boundaries](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap-English).
