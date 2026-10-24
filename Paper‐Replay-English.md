# Offline paper execution and restart

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay) · **English**

Paper replay is an **engineering fixture using synthetic inputs**. It is neither a market-strategy replay nor an exchange paper account. Replay first writes the original inputs and injected times to the journal. These inputs then go to the pure PaperEngine. A restart under the same protocol reconstructs actual Risk authority and accounting. It does not serialize approval tokens or arbitrary checkpoints and restore them as authority. [OfflineReplay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## Boundary order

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

If the journal contains a durable input that the engine did not apply, restart replay applies it. This design does not record only successful outcomes. Replay also reproduces schema-valid engine refusals and latched protocol errors from their original inputs. [Apply and resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## Native inputs pass through the same protocol

If the restart decoder cannot read an input, do not write it to the journal. This rule also applies to native Rust inputs.

`PaperCommand::admit` round-trips it through the existing wire conversion and verifies equality of the complete value. Admission refuses invalid zero-valued mark, order, and fill fields, including nested fills. It returns a typed input error before journal or engine mutation. Admission preserves schema-valid inputs unchanged, even if the engine may refuse them. [PR #23](https://github.com/KimSeogyu/parangsae/pull/23) strengthened this distinction. [Admit](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs)

This change does not repair historical invalid complete records. It does not add protocol migration. Input-schema errors, engine refusals, and storage corruption are different errors.

## Journal guarantees and limits

| Item | Current behavior |
| --- | --- |
| New path | `create_new` refuses to overwrite an existing file |
| Frame | Magic, sequence number, length, header/payload digests, and completion marker |
| Write order | Write and sync the complete frame before applying it to the engine |
| Normal restart | Reconstruct from the initial session and inputs of the same version |
| Incomplete final frame | Recover only through the valid complete prefix |
| Complete/interior corruption | Refuse it. Do not silently skip it |
| Uncertain append | Poison the handle and require reopening/recovery |
| Capacity | 1 MiB per record, 64 MiB per journal, at most 16,384 records |

[Journal implementation and constants](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/journal.rs)

Digests help the framing mechanism detect accidental corruption. They do not authenticate data against malicious changes or prove economic meaning. The scope assumes one process and one writer. The implementation has no interprocess lock. Concurrent writers, power-loss durability, injected I/O fault coverage, and protocol migration are outside this scope. [Replay limits](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [Integration PR #17](https://github.com/KimSeogyu/parangsae/pull/17)

## CLI contract

The following describes the interface. It does not report a fixture execution or the use of market data.

```text
paper_replay run <fixture.json> <new-journal> [--stop-after <total-input-count>]
paper_replay resume <fixture.json> <existing-journal> [--stop-after <total-input-count>]
```

A fixture contains a session and an array of commands. Resume requires the session and durable command prefix to match the fixture exactly. `--stop-after` means the **total input count**, not the number to append in this invocation. The CLI refuses a count above the known upper bound before journal creation or recovery. The CLI verifies the lower bound against the processed prefix after reopening. Thus, some invalid CLI inputs can change the filesystem. [CLI implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/bin/paper_replay.rs)

The current stop/resume verification provides engineering evidence from separate processes that use the same protocol. Do not extend this evidence to a production journal, storage-device power-loss durability, or historical exchange replay. Next: [Carry accounting and lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English).
