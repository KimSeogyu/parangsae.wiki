# Development workflow and verification

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification) · **English**

Completion requires evidence appropriate to the changed boundary, not merely successful compilation. Do not treat green checks as a whole-system proof or strategy approval. This page describes the repository workflow. The documentation review did not execute the commands below. [AGENTS principles](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## Locate the boundary before changing it

1. Read AGENTS and the relevant source/model. Inspect owned state with `cargo xtask spec inspect`.
2. For a bug, construct a failing case. Use values, errors, and remaining reservations that an external observer can see.
3. Keep the change to one verifiable behavior. Production code, scenario/model, and test must describe that same behavior.
4. Remove structurally avoidable invalid paths through types, privacy, ownership, or generated APIs.
5. Review policy changes in the canonical `.tla` source. Architecture and xtask changes require Ops/Release review.

Do not weaken an invariant to make tests pass. Do not narrow the domain. Do not reduce the case count or rejection budget. Do not hide the cause with a clamp. Tests must verify observable values and typed errors, not call order. [Development rules](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## What each verification method establishes

| Method | Question it addresses | Question it does not automatically answer |
| --- | --- | --- |
| Rust types/privacy and compile-fail tests | Can a caller perform prohibited construction, mutation, or duplication? | Is the external source truthful? |
| Unit/Gherkin observers | Do values, errors, and states for concrete inputs match the contract? | Does this cover every input and operating condition? |
| proptest | Does the invariant hold in the generated domain? | What about inputs outside that domain or generator bias? |
| Kani harness | Does the property hold for the Rust function under the harness conditions? | Is the whole engine or economic model correct? |
| TLC | Do safety/liveness properties hold for the stated finite model and configuration? | Does that model match an unrestricted real system? |
| Generated source/binding checks | Does generation connect supported model/source semantics to its artifacts? | Does this prove arbitrary Rust/TLA+ programs or storage effects? |
| Architecture enforcement | Does the code violate declared owner, dependency, or effect rules? | Does every behavior match its specification? |
| Independent arithmetic/replay | Do calculations and restart behavior match independently derived expectations? | Does the evidence establish market realism or operational durability? |

[Verification rules](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [Generated-code guarantee boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Lifecycle-model scope](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## Standard repository commands

These are the application-root commands specified by the current AGENTS. First verify the prerequisites. Then identify any additional model, scenario, or harness that the change requires.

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

Run `npm --prefix spec/sgd run update` only for an intentional change to a generated contract. Then run readonly verification. Run the native checks. Do not expect verification to repair tracked generated output automatically. Review the SDK pin, lockfile, model, binding, and native-code diffs together. [Canonical commands](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [Pilot prerequisites and update workflow](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## CI for the reference main commit

[CI run 40084744457](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457) for main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`, checked on 2026-10-24:

| Job | Observed result |
| --- | --- |
| changes, fmt, clippy, test, cucumber, spec-arch, gate | success |
| standalone tla, kani | skipped |

The current workflow uses `ubuntu-latest`. Standalone TLC/Kani execution depends on changed paths. If the workflow cannot determine the base diff, its fail-safe definition runs both. Separately, `spec-arch` runs architecture verification and the pinned SDK's readonly Fact pilot verification.

Thus, “no TLC-related verification occurred” can be inaccurate. “The standalone tla job executed” can also be inaccurate. Distinguish jobs from steps. [CI definition](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml)

## Reading evidence records

Distinguish reports of local tests and independent review in a PR body from directly observed exact-head CI results. Do not combine results from different model configurations, harnesses, or execution versions into evidence for the entire current codebase. A stopped or partial search and a path-skipped job are not passes. A deliberate model mutant failing is also different from an observer exposing a fault in actual Rust code.

The documentation review used public current source, relevant PRs/issues, and exact-head CI. The review checked source paths, internal navigation, and the reference snapshot. It did not rerun Rust/TLC/Kani or perform market-strategy experiments. It did not read private market data or holdout data. This Wiki cites PR verification records only within their recorded scope when the review did not reproduce them.

## Changes requiring approval

AGENTS requires separate human approval for these changes and actions:

- Live-trading gates or order-submission capability.
- API secrets.
- Mainnet orders.
- Required CI checks or branch protection.
- Force-pushes.
- Deletion of stored market data.

Writing documentation or obtaining green CI does not replace that approval. `python-legacy` is reference-only. Do not execute it. Do not port it. [Approval and legacy restrictions](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

Next: [Current limits and next boundaries](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap-English).
