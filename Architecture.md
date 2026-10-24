# 아키텍처와 상태 소유권

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Architecture-English)

parangsae의 crate는 데이터 계산, 상태 변경, 외부 효과를 분리한다. 각 상태에는 이를 변경하는 소유자가 있고, 다른 모듈은 읽기용 값이나 제한된 API를 통해 그 상태를 사용한다. 이 구분은 회계와 승인 정보를 여러 곳에서 임의로 수정하는 경로를 줄인다. [workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [설계 방향](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## 책임 지도

| 모듈 | 소유하는 책임 | 별도로 다루는 책임 |
| --- | --- | --- |
| `core` | 고정소수점 값, 시각, Causal view, 봉과 instrument rules | I/O, 주문 전송 |
| `collector` | 공개 archive 경계, 정규화, materialized coverage, 물리 저장 | signed account·주문 경로 |
| generated Fact crate | complete-row 비교, key grouping, partition trial 결과 | 경로 선택, 파일 권한, 실제 write |
| `signals` | causal feature와 target | 원장·주문 상태 변경 |
| `strategies` | family 정책과 execution feedback 해석 | 실제 체결은 execution이 관리 |
| `regime` | permission-layer scaffold | 완성된 classifier |
| `sim` | `Ledger`와 별도 `CarryLedger`의 회계 상태 | 네트워크·거래소가 제공하는 계좌 상태 |
| `risk` | 단일 심볼 `RiskGate`의 승인, reservation, halt epoch | 파일 저장, 네트워크 |
| `execution` | PaperEngine, 수작성 lifecycle, CarryEngine, offline demo codec | exchange transport |
| `backtest` | tape·연구 loop·report·walk-forward, paper journal/CLI | live 주문 |
| `xtask` | 아키텍처 모델의 검증·생성·소스 enforcement | Rust 의미 전체에 대한 증명 |

[README의 구성표](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [현재 정책](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

## 의존성과 실행 흐름

아래 화살표는 왼쪽 모듈이 오른쪽 모듈을 사용한다는 뜻이다. 런타임 처리 순서와는 구별되는, 정책상 허용된 주요 내부 의존성이다.

```text
collector  → core, generated Fact crate
signals    → core
strategies → core, signals
sim        → core
risk       → core
execution  → core, risk, sim
backtest   → core, signals, strategies, sim, risk, execution
```

`backtest → execution`은 journaled paper replay를 지원한다. 연구 백테스트는 자체 loop와 `sim::Ledger`를 사용하므로, 모든 연구 실행이 `PaperEngine`을 통과하는 구조는 아니다. 실행 계층 안에서도 `PaperEngine`은 단일 심볼을, `CarryEngine`은 별도의 paired-account 계약을 담당한다. [AllowedDependencies](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla) · [paper replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## 값과 실행 권한

`Price`, `Qty`, `Amount`, `Ratio`는 각기 다른 의미를 담는 fixed-point 타입이다. 주로 `10^8` scale과 checked arithmetic을 사용한다. 일반 `Price`·`Qty` 타입에서 허용하는 0은 주문 경계에서 요구하는 양수 조건과 구분한다.

시각도 용도에 따라 나뉜다. `EventTs`, `AvailableTs`, `ReceivedTs`는 같은 UTC 정수를 담더라도 각각 사건 발생, 사용 가능, 수신 시각을 나타낸다. 주입된 단조 시계 `Mono`는 UTC 기반 판단과 별도로 사용한다. 신호가 받는 `Causal<T>`는 공개 생성자를 두지 않으며, 관측의 availability gate를 거친 view만 제공한다.

실행 권한은 값보다 좁은 인터페이스를 갖는다. `ApprovedOrder`는 private 필드를 사용하고 `Clone`, `Copy`, `Default`, parser를 제공하지 않아 승인 발급과 소비 경로를 제한한다. 소비 후의 `SpentApproval`은 읽기용 증거로 남는다. `PaperSnapshot`과 `CarryAccountState` 역시 상태 관찰용 복사본이며, 임의의 엔진 상태를 복원하는 권한으로 사용할 수 없다. [fixed types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/fixed.rs) · [causal access](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk 승인 타입](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [carry snapshot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## 상태별 단일 소유자

| 상태 | 소유자와 변경 경계 |
| --- | --- |
| 단일 포지션 회계 | `sim::Ledger`의 private cash/position/fees/funding, 검증 후 commit |
| paper 위험 권한 | `RiskGate.portfolio`, per-instance 승인과 prepared dispatch/settlement |
| paper 조정 | `PaperEngine`이 gate·ledger·order·receipt history를 함께 소유 |
| carry 자본 풀 | `CarryLedger.account_state`, spot·perp·idle 계정을 분리 |
| carry 조정 | `CarryEngine`의 private 승인·단계·receipt/funding 경계 |
| collector trial | generated fold가 비교·group·종료 결과를 소유; 저장 wrapper가 I/O 담당 |

상태 변경은 준비와 commit 단계로 나눈다. 준비 단계에서 실패 가능한 검사를 끝내고, 검증된 변경을 함께 적용하여 회계 필드 일부만 갱신되는 문제를 줄인다. 이 규칙의 적용 단위는 해당 메모리 상태다. 여러 파일의 트랜잭션과 crash atomicity는 별도의 저장 계약에서 다룬다. [Ledger](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [PreparedSettlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [PaperEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [generated fold 한계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 아키텍처 정책의 적용

`ArchitecturePolicy.tla`는 module, dependency, writer, effect, capability, path owner를 정의하는 정본이다. TLC는 선언 집합의 well-formedness를 확인하고, `xtask`는 지원하는 source 규칙을 적용한다. compiler의 privacy·ownership과 실제 경계 테스트가 이 구조 검사를 보완한다. 동작 전체의 behavioral refinement는 별도의 검증 과제다.

정책의 허용 목록은 구현 목록과 구분해서 읽는다. 예를 들어 `network_order_submit`은 정책에 선언된 capability 이름이며, 현재 실제 주문 함수나 transport는 구현되어 있지 않다. 일부 넓은 effect 허용에는 dev dependency와 예제의 요구도 포함된다. 정책을 변경할 때는 `.tla`를 수정해 검토하고, `#[allow]`나 Wiki 문장으로 정책을 우회하지 않는다. [정책과 명시적 한계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

다음: [데이터와 시점 정합성](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time).
