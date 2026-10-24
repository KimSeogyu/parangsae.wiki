# 현재 한계와 다음 경계

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap-English)

이 페이지는 “계획”, “소스에 구현됨”, “관측한 검증”, “미지원”을 구분한다. source와 model의 오래된 설명이 현재 runtime 상태와 다를 때는 기준 commit과 적용 범위를 함께 읽는다. 기준은 2026-10-24 main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`이다.

## 구현과 보장 범위

| 영역 | 구현됨 | 남아 있는 경계 |
| --- | --- | --- |
| collector fold | generated complete-row comparison·grouping·counts·consuming reports | loaded resource/writer authority, 물리 저장의 multi-file atomicity |
| PIT | Causal views, closed-bar clocks, declared funding lag, decision-money projection | 측정된 역사적 publication/receipt, account-associated funding mark |
| 연구 execution | actual-fill sizing/hold, Keep, fixed terminal, causal ruin, H4 diagnostics | 각 family source/use-time 승인과 연구 실행 판단 |
| 단일 심볼 Risk/paper | opaque approvals, conservative reservations, priced fills/cuts, explicit resume | live network, exchange balances, 전체 engine refinement |
| journal replay | same-protocol single-writer restart, bounded frame validation | concurrent writers, power-loss/I/O failure 보장, protocol migration |
| carry | one-pool separated wallets, private leg authority, complete cut, captured funding quantity | 알려진 #28, historical runner, production journal, 실제 margin 적합성 |
| regime | scaffold | classifier |
| C1 | 설계 후보 문서 | preregistration·source admission·study run 모두 아님 |

[README](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [generated 보장 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [paper replay 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [C1 후보](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## 현재 열린 결함

[Issue #28](https://github.com/KimSeogyu/parangsae/issues/28)은 양수 perpetual slippage가 carry close preflight를 잘못 거절하는 source-traced P2 finding이다. 이 문서의 기준 main에서 열린 상태다. issue의 제안 regression은 문서 작성자가 실행한 결과가 아니다. 다른 수정이 merge되면 해당 source와 exact-head 검증을 다시 읽은 뒤 이 행을 갱신한다.

## 최근 바뀐 설명

| 오래된 설명 | 현재 설명과 근거 |
| --- | --- |
| paper는 reject-only stub | 실제 Risk-approved PaperEngine과 journal replay, [PR #17](https://github.com/KimSeogyu/parangsae/pull/17) |
| Unknown lifecycle과 Risk가 따로 남을 수 있음 | 공통 transition에서 Risk Unknown을 먼저 commit, [PR #20](https://github.com/KimSeogyu/parangsae/pull/20) |
| native replay input은 항상 restart 가능 | decoder-equivalent admission과 equality를 요구, [PR #23](https://github.com/KimSeogyu/parangsae/pull/23) |
| verify는 metrics/depth raw만 봄 | stored canonical key/payload와 비교, [PR #21](https://github.com/KimSeogyu/parangsae/pull/21) |
| target을 decision 가격으로 먼저 sizing하고 마지막 tradable open으로 돌아감 | run_targets는 actual fill sizing, fixed terminal과 technical failure, [PR #25](https://github.com/KimSeogyu/parangsae/pull/25) |
| carry coordinator는 제안뿐 | 합성 runtime foundation은 구현됨, [PR #26](https://github.com/KimSeogyu/parangsae/pull/26); C1 전략은 [PR #27](https://github.com/KimSeogyu/parangsae/pull/27)의 미등록 후보 |

## 검증을 과장하지 않기

- current main CI success는 관측되었지만 standalone TLA/Kani는 skipped다.
- lifecycle의 1-intent 모델 결과는 2-intent 중단 탐색이나 현재 paper engine 전체의 증명이 아니다.
- crate-local carry model은 finite design evidence이며 hosted standalone TLA discovery 범위와 다르다.
- generated collector fold의 지원된 erasure/source binding은 storage authority나 arbitrary program proof가 아니다.
- same-protocol restart는 power loss, concurrent writers, protocol upgrades의 검증이 아니다.

[CI](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml) · [lifecycle model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md) · [carry model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md) · [SDK integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 연구 판단의 한계

완료된 H1/H2 diagnostic은 별도 재구성 source 계약과 원래 실행 convention을 갖는다. H4 amendment는 새 study의 pre-results correction이며 H1/H2 sealed 결과를 새 convention으로 다시 주장하지 않는다. H4는 directional fade, C1은 paired carry라는 다른 가설이다. C1 후보 문서와 합성 engine은 어느 것도 새로운 시장 데이터 admission이나 실행 허가가 아니다.

불완전한 역사적 탐색 이력으로 유리한 development 결과에도 `INCONCLUSIVE_HISTORY` ceiling이 남는다. funding publication lag·mark proxy·source clock 한계를 유리한 결과로 해소했다고 표현하지 않는다. `2025-10-01` 이후 holdout은 닫혀 있다. [H1/H2 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 후보](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## 다음 변경의 방향

확정된 delivery 일정이 아니라 현재 경계에서 도출되는 개발 방향은 다음과 같다.

1. 확인된 결함을 observer로 재현하고 기존 안전 경계를 보존하며 원인을 고친다.
2. 불필요한 mutable state·권한 복제·unchecked restore를 줄인다.
3. 생성 범위를 넓힐 때 실제 application source와 effect boundary를 함께 연결한다.
4. 모델·runtime·persistence·market realism을 별도 계약으로 검증한다.
5. 새 연구는 코드가 있다는 이유가 아니라 source·clock·execution·분모·이력이 합의된 뒤 판단한다.

Wiki는 이 경계를 설명하고 source로 안내한다. 추가 checker나 해시 목록이 설계 개선을 대신하지 않는다. [[처음으로|Home]].
