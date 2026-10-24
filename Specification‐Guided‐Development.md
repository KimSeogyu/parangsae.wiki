# Specification guided development

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Specification%E2%80%90Guided%E2%80%90Development-English)

이 프로젝트의 방향은 검증 문서와 checker를 끝없이 늘리는 것이 아니다. **명세가 허용하지 않는 조작을 일반 호출자가 표현하거나 실행할 수 없도록 타입과 상태 소유권을 설계하는 것**이다. Agent는 내부 상태를 자유롭게 고치는 대신 작은 의미 단위의 API를 조합한다. 형식 검증과 테스트는 그 경계의 강도를 확인한다. [설계 방향](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## 정본에서 실행 경계까지

```text
허용할 상태와 전이 정의
  → 실제 도메인 값과 소유자 결정
  → private 상태와 좁은 API 또는 지원되는 generated API
  → 동적 입력의 admission과 오류 처리
  → 실패 가능한 observer·property·model 검증
```

해시와 source receipt는 어떤 소스와 도구로 만들었는지 연결한다. 그것 자체가 주문 권한이나 회계 정확성을 만들지는 않는다. 관찰용 `Write` report를 물리 writer 권한으로, 직렬화된 snapshot을 승인 토큰으로 취급하지 않는 것이 중요한 구조적 구분이다.

## 이미 구현된 경계

| 의도 | 현재 구조 | 남는 검증 책임 |
| --- | --- | --- |
| 미래 관측을 직접 읽지 못하게 함 | 공개 생성자 없는 `Causal`, decision에 묶인 window | 원천 availability의 진실성 |
| 회계 상태를 한 곳에서 변경 | private `Ledger`·`CarryLedger`, prepared updates | rounding, 경제식, 모든 호출 경로 |
| 승인 없이 paper dispatch하지 못하게 함 | opaque single-use `ApprovedOrder`, issuing gate·payload·epoch·age binding | 이동 mark, expiry, reconciliation의 동적 검증 |
| 임의 lifecycle setter 제거 | private `OrderProgress`, `transition`, checkpoint 검증 | 수작성 전이 구현과 복원 경계의 정확성 |
| collector row-fold 중복 구현 제거 | generated closed partition fold와 sealed projection | 물리 경로·loaded baseline·write/log 효과 |

[Causal](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk authority](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [lifecycle](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs) · [Fact pilot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 현재 생성되는 것은 collector fold다

현재 `spec/sgd`는 지원되는 v6 partition composition을 사용한다.

1. `ManifestWrite.tla`는 추상 per-key payload 계약을 둔다.
2. `FactWriteEnvelope.tla`와 source binding은 실제 Rust Fact equality, complete row, payload/provenance 복사를 연결한다.
3. `PartitionMergeControl.tla`는 Insert/Same/Clash 관측, close 선택, 한 번의 consumption을 다룬다.
4. `PartitionFamilies.tla`는 literal key, symbol, timestamp, calendar, dataset metadata를 제공한다.
5. generated fold는 grouping, checked counts, complete conflict pairs, whole-trial refusal과 consuming report를 만든다.

애플리케이션은 여전히 물리 경로를 선택하고 Parquet를 읽고 쓰며 conflict log를 남긴다. `Write`, `Noop`, `Refused`는 **unbound data**이며 저장 권한이 아니다. supplied rows의 symbol/day 일치는 검사하지만 그 row가 해당 경로에서 정당하게 읽혔는지 인증하지 않는다. [생성 계약과 보장 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [composition](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/partition.json)

즉 “TLA+에서 전체 시스템을 생성한다”는 설명은 틀리다. 현재 주문 lifecycle은 수작성이다. collector의 supported equality-and-copy erasure는 arbitrary TLA+, 모든 Cargo target/feature, storage atomicity, crash recovery 증명이 아니다.

## 정적으로 없앨 것과 실행 시 거절할 것

정적 경계는 private 필드 대입, 승인 복제, 잘못된 enum 조합처럼 표현 자체가 불필요한 경로를 막는다. 반면 최신 가격, 승인 만료, 가용 현금, receipt 충돌, source clock, capacity는 실행 입력에 따라 달라지므로 runtime 검사가 필요하다.

검사를 없앤다는 이유로 동적 사실을 타입만으로 참이라고 선언하지 않는다. 반대로 이미 private ownership이 없앤 경로를 외부 해시·assertion만으로 흉내 내지도 않는다. 모델에 없는 storage effect나 source-time 전제는 별도 계약과 관찰 가능한 테스트로 남겨 둔다.

## 변경 절차

1. 실패하는 관찰 또는 필요한 새 행동을 먼저 적는다. 출력 값·error type·잔여 자본·유지되는 reservation으로 설명한다.
2. 어느 소유자의 API가 잘못된 행동을 허용했는지 찾는다.
3. 명세와 타입을 함께 고친다. 생성 경로라면 모델·binding·generated native code를 함께 검토한다.
4. 정상 대조군과 고장 대조군을 남긴다. 진짜 counterexample이 사라졌는지 확인한다.
5. 실행한 검증과 미실행·skipped 범위를 따로 기록한다.

`spec/sgd`의 `npm --prefix spec/sgd run verify`는 readonly freshness 검사이며 tracked generated output을 다시 쓰지 않는다. 의도한 계약 변경 때만 `update`를 별도로 실행하고 diff를 검토한다. SDK는 정확한 Git revision으로 pin되어 있으며 인접 checkout을 암묵적으로 사용하지 않는다. [pilot 작업 절차](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Agent 규칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## 경계가 좋아졌는지 묻는 질문

- invalid state를 거절할 checker만 생겼는가, 아니면 호출자가 만들 수 없게 되었는가?
- 같은 사실을 두 owner가 따로 수정하는가?
- 재시작이 원래 입력으로 권한을 재구성하는가, snapshot을 믿고 권한을 복구하는가?
- generated API 뒤에 unchecked writer 또는 restoration 경로가 남아 있는가?
- 검증이 깨진 구현에서도 실제로 실패하는가?

이 질문의 답은 “전체 시스템이 증명되었다”가 아니라 어떤 잘못된 경로가 제거되었고 어떤 전제가 남았는지여야 한다. 다음: [[개발 절차와 검증|Development%E2%80%90and%E2%80%90Verification]].
