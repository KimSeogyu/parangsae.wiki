# Carry 회계와 lifecycle

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle-English)

`CarryEngine`은 funded spot-long/USD-M-short 한 쌍의 진입, hedge, 청산을 조정하고, `CarryLedger`는 그 과정의 자본과 손익을 기록한다. 현재 구현은 **합성 입력으로 회계와 lifecycle을 검증하는 bounded foundation**으로, 두 leg가 하나의 자본 풀을 어떻게 사용하고 해제하는지 다룬다. 별도 연구 후보인 C1 funding-carry와의 관계는 마지막 절에서 설명한다. [CarryEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [C1 후보](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

## 하나의 자본 풀과 두 지갑

`Allocation`은 total을 spot quote, perpetual collateral, idle cash로 나누고 합계와 비음수를 검사한다. 모든 경제 상태의 단일 writer인 `CarryLedger`는 spot BTC, perp short, fee, realized/unrealized perp P&L, funding을 각각 기록한다.

자본 계산의 핵심은 **perpetual short의 매도 명목 금액을 spendable cash에 더하지 않는 것**이다. 실제로 소유한 spot BTC를 매도하면 cash proceeds가 생기지만, perp short 진입은 같은 방식으로 현금을 만들어내지 않는다. Spot 가치 상승도 derivative margin cash와 구별한다. Portfolio equity는 spot cash + owned spot mark value + perp wallet + perp unrealized P&L + idle cash로 계산한다. [CarryLedger와 equity](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## 수수료를 반영한 hedge 수량

Hedge 수량의 기준은 gross 주문량이 아니라 **admitted fee-net owned BTC**다. Spot buy fee는 BTC 또는 USDT로 낼 수 있으며, BTC fee를 선택하면 실제 전달된 BTC가 줄어든다. 현재 spot sell fee는 USDT만 지원한다. Grid 불일치나 rounding dust로 수량을 맞출 수 없으면 엔진은 요청을 거절하고 잔여 계정과 증거를 보존한다.

수수료, slippage, lot/min-notional grid, wallet-local close/funding buffer, `AssumedMarginPolicy`는 모두 명시적인 scenario 입력이다. Provenance의 `VerifiedHistorical` variant는 입력의 출처를 표현하는 이름으로, 실제 입력 전체의 역사적 검증 여부는 별도 근거로 확인해야 한다. [CarrySession과 fee/grid/margin 타입](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## 진입·청산 단계와 실행 권한

정상 흐름은 spot을 확보하고 perp hedge를 만든 뒤, 청산 시 perp와 spot을 차례로 닫는 구조다.

```text
Flat → OpeningSpot → OpeningHedge → Hedged
                                     ↓
Closed ← ClosingSpot ← ClosingPerp

Unknown 또는 unsupported fact → Unresolved
```

이 그림은 주요 흐름을 간추린 것이며, 실제 phase는 account·orders·funding evidence를 함께 반영한다. 입력 데이터와 실행 권한도 분리한다. `LegAuthority`는 engine instance, full leg request, epoch, issued time에 묶인 private 권한으로, 복제하거나 직렬화할 수 없다. Dispatch는 current risk·clock·capital 조건을 다시 확인하면서 이 권한을 소비한다. [private authority와 coordinator](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

Perp hedge는 현재 관측 가능한 fee-net spot을 기준으로 진행한다. 청산에서는 perpetual을 먼저 닫고 **완전한 perp-flat cut**을 확인해야 spot exit로 넘어간다. Cancel ack만으로 과거 fill의 수신이 모두 끝났다고 볼 수 없으므로, 엔진은 필요한 증거가 모일 때까지 reservation을 유지한다. Partial fill, duplicate/conflict receipt, retained Unknown, complete priced cut이 다음 단계의 판단 근거다.

## Funding 시점과 늦게 도착한 receipt

`FundingBoundary`는 effective settlement 시점의 short quantity를 rate 없이 먼저 포착한다. 나중에 `FundingReceipt`가 rate와 명시적인 charge-mark proxy를 전달하면 엔진은 **그때 포착한 수량**으로 cashflow를 계산한다. Receipt 도착 전에 short를 일부 또는 전부 청산했어도 과거 settlement의 기준 수량은 그대로다.

이 계산을 위해 관측 시각, receipt identity, 충돌, pending funding, 미완료 증거를 유지한다. Charge mark는 scenario에서 선언한 proxy를 사용하며, exchange-associated account charge mark와 동일하다는 보장은 포함하지 않는다. [funding boundary와 receipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [CarryFundingReceipt](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/types.rs)

## 중단 상태와 재개 조건

엔진은 missing execution source, legging deadline, 불완전한 terminal evidence, 지원하지 않는 valuation을 미완료 상태로 드러낸다. `GridMismatch`는 요청 거절, `IncompleteCut`은 halt로 처리하며, 이 오류만으로 phase가 항상 즉시 `Unresolved`로 바뀌지는 않는다. `Unresolved`는 Unknown이나 retained unsupported fact를 반영하는 상태다. 미완료 상태에서 `EndOfInput`을 받으면 unsupported evidence도 남긴다.

`Resume`은 올바른 epoch, reconciliation, 현재 exposure bound 충족을 요구한다. Valuation 단계에서 실패한 경우에도 엔진은 phase를 refresh해 현재 unresolved 상태를 관찰할 수 있게 한다. 이 구분을 통해 요청 거절, halt, lifecycle phase를 각각 추적할 수 있다. [step와 resume](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs) · [구현·검증 PR #26](https://github.com/KimSeogyu/parangsae/pull/26)

## 양수 slippage에서의 PerpExit 결함

2026-10-24에 확인한 [issue #28](https://github.com/KimSeogyu/parangsae/issues/28)은 열려 있다. PerpExit preflight는 execution ceiling인 `max_price`를 reference quote처럼 전달한 뒤 BUY slippage를 다시 적용한다. 그 결과 perpetual slippage가 양수일 때 유효한 close를 거절할 수 있다.

이 설명의 근거는 기준 main의 소스를 따라 확인한 **source-traced finding**이다. 문서 작업에서 Rust regression을 실행한 결과는 아니며, 기존 zero-slippage fixture의 성공도 양수 slippage close를 검증하지는 않는다. [dispatch와 account_fill](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/carry/engine.rs)

## 설계 모델과 C1 연구 후보

`CarryCapital.tla`는 한 pair, 네 leg identity, 작은 quantity와 고정 가격을 사용하는 finite design model이다. 모델은 short principal 비가산, complete cut 전 reservation 유지, visible fee-net hedge를 확인한다. Funding, moving mark, margin tiers, fixed-point rounding, persistence, resume에 대한 Rust refinement는 이 검증의 범위 밖이다. 모델 README는 구현 전 기준을 담고 있으므로 coordinator 부재에 관한 문장은 당시의 상태로 읽어야 한다. 현재 coordinator는 구현되어 있으며, 이 crate-local model은 hosted standalone TLA job의 실행 대상이 아니다. [design model 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/spec/carry/README.md)

C1은 아직 preregistered되거나 실행되지 않은 설계 후보다. 7/14일 maximum-hold 제안 외에 entry, costs, clocks, source admission, capital/margin, sampling/gates를 확정해야 하며, spot clock quarantine와 funding mark gap도 남아 있다. 현재 CarryEngine의 범위는 합성 입력 foundation까지로, historical price runner, exchange transport, production journal은 없다. 따라서 합성 검증 결과는 dataset 승인, C1 실행·성과 또는 paper 배치 허가와 별도로 다룬다. [C1 DESIGN_CANDIDATE_NOT_PREREGISTERED NOT_RUN](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

다음: [개발 절차와 검증](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification).
