# 오프라인 paper와 재시작

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay-English)

Paper replay는 원래 입력과 주입된 시각을 journal에 남겨 순수 `PaperEngine`의 승인과 회계를 재구성하는 기능이다. 입력을 먼저 기록하고 엔진에 적용하므로, 같은 protocol로 재시작하면 초기 session부터 동일한 처리 과정을 다시 밟을 수 있다. 복구의 근거는 저장된 승인 토큰이나 임의 checkpoint가 아니라 **합성 입력을 사용하는 engineering fixture**다. [OfflineReplay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## 기록에서 재시작까지

session은 `PaperEngine::new`의 validation을 거치고, command는 wire decoder와 같은 admission 경계를 통과한다. 정상 입력은 완전한 frame으로 기록하고 sync한 뒤 엔진에 전달한다.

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

엔진에 아직 적용하지 못한 입력이 journal에 남아 있어도 restart replay가 이를 처리한다. 기록 대상이 성공한 outcome에 한정되지 않으므로 schema-valid engine refusal와 latched protocol error도 원래 입력에서 재현할 수 있다. 이 방식으로 새 private engine이 실제 Risk authority와 회계를 다시 계산한다. [apply와 resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## Native 입력과 wire protocol의 일치

Rust에서 직접 만든 입력도 재시작 decoder가 같은 값으로 읽을 수 있어야 한다. `PaperCommand::admit`는 기존 wire conversion으로 round-trip한 뒤 전체 값의 equality를 확인한다. Invalid zero mark/order/fill과 중첩 fill은 typed input error로 처리하며, 이 검사는 journal이나 engine이 바뀌기 전에 끝난다. 반면 schema가 유효한 입력은 engine이 거절하더라도 원형 그대로 기록한다. [PR #23](https://github.com/KimSeogyu/parangsae/pull/23)은 이 두 경계를 분리해 native 입력과 restart protocol의 일치를 보강했다. [admit](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs)

오류를 해석할 때도 input schema, engine refusal, storage corruption을 구분한다. Admission은 새 입력의 적합성을 확인하는 경계로, 과거의 invalid complete record 수리나 protocol migration까지 담당하지 않는다.

## Journal의 복구 규칙

| 항목 | 현재 동작 |
| --- | --- |
| 새 경로 | `create_new`로 기존 파일 overwrite 거절 |
| frame | magic, 순서 번호, 길이, header/payload digest와 완료 marker |
| 기록 순서 | complete frame을 write/sync한 뒤 engine에 적용 |
| 정상 재시작 | 같은 version의 initial session과 입력으로 재구성 |
| incomplete final frame | 유효한 complete prefix까지만 복구 |
| complete/interior corruption | 오류로 거절하며 건너뛰지 않음 |
| 불확실한 append | handle을 poison하고 reopen/recovery 요구 |
| capacity | record 1 MiB, journal 64 MiB, 최대 16,384 records |

불완전한 마지막 frame은 유효한 complete prefix까지 복구할 수 있지만, 완성된 record나 중간 영역의 손상은 건너뛰지 않는다. Digest는 이 과정에서 accidental corruption을 찾는 framing 수단이며, 악의적 변경에 대한 인증이나 경제적 의미의 검증과는 역할이 다르다. [journal 구현과 상수](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/journal.rs)

현재 구현은 한 process와 한 writer를 전제로 하며 interprocess lock은 제공하지 않는다. 검증된 stop/resume 범위도 같은 protocol을 사용하는 별도 process 간 engineering 동작이다. Concurrent writer, power-loss durability, injected I/O fault coverage, protocol migration은 별도의 검증 과제로 남아 있다. 따라서 이 기능의 용도는 합성 입력 복구이며, 운영 journal이나 historical market/exchange replay, 거래소 paper account까지 포함하지 않는다. [replay 한계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [통합 PR #17](https://github.com/KimSeogyu/parangsae/pull/17)

## CLI 사용 조건

CLI는 fixture의 session과 commands 배열을 새 journal에 적용하거나, 기존 journal에서 이어서 처리한다.

```text
paper_replay run <fixture.json> <new-journal> [--stop-after <total-input-count>]
paper_replay resume <fixture.json> <existing-journal> [--stop-after <total-input-count>]
```

Resume은 session과 durable command prefix가 fixture와 정확히 일치할 때만 진행한다. `--stop-after`는 이번 호출에서 추가할 개수가 아니라 **처리할 총 input 개수**를 지정한다. 알려진 상한을 넘으면 journal create/recover 전에 거절하지만, 이미 처리한 prefix보다 작은 값인지는 reopen 후 확인한다. 이 순서 때문에 잘못된 하한을 전달한 호출도 filesystem을 바꿀 수 있다. [CLI 구현](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/bin/paper_replay.rs)

다음: [Carry 회계와 lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle).
