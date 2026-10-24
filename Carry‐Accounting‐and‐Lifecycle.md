# Carry 회계와 lifecycle

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English)

현재 carry 구현은 funded spot-long/USD-M-short 한 쌍의 **bounded synthetic accounting과 lifecycle foundation**이다. `CarryEngine`과 `CarryLedger`는 실제 소스에 있지만 historical price runner, exchange transport, production journal은 없다. 별도 C1 funding-carry 전략은 설계 후보이며 preregistered/run 상태가 아니다. [CarryEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [C1 후보](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## 하나의 자본 풀과 두 지갑

`Allocation`은 total을 spot quote, perpetual collateral, idle cash로 분리하며 합계와 비음수를 검사한다. `CarryLedger`가 모든 경제 상태의 단일 writer다. spot BTC, perp short, fee, realized/unrealized perp P&L, funding을 별도로 기록한다.

가장 중요한 규칙은 **perpetual short를 열었다고 매도 명목 금액을 spendable cash로 더하지 않는 것**이다. 소유한 spot BTC를 실제 매도했을 때는 cash proceeds가 생긴다. spot 가치 상승이 자동으로 derivative margin cash가 되지는 않는다. portfolio equity는 spot cash + owned spot mark value + perp wallet + perp unrealized P&L + idle cash로 계산한다. [CarryLedger와 equity](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## gross 주문과 fee-net hedge

spot buy fee는 BTC 또는 USDT일 수 있고 현재 spot sell fee는 USDT만 지원한다. BTC fee는 실제 전달된 BTC를 줄인다. hedge는 equal gross orders가 아니라 **admitted fee-net owned BTC**에 맞춰야 한다. grid가 맞지 않거나 rounding dust가 남으면 정확한 hedge라고 부르지 않고 거절과 잔여 계정·증거를 보존한다. 이 오류만으로 항상 phase가 즉시 `Unresolved`가 되는 것은 아니다.

수수료, slippage, lot/min-notional grid, wallet-local close/funding buffer와 `AssumedMarginPolicy`는 명시적 scenario 입력이다. `VerifiedHistorical`이라는 provenance variant가 존재한다는 사실만으로 실제 모든 입력이 역사적으로 검증되었다고 볼 수 없다. [CarrySession과 fee/grid/margin 타입](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## 단계와 권한

```text
Flat → OpeningSpot → OpeningHedge → Hedged
                                     ↓
Closed ← ClosingSpot ← ClosingPerp

Unknown 또는 unsupported fact → Unresolved
```

이는 이해를 위한 정상 흐름이다. 모든 합법 전이를 열거한 상태도는 아니다. 실제 phase는 account·orders·funding evidence를 반영한다. 입력에는 데이터만 있고 permit은 없다. `LegAuthority`는 engine instance, full leg request, epoch, issued time에 묶인 private non-clone/non-serializable 권한이다. dispatch가 이를 소비하며 current risk·clock·capital 조건을 재검사한다. [private authority와 coordinator](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

perp hedge는 보이는 fee-net spot에 대해서만 진행한다. exit는 perpetual을 먼저 닫고 **완전한 perp-flat cut**을 확인한 뒤 spot exit를 허용한다. cancel ack는 모든 과거 fill을 받았다는 증거가 아니므로 reservation을 성급히 풀지 않는다. partial fill, duplicate/conflict receipt, retained Unknown, complete priced cut이 다음 단계를 결정한다.

## funding boundary와 늦은 receipt

`FundingBoundary`는 rate 없이 effective settlement 시점의 short quantity를 먼저 포착한다. 나중 `FundingReceipt`가 rate와 명시적 charge-mark proxy를 제공하면 **포착한 수량**으로 cashflow를 계산한다. receipt 도착 전에 short가 부분/완전 청산되었더라도 현재 잔고로 과거 settlement를 다시 계산하지 않는다.

관측 시각, receipt identity, 충돌, pending funding과 끝나지 않은 증거를 유지한다. charge mark는 선언된 proxy이지 exchange-associated account charge mark라고 주장하지 않는다. [funding boundary와 receipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [CarryFundingReceipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## 중단과 unresolved

missing execution source, legging deadline, 불완전한 terminal evidence, 지원하지 않는 valuation 등은 정상 종료로 숨기지 않는다. `GridMismatch`는 요청을 거절하고 `IncompleteCut`은 halt를 유발하지만, 이 오류만으로 phase가 항상 즉시 `Unresolved`가 되는 것은 아니다. Unknown 또는 retained unsupported fact가 있으면 `Unresolved`로 표시하며, 미완료 상태의 `EndOfInput`도 unsupported evidence를 남긴다. `Resume`에는 올바른 epoch와 reconciliation, 현재 exposure bound 충족이 필요하다. 이미 평가 단계에서 실패한 경우도 현재 phase를 refresh하여 unresolved 상태를 관찰할 수 있게 한다. [step와 resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [구현·검증 PR #26](https://github.com/KimSeogyu/parangsae/pull/26)

## 현재 알려진 결함

2026-10-24 확인 시 [issue #28](https://github.com/KimSeogyu/parangsae/issues/28)은 열려 있다. PerpExit preflight가 `max_price`라는 execution ceiling을 reference quote처럼 전달한 뒤 BUY slippage를 다시 적용하여 양수 perpetual slippage에서 유효한 close를 거절할 수 있다. 이는 current main의 **source-traced finding**이며 이 문서 작업에서 Rust regression을 실행한 결과는 아니다. zero-slippage fixture가 통과했다는 이유로 양수 slippage close까지 검증되었다고 쓰지 않는다. [dispatch와 account_fill](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

## 모델과 연구 후보를 구분하기

`CarryCapital.tla`는 한 pair, 네 leg identity, 작은 quantity와 고정 가격의 finite design model이다. short principal 비가산, complete cut 전 reservation 유지, visible fee-net hedge를 확인한다. funding·moving mark·margin tiers·fixed-point rounding·persistence·resume의 Rust refinement 증명이 아니다. 해당 README는 구현 전 기준을 기록하므로 “아직 coordinator가 없다”는 역사적 문장을 현재 코드 상태로 재인용하지 않는다. hosted standalone TLA job이 이 crate-local model을 실행한다고도 주장하지 않는다. [design model 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md)

C1의 7/14일 maximum-hold 제안은 완성된 전략 계약이 아니다. entry, costs, clocks, source admission, capital/margin, sampling/gates가 미확정이고 spot clock quarantine와 funding mark gap이 남아 있다. 합성 foundation 통과는 dataset 승인이나 C1 실행·성과·paper 배치 허가가 아니다. [C1 DESIGN_CANDIDATE_NOT_PREREGISTERED NOT_RUN](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

다음: [[개발 절차와 검증|Development%E2%80%90and%E2%80%90Verification]].
