# Risk와 주문 lifecycle

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle-English)

`PaperEngine`은 단일 심볼 paper 주문의 승인, 체결, 회계를 한곳에서 조정한다. `RiskGate`가 요청을 검토해 실행 권한을 발급하고, 엔진은 그 권한을 사용하면서 주문 진행 상태와 경제적 잔고를 함께 갱신한다. 이 구조에서는 주문 요청 데이터, 실행을 허용하는 승인 토큰, 실제 fill을 반영한 회계 상태가 각각 다른 역할을 맡는다. [실행 계층](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## RiskGate의 승인과 노출 관리

RiskGate는 BTCUSDT의 position과 conservative reservation, halt epoch를 소유한다. 초기 equity를 기준으로 정한 session loss anchor와 처리한 receipt identity도 유지한다. `Limits`는 order, position, notional, loss, approval-age, mark-age, capacity의 상한을 명시하며, session 상태는 임의의 일자 rollover나 자동 reset 없이 이어진다.

승인 결과인 `ApprovedOrder`는 issuing gate, full request와 intent/attempt, ticket, halt epoch, issued time에 묶인다. 호출자는 공개 API로 이를 생성·복제·역직렬화할 수 없고, dispatch는 현재 causal valuation과 instrument rules를 다시 확인한 뒤 권한을 소비한다. RiskGate는 반대 방향의 reservation도 상계하지 않고 각각 유지하며, 거절한 ID의 binding도 보존한다. 따라서 반대 주문이나 같은 ID의 재사용으로 기존 노출을 숨길 수 없다. [권한과 gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [limits와 request](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/types.rs)

가격, equity, receipt가 계속 바뀌므로 승인 이후에도 동적 위험 검사가 필요하다. Moving-mark breach가 발생한 뒤에는 알려진 exposure를 엄격히 줄이는 새 protective order를 허용할 수 있다. 이 주문으로 노출을 줄여도 halt latch는 유지되며, 정상 처리를 재개하려면 portfolio reconciliation과 명시적인 resume epoch를 각각 거쳐야 한다. [Risk 구현 PR #15](https://github.com/KimSeogyu/parangsae/pull/15)

## 주문 진행 상태와 전이

수작성 lifecycle의 `OrderProgress`는 상태, 누적 수량, attempt, sent/acked, fill IDs를 private 필드로 관리한다. 공개 setter와 Default 대신 `transition`이 기존 상태로부터 다음 상태를 계산하고, checkpoint 복원도 validation을 거친다. lifecycle은 다음 아홉 상태를 사용한다.

```text
PendingNew, Acked, PartiallyFilled, Filled,
PendingCancel, Canceled, Rejected, Expired, Unknown
```

일반적인 체결 흐름은 `PendingNew → Acked → PartiallyFilled → Filled`이며, cancel·timeout·recovery는 여기서 별도 경로로 분기한다. 이 흐름은 전체 전이표를 간추린 것이다. 각 전이는 overfill, 잘못된 attempt, ack 없는 Acked 같은 입력을 오류로 처리한다. 값을 clamp해 유효한 상태로 바꾸거나, 가득 찬 fill-ID buffer에서 기존 증거를 조용히 evict하지 않는다. [lifecycle 코드](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs)

## Unknown과 완전한 정산 증거

Unknown은 주문의 실제 상태를 판단할 증거가 부족할 때 사용하는 상태다. 이때 엔진은 reservation과 exposure를 보수적으로 유지하면서 새 위험을 만드는 권한을 제한한다. 주문이 없거나 포지션이 flat하다는 해석은 이런 상태와 맞지 않는다.

PaperEngine의 공통 전이 경계는 다음 lifecycle이 Unknown일 때 **`Settlement::Unknown`을 RiskGate에 먼저 commit한 뒤 그 상태를 공개**한다. Timeout과 ack/fill 없이 cancel이 거절된 경우에 같은 규칙을 적용한다. 이 순서는 lifecycle만 Unknown이고 Risk는 Known으로 남을 수 있었던 경로를 막으며, [PR #20](https://github.com/KimSeogyu/parangsae/pull/20)에서 반영되었다. [공통 change 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

정산에는 가격과 receipt를 모두 포함한 complete terminal cut이 필요하다. Cancel acknowledgement만으로는 이전의 unseen fill까지 확인할 수 없고, quantity-only snapshot으로는 그 fill의 경제적 영향을 계산할 수 없기 때문이다. 엔진은 incomplete 또는 conflicting evidence를 거절하며, terminal evidence가 완성될 때까지 portfolio reconciliation과 resume을 차단한다. [terminal cut 타입](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs) · [정산 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## Risk·회계·lifecycle의 일관된 갱신

PaperEngine은 RiskGate, Ledger, lifecycle을 함께 소유한다. Partial fill이나 terminal recovery를 처리할 때는 실패할 수 있는 ledger/progress/risk candidate 검사를 먼저 끝낸 뒤 prepared settlement를 commit한다. 같은 fill evidence를 다시 받으면 결과를 중복 반영하지 않고, 같은 identity에 다른 내용이 오면 conflict로 처리한다. 비용 계산에는 source reference price를 사용하고 configured slippage와 fee를 정확히 한 번 적용한다.

유효한 mark는 action보다 먼저 Risk에 전달한다. 따라서 duplicate receipt를 처리하는 순간에도 loss나 notional breach를 관측할 수 있다. 시간 판단에서는 monotonic time, UTC decision, event/availability/receipt admission을 구분한다. [PaperEngine step와 settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## 모델과 runtime 검증의 범위

OrderLifecycle v3.1의 pinned TLC 기록은 **1 intent** 범위에서 완료된 결과를 제공한다. 2-intent safety search는 중단된 부분 탐색으로 남아 있다. 결과를 해석할 때는 모델의 fairness, 추상화한 price·quantity·clock, reachable cells를 함께 확인해야 한다.

이 모델과 runtime observer는 서로 다른 층위를 검증한다. 현재 moving-mark RiskGate, 실제 partial priced settlement, PaperEngine 전체와 journal restart를 모델에 연결하는 refinement 증거는 아직 없다. 생성된 transition table도 수작성 Rust transition API와 구별된다. [모델 범위와 결과](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## 오프라인 실행 범위

execution에는 signed USD-M demo query/cancel 데이터를 만드는 codec이 포함되어 있다. 이 codec의 역할은 payload와 서명 생성까지이며, account 접근이나 order submit을 수행할 network transport는 없다. PaperEngine은 expired order의 late priced recovery를 unsupported 오류로 거절한다. 수작성 checkpoint 복원은 lifecycle validation까지만 담당하고 full portfolio authority는 복원하지 않는다. [모듈 설명](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs) · [paper errors](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

다음: [오프라인 paper와 재시작](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay).
