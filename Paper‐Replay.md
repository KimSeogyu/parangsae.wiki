# 오프라인 paper와 재시작

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay-English)

paper replay는 **합성 입력을 이용한 engineering fixture**다. 시장 전략 replay나 거래소의 paper account가 아니다. 순수 PaperEngine에 전달할 원래 입력과 주입된 시각을 먼저 journal에 기록하고, 같은 protocol로 재시작하면 실제 Risk authority와 회계를 다시 계산한다. 승인 토큰이나 임의 checkpoint를 저장해 권한으로 복원하지 않는다. [OfflineReplay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## 경계의 순서

```text
PaperSession → PaperEngine::new의 session validation
PaperCommand → wire decoder와 같은 native admission 및 equality 확인
  → 완전한 ingress frame 기록 + sync
  → PaperEngine::step
  → outcome과 읽기용 snapshot

restart
  → bounded journal decode와 header 확인
  → initial session으로 새 private engine 생성
  → 원래 입력·원래 clocks를 순서대로 다시 적용
```

원장에 적용되기 전에 durable input이 남았어도 restart replay가 그 입력을 반영한다. 성공한 outcome만 기록하는 구조가 아니므로 schema-valid engine refusal와 latched protocol error도 원래 입력으로 재현한다. [apply와 resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## native input도 같은 protocol을 통과한다

Rust에서 직접 만든 입력이라도 restart decoder가 읽을 수 없다면 journal에 쓰면 안 된다. `PaperCommand::admit`는 기존 wire conversion으로 round-trip하고 전체 값이 같은지 검사한다. invalid zero mark/order/fill과 중첩 fill은 typed input error로 journal/engine mutation 전에 거절한다. schema상 유효하지만 engine이 거절하는 입력은 그대로 보존한다. 이 구분은 [PR #23](https://github.com/KimSeogyu/parangsae/pull/23)에서 보강되었다. [admit](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs)

이 변경은 과거 invalid complete record를 수리하거나 새 protocol migration을 추가하지 않는다. input schema, engine refusal, storage corruption은 서로 다른 오류다.

## journal의 보장 범위

| 항목 | 현재 동작 |
| --- | --- |
| 새 경로 | `create_new`로 기존 파일 overwrite 거절 |
| frame | magic, 순서 번호, 길이, header/payload digest와 완료 marker |
| 기록 순서 | complete frame을 write/sync한 뒤 engine에 적용 |
| 정상 재시작 | 같은 version의 initial session과 입력으로 재구성 |
| incomplete final frame | 유효한 complete prefix까지만 복구 |
| complete/interior corruption | 거절; 조용히 skip하지 않음 |
| 불확실한 append | handle을 poison하고 reopen/recovery 요구 |
| capacity | record 1 MiB, journal 64 MiB, 최대 16,384 records |

[journal 구현과 상수](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/journal.rs)

digest는 accidental corruption을 발견하는 framing 수단이지 악의적 변경에 대한 인증이나 경제 의미의 증명은 아니다. 한 process/한 writer 전제이며 실제 interprocess lock은 없다. concurrent writer, power-loss durability, injected I/O fault coverage, protocol migration은 이 범위 밖이다. [replay 한계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [통합 PR #17](https://github.com/KimSeogyu/parangsae/pull/17)

## CLI 계약

아래는 인터페이스 설명이다. 실제 fixture 실행이나 시장 데이터 사용을 의미하지 않는다.

```text
paper_replay run <fixture.json> <new-journal> [--stop-after <total-input-count>]
paper_replay resume <fixture.json> <existing-journal> [--stop-after <total-input-count>]
```

fixture는 session과 commands의 배열이다. resume은 session과 durable command prefix가 fixture와 정확히 일치해야 한다. `--stop-after`는 이번에 추가할 개수가 아니라 **총 input 개수**다. 알려진 상한 초과는 journal create/recover 전에 거절한다. 이미 처리한 prefix보다 작은 하한 검사는 reopen 후 이루어지므로 모든 잘못된 CLI 입력이 언제나 filesystem 무변경이라는 보장은 없다. [CLI 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/bin/paper_replay.rs)

현재 stop/resume 검증은 same-protocol separate-process engineering evidence다. 이를 운영 journal, 저장장치 전원 상실 내구성, historical exchange replay로 확대하지 않는다. 다음: [[Carry 회계와 lifecycle|Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle]].
