# 현재 한계와 다음 경계

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap-English)

현재 구현은 데이터 수집, 연구 회계, 합성 입력 기반 실행을 연결한다. 이 페이지는 각 기능을 사용할 때 필요한 전제와 다음 개발 과제를 정리한다. 기준은 2026-10-24에 확인한 main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`이며, 열린 issue와 CI 상태도 이 시점의 기록이다.

## 지원 범위와 개발 과제

| 영역 | 현재 기능 | 추가로 필요한 작업·근거 |
| --- | --- | --- |
| collector fold | generated complete-row comparison·grouping·counts·consuming reports | loaded resource/writer authority, 물리 저장의 multi-file atomicity |
| PIT | Causal views, closed-bar clocks, declared funding lag, decision-money projection | 측정된 역사적 publication/receipt, account-associated funding mark |
| 연구 execution | actual-fill sizing/hold, Keep, fixed terminal, causal ruin, H4 diagnostics | 각 family source/use-time 승인과 연구 실행 판단 |
| 단일 심볼 Risk/paper | opaque approvals, conservative reservations, priced fills/cuts, explicit resume | live network, exchange balances, 전체 engine refinement |
| journal replay | same-protocol single-writer restart, bounded frame validation | concurrent writers, power-loss/I/O failure 보장, protocol migration |
| carry | one-pool separated wallets, private leg authority, complete cut, captured funding quantity | 알려진 #28, historical runner, production journal, 역사적 margin·청산 조건의 적합성 |
| regime | scaffold | classifier |
| C1 | 설계 후보 문서 | preregistration, source admission, study run |

[README](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [generated 보장 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [paper replay 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [C1 후보](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

현재 paper 실행은 거래소 paper account와 연결되지 않은 합성 환경이며, 실거래 주문 transport도 구현되어 있지 않다. 전략 수익성과 운영 준비 상태를 판단하려면 별도의 연구 결과와 운영 검증이 필요하다. collector의 생성된 결과는 경로에 묶이지 않은 데이터이므로, 실제 파일 접근과 저장 효과는 애플리케이션이 관리한다.

## Carry close의 열린 결함

[Issue #28](https://github.com/KimSeogyu/parangsae/issues/28)은 양수 perpetual slippage에서 carry close preflight가 정상 종료를 거절하는 P2 결함을 다룬다. 기준 main에서는 열린 상태다. 근거는 source tracing이며, 문서 작성 과정에서 제안된 regression을 실행한 결과는 포함하지 않는다. 수정 후에는 해당 코드와 exact-head 검증 결과를 함께 확인해야 한다.

## 최근 구현의 변화

| 변경 | 현재 동작과 근거 |
| --- | --- |
| Reject-only paper stub의 교체 | 실제 Risk 승인, `PaperEngine`, journal replay를 제공한다. [PR #17](https://github.com/KimSeogyu/parangsae/pull/17) |
| Unknown 상태의 동기화 | 공통 transition이 Risk Unknown을 먼저 commit해 lifecycle과 연결한다. [PR #20](https://github.com/KimSeogyu/parangsae/pull/20) |
| Replay 입력의 admission 강화 | native 입력에도 decoder-equivalent admission과 equality를 요구한다. [PR #23](https://github.com/KimSeogyu/parangsae/pull/23) |
| Collector 검증의 확대 | metrics/depth raw archive와 stored canonical key·payload를 비교한다. [PR #21](https://github.com/KimSeogyu/parangsae/pull/21) |
| Target 실행의 시점 수정 | `run_targets`가 decision 가격 선계산 대신 actual fill sizing을 사용하고, fixed terminal에서 체결 실패를 technical failure로 처리한다. [PR #25](https://github.com/KimSeogyu/parangsae/pull/25) |
| Carry runtime 기반의 구현 | 합성 coordinator는 [PR #26](https://github.com/KimSeogyu/parangsae/pull/26)에 구현되었다. C1 전략은 [PR #27](https://github.com/KimSeogyu/parangsae/pull/27)의 미등록 설계 후보다. |

## 검증 결과의 적용 범위

기준 main의 [CI 실행](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457)은 성공했으며, standalone `tla`와 `kani` job은 path filter로 skipped되었다. 문서 작성은 소스와 원격 상태의 대조를 바탕으로 했다. Rust·TLC·Kani 재실행, 전략 실행, 시장·holdout 데이터 열람은 이 작업 범위에 포함하지 않았다.

lifecycle 모델에는 완료된 1-intent 결과와 중단된 2-intent 탐색이 있다. 이 결과를 사용할 때는 해당 모델의 상태 공간에 한정해 해석한다. 현재 `PaperEngine` 전체의 refinement는 별도 과제다. crate-local carry 모델도 유한한 설계 모델의 근거이며, hosted standalone TLA discovery 범위와 구별된다.

collector의 생성 계약은 지원된 erasure와 source binding을 다룬다. arbitrary program의 증명, 모든 Cargo target/feature, 물리 writer 권한과 저장 효과는 범위 밖이다. journal의 same-protocol restart 역시 single-writer 조건을 전제로 하며, power loss·concurrent writer·I/O failure·protocol upgrade는 추가 검증이 필요하다. [CI](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml) · [lifecycle model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md) · [carry model](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md) · [SDK integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 연구 결과를 해석하는 조건

완료된 H1/H2 diagnostic은 재구성 source 계약과 원래 실행 convention을 따른다. H4 amendment는 새 연구의 pre-results correction으로 적용되며, sealed H1/H2 결과는 기존 convention을 유지한다. H4의 directional fade와 C1의 paired carry는 서로 다른 가설이다. C1은 source admission과 preregistration, 실행 판단이 남아 있는 설계 후보로 다룬다.

불완전한 역사적 탐색 이력 때문에 유리한 development 결과에도 `INCONCLUSIVE_HISTORY` ceiling이 적용된다. funding publication lag, mark proxy, source clock의 한계 역시 결과 해석의 전제로 남는다. `2025-10-01` 이후 holdout은 닫혀 있으며, 후보 문서나 합성 engine의 존재만으로 새 시장 데이터 사용이나 실행이 허용되지는 않는다. [H1/H2 계약](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 후보](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## 다음 개발 방향

현재 경계에서 도출되는 우선 과제는 결함의 재현, 상태 소유권의 강화, 그리고 모델과 실제 효과 사이의 연결이다. 아래 항목은 개발 방향이며 확정된 delivery 일정은 아니다.

1. 확인된 결함을 observer로 재현한다.
2. 기존 안전 경계를 보존하면서 결함의 원인을 수정한다.
3. 불필요한 mutable state, 권한 복제, unchecked restore를 줄인다.
4. 생성 범위를 넓힐 때 실제 application source와 effect boundary를 함께 연결한다.
5. 모델, runtime, persistence, market realism을 각각의 계약에 맞게 검증한다.
6. 새 연구의 source, clock, execution, 분모, 이력을 합의한 뒤 실행과 결과를 판단한다.

설계 개선의 기준은 필요한 검사를 더하는 동시에, 잘못된 조작을 허용하던 경로를 줄이는 것이다. [처음으로](https://github.com/KimSeogyu/parangsae/wiki/Home).

문체 참고: [ASD-STE100 공식 FAQ](https://www.asd-ste100.org/STE_faq.html) · [공식 도구 안내](https://asd-ste100.org/STEsoftware.html).
