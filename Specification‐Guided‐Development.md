# Specification guided development

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Specification%E2%80%90Guided%E2%80%90Development-English)

parangsae는 허용된 상태 전이를 타입과 API로 표현한다. 상태를 소유한 모듈만 값을 변경하고, 호출자는 의미가 정해진 작은 API를 조합한다. 설계의 목표는 명세가 금지한 조작을 호출 경로에서 제거하는 것이다. 형식 검증과 테스트는 각 구현 경계가 이 목표를 충족하는지 확인한다. [설계 방향](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## 명세를 실행 경계로 연결하기

```text
허용할 상태와 전이 정의
  → 실제 도메인 값과 소유자 결정
  → private 상태와 좁은 API 또는 지원되는 generated API
  → 동적 입력의 admission과 오류 처리
  → 실패 가능한 observer·property·model 검증
```

설계의 출발점은 허용할 상태와 전이, 그리고 각 상태의 소유자다. private 필드와 좁은 API는 호출자가 사용할 수 있는 조작을 제한한다. 지원되는 생성 경로에서는 모델과 source binding이 이 API를 만든다. 가격이나 시각처럼 실행 중에 들어오는 사실은 admission 단계에서 확인한다.

해시와 source receipt는 생성물의 출처를 추적하는 데 사용한다. 실행 권한은 해당 상태의 소유자가 관리한다. 따라서 `Write` report는 저장할 결과를 전달하고, 실제 파일 쓰기는 저장 계층이 수행한다. 직렬화된 snapshot도 관찰 값으로 취급하며 승인은 원래 승인 경로에서 발급한다.

## 구현된 소유권 경계

| 의도 | 현재 구조 | 남는 검증 책임 |
| --- | --- | --- |
| 미래 관측을 직접 읽지 못하게 함 | 공개 생성자 없는 `Causal`, decision에 묶인 window | 원천 availability의 진실성 |
| 회계 상태를 한 곳에서 변경 | private `Ledger`·`CarryLedger`, prepared updates | rounding, 경제식, 모든 호출 경로 |
| 승인 없이 paper dispatch하지 못하게 함 | opaque single-use `ApprovedOrder`, issuing gate·payload·epoch·age binding | 이동 mark, expiry, reconciliation의 동적 검증 |
| 임의 lifecycle setter 제거 | private `OrderProgress`, `transition`, checkpoint 검증 | 수작성 전이 구현과 복원 경계의 정확성 |
| collector row-fold 중복 구현 제거 | generated closed partition fold와 sealed projection | 물리 경로·loaded baseline·write/log 효과 |

[Causal](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk authority](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [lifecycle](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lifecycle.rs) · [Fact pilot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Collector fold의 생성 구조

현재 `spec/sgd`는 v6 partition composition으로 collector의 행 병합을 생성한다. 여러 모델이 서로 다른 책임을 맡고, composition이 이를 하나의 fold로 연결한다.

1. `ManifestWrite.tla`는 key별 추상 payload 계약을 정의한다.
2. `FactWriteEnvelope.tla`와 source binding은 실제 Rust Fact equality 및 complete row의 payload·provenance 복사를 연결한다.
3. `PartitionMergeControl.tla`는 Insert/Same/Clash 관측, close 선택, 단회 consumption을 제어한다.
4. `PartitionFamilies.tla`는 literal key, symbol, timestamp, calendar, dataset metadata를 제공한다.
5. generated fold는 grouping, checked counts, complete conflict pairs, whole-trial refusal과 consuming report를 만든다.

이 fold는 전달된 row의 symbol/day 일치를 확인하고 `Write`, `Noop`, `Refused`로 결과를 반환한다. 결과는 물리 경로에 묶이지 않은 **unbound data**다. 애플리케이션이 경로를 선택하고 Parquet 읽기·쓰기와 conflict log 기록을 담당하므로, 해당 경로에서 baseline을 정당하게 읽었는지도 이 계층의 책임이다. [생성 계약과 보장 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [composition](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/partition.json)

현재 생성 범위는 지원되는 equality-and-copy erasure에 한정된다. 주문 lifecycle은 수작성 코드로 구현되어 있다. arbitrary TLA+, 모든 Cargo target/feature, 저장 원자성, crash recovery는 이 생성 계약의 범위 밖이다.

## 정적 구조와 실행 시 검사

private ownership은 필드 직접 대입, 승인 복제, 불필요한 enum 조합처럼 구조적으로 제거할 수 있는 경로를 막는다. 최신 가격, 승인 만료, 가용 현금, receipt 충돌, source clock, capacity는 실행 입력에 따라 바뀌므로 runtime 검사로 판단한다.

두 방식은 역할을 나누어 사용한다. 타입은 허용된 조작의 형태를 정하고, runtime 검사는 그 조작에 필요한 현재 사실을 확인한다. 모델에 포함되지 않은 storage effect와 source-time 전제는 별도 계약과 관찰 가능한 테스트로 다룬다.

## 변경 절차

1. 필요한 행동이나 실패하는 관찰을 출력 값, error type, 잔여 자본, 유지되는 reservation으로 기술한다.
2. 해당 행동을 허용하는 소유자의 API를 찾는다.
3. 명세와 타입을 함께 수정한다.
4. 생성 경로에서는 모델, binding, generated native code를 함께 검토한다.
5. 정상 대조군과 고장 대조군으로 counterexample의 제거를 확인한다.
6. 실행한 검증과 미실행·skipped 범위를 구분해 기록한다.

`npm --prefix spec/sgd run verify`는 tracked generated output을 보존하는 readonly freshness 검사다. 계약을 변경할 때는 `update`를 별도로 실행하고 생성된 diff를 검토한다. SDK는 정확한 Git revision으로 고정되어 있으며, 인접 checkout은 명시적으로 설정한 경우에만 사용한다. [pilot 작업 절차](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [Agent 규칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## 설계 검토 기준

경계 개선은 호출자가 할 수 있는 조작의 변화로 설명한다. 검토에서는 다음을 확인한다.

- invalid state를 만드는 경로가 API에서 제거되었는가?
- 각 사실을 변경하는 소유자가 하나로 정해져 있는가?
- 재시작이 원래 입력을 통해 권한을 재구성하는가?
- generated API 뒤의 writer와 restoration 경로에도 같은 경계가 적용되는가?
- 고장 대조군에서 검증이 실제로 실패하는가?

검토 결과에는 제거한 잘못된 경로와 여전히 필요한 전제를 함께 남긴다. 다음: [개발 절차와 검증](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification).
