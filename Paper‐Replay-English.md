# Offline paper execution and restart

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay) · **English**

Paper replay records original inputs and injected times so that the pure `PaperEngine` can reconstruct approvals and accounting after a restart. It writes each input before applying it, then replays the initial session and commands under the same protocol. Recovery therefore derives authority from **an engineering fixture with synthetic inputs**, rather than serialized approval tokens or arbitrary checkpoints. [OfflineReplay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## From recording to restart

`PaperEngine::new` validates the session, while each command passes through the same admission boundary as the wire decoder. Replay writes and syncs a complete frame before sending the command to the engine.

```text
PaperSession → session validation in PaperEngine::new
PaperCommand → native admission through the wire decoder's conversion, plus equality check
  → write and sync a complete ingress frame
  → PaperEngine::step
  → outcome and read-only snapshot

restart
  → bounded journal decoding and header validation
  → create a new private engine from the initial session
  → reapply the original inputs and original clocks in order
```

Restart replay applies any durable input that the engine had not yet processed. Because the journal records inputs rather than only successful outcomes, it also reproduces schema-valid engine refusals and latched protocol errors. A new private engine uses this sequence to rebuild actual Risk authority and accounting. [Apply and resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## Matching native inputs to the wire protocol

Native Rust inputs must decode to the same values after restart. `PaperCommand::admit` round-trips each command through the existing wire conversion and compares the complete value. Admission rejects invalid zero-valued mark, order, and fill fields, including nested fills, before journal or engine mutation. It returns a typed input error for these failures. In contrast, a schema-valid input enters the journal unchanged even when the engine refuses it. [PR #23](https://github.com/KimSeogyu/parangsae/pull/23) strengthened this separation between protocol admission and engine behavior. [Admit](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs)

Input-schema errors, engine refusals, and storage corruption therefore require separate interpretation. Admission validates new inputs, without repairing historical invalid complete records or migrating the protocol.

## Journal recovery rules

| Item | Current behavior |
| --- | --- |
| New path | `create_new` refuses to overwrite an existing file |
| Frame | Magic, sequence number, length, header/payload digests, and completion marker |
| Write order | Write and sync the complete frame before applying it to the engine |
| Normal restart | Reconstruct from the initial session and inputs of the same version |
| Incomplete final frame | Recover only through the valid complete prefix |
| Complete/interior corruption | Refuse the corrupt record instead of skipping it |
| Uncertain append | Poison the handle and require reopening/recovery |
| Capacity | 1 MiB per record, 64 MiB per journal, at most 16,384 records |

Recovery can retain the valid complete prefix when the final frame is incomplete. Corruption in a complete record or inside the journal instead causes refusal. Digests detect accidental corruption in the framing mechanism, rather than authenticating malicious changes or proving economic meaning. [Journal implementation and constants](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/journal.rs)

The implementation assumes one process and one writer, without an interprocess lock. Current stop/resume evidence covers separate processes that use the same protocol. Concurrent writers, power-loss durability, injected I/O fault coverage, and protocol migration remain outside that verification scope. The feature supports synthetic-input recovery, not a production journal, historical market or exchange replay, or an exchange paper account. [Replay limits](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [Integration PR #17](https://github.com/KimSeogyu/parangsae/pull/17)

## CLI usage conditions

The CLI applies a fixture's session and command array to a new journal or continues from an existing journal.

```text
paper_replay run <fixture.json> <new-journal> [--stop-after <total-input-count>]
paper_replay resume <fixture.json> <existing-journal> [--stop-after <total-input-count>]
```

Resume requires an exact match between the fixture and the journal's session and durable command prefix. `--stop-after` specifies the **total input count**, rather than the number to append during this invocation. The CLI refuses a count above the known upper bound before journal creation or recovery. It checks whether the count falls below the processed prefix only after reopening. As a result, a call with an invalid lower bound can still change the filesystem. [CLI implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/bin/paper_replay.rs)

Next: [Carry accounting and lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English).
