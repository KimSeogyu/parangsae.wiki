# Risk와 주문 lifecycle

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle-English)

현재 단일 심볼 paper 경로는 실제 `RiskGate`와 `PaperEngine`을 연결한다. 주문 요청은 데이터이고 승인 토큰은 권한이다. 주문 상태가 바뀌었다는 사실과 경제적 fill이 모두 회계에 반영되었다는 사실도 구분한다. 네트워크 주문 client는 없다. [실행 계층](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## RiskGate가 소유하는 것

RiskGate는 BTCUSDT 단일 심볼의 position, conservative reservation, halt epoch, 초기 equity 기준의 session loss anchor와 retained receipt identity를 소유한다. `Limits`에는 order/position/notional/loss/approval-age/mark-age/capacity를 명시한다. 임의 일자 rollover나 자동 reset은 없다.

`ApprovedOrder`는 issuing gate, full request와 intent/attempt, ticket, halt epoch, issued time에 묶인다. 공개 생성·복제·역직렬화 경로가 없다. dispatch 때도 현재 causal valuation과 instrument rules를 재검사하고 권한을 소비한다. 반대 방향의 두 reservation을 서로 상계해 exposure를 숨기지 않는다. 거절된 ID의 binding도 유지한다. [권한과 gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [limits와 request](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/types.rs)

이것은 모든 위험을 제거하는 시스템이 아니다. 가격·equity·receipt가 바뀌므로 동적 검사는 남는다. moving-mark breach 뒤에도 새 strictly reducing protective order가 알려진 exposure를 줄일 수 있지만 halt latch가 자동 해제되지는 않는다. portfolio reconciliation과 explicit resume epoch는 서로 다른 단계다. [Risk 구현 PR #15](https://github.com/KimSeogyu/parangsae/pull/15)

## 수작성 lifecycle

`OrderProgress`의 상태·누적 수량·attempt·sent/acked·fill IDs는 private다. public setter와 Default가 없고 `transition`이 기존 상태로부터 다음 상태를 계산한다. checkpoint 복원도 validation을 거친다. 다음 아홉 상태가 있다.

```text
PendingNew, Acked, PartiallyFilled, Filled,
PendingCancel, Canceled, Rejected, Expired, Unknown
```

정상 경로를 단순화하면 `PendingNew → Acked → PartiallyFilled → Filled`다. cancel/timeout/recovery 경로는 분기하며 이 줄이 전체 전이표는 아니다. overfill, 잘못된 attempt, ack 없는 Acked 같은 입력을 clamp해 정상화하지 않는다. fill-ID buffer에는 cap이 있고 더 많은 증거를 조용히 evict하지 않는다. [lifecycle 코드](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs)

## Unknown은 flat이나 order 없음이 아니다

Unknown은 주문이 실제로 어떤 상태인지 충분히 확인하지 못했다는 뜻이다. reservation과 exposure를 보수적으로 유지하고 새 위험 권한을 제한해야 한다.

현재 PaperEngine의 공통 전이 경계는 계산된 다음 lifecycle이 Unknown이면 **그 상태를 공개하기 전에 `Settlement::Unknown`을 RiskGate에 commit**한다. Timeout뿐 아니라 ack/fill 없이 cancel이 거절된 경우도 같은 규칙을 사용한다. “lifecycle은 Unknown인데 Risk는 Known”인 과거 구멍은 [PR #20](https://github.com/KimSeogyu/parangsae/pull/20)에서 수정되었다. [공통 change 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

cancel acknowledgement 하나만으로 prior unseen fill이 없다고 결론내리지 않는다. 회계 정산은 quantity-only snapshot이 아니라 가격·receipt를 가진 complete terminal cut을 요구한다. incomplete 또는 conflicting evidence는 거절하며, 완료되지 않은 terminal evidence가 있으면 portfolio reconciliation/resume이 막힌다. [terminal cut 타입](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper_event.rs) · [정산 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## 세 상태를 함께 commit하기

PaperEngine은 RiskGate·Ledger·lifecycle을 함께 소유한다. partial fill이나 terminal recovery에서 실패 가능한 ledger/progress/risk candidate를 먼저 검증하고 prepared settlement를 commit한다. 같은 fill evidence는 idempotent하며 달라진 동일 identity는 conflict다. 비용은 source reference price에서 configured slippage/fee를 정확히 한 번 적용한다.

각 유효 mark는 action 처리 전에 Risk에 관측시킨다. duplicate receipt라는 이유로 그 시점의 loss/notional breach가 숨겨지지 않는다. monotonic time과 UTC decision, event/availability/receipt admission을 분리한다. [PaperEngine step와 settlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

## 모델 증거와 runtime 증거

OrderLifecycle v3.1 기록의 pinned TLC는 **1 intent** 범위에서 완료되었다. 2-intent safety search는 중단된 부분 탐색이므로 완료 증명이 아니다. 모델의 fairness, abstract price/quantity/clock, reachable cells의 범위를 읽어야 한다.

그 모델이 현재 moving-mark RiskGate, 실제 partial priced settlement, PaperEngine 전체와 journal restart를 정제했다는 증거는 없다. transition table이 생성되었다고 Rust transition API 자체가 생성된 것도 아니다. 모델 변이와 runtime observer는 서로 다른 증거다. [모델 범위와 결과](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## offline demo codec와 남은 경계

execution에는 signed USD-M demo query/cancel 데이터를 만드는 codec도 있지만 transport는 없다. payload·서명 생성과 실제 account 접근·order submit을 같은 기능으로 설명하지 않는다. paper의 expired late priced recovery는 명시적으로 unsupported이며 안전하게 거절한다. 수작성 checkpoint 경로는 lifecycle validation이지 full portfolio authority restore가 아니다. [모듈 설명](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs) · [paper errors](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs)

다음: [[오프라인 paper와 재시작|Paper%E2%80%90Replay]].
