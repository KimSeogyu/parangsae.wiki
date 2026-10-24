# 아키텍처와 상태 소유권

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Architecture-English)

crate 분리의 목적은 디렉터리 수가 아니라 **상태를 바꿀 수 있는 주체와 외부 효과를 좁히는 것**이다. 읽기용 값이나 snapshot을 받는 것과 그 상태를 바꿀 권한을 받는 것은 다르다. [workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [설계 방향](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## 책임 지도

| 모듈 | 소유하는 책임 | 경계 밖 |
| --- | --- | --- |
| `core` | 고정소수점 값, 시각, Causal view, 봉과 instrument rules | I/O, 주문 전송 |
| `collector` | 공개 archive 경계, 정규화, materialized coverage, 물리 저장 | signed account·주문 경로 |
| generated Fact crate | complete-row 비교, key grouping, partition trial 결과 | 경로 선택, 파일 권한, 실제 write |
| `signals` | causal feature와 target | 원장·주문 상태 변경 |
| `strategies` | family 정책과 execution feedback 해석 | 실제 체결의 자체 발명 |
| `regime` | permission-layer scaffold | 완성된 classifier |
| `sim` | `Ledger`와 별도 `CarryLedger`의 회계 상태 | 네트워크·거래소 계좌 진실 |
| `risk` | 단일 심볼 `RiskGate`의 승인, reservation, halt epoch | 파일 저장, 네트워크 |
| `execution` | PaperEngine, 수작성 lifecycle, CarryEngine, offline demo codec | exchange transport |
| `backtest` | tape·연구 loop·report·walk-forward, paper journal/CLI | live 주문 |
| `xtask` | 아키텍처 모델의 검증·생성·소스 enforcement | Rust 의미 전체에 대한 증명 |

[README의 구성표](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [현재 정책](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

## 의존성과 실행 흐름

정책이 허용하는 주요 내부 의존 방향은 다음과 같다. 화살표는 왼쪽이 오른쪽을 사용한다는 뜻이지 런타임 처리 순서가 아니다.

```text
collector  → core, generated Fact crate
signals    → core
strategies → core, signals
sim        → core
risk       → core
execution  → core, risk, sim
backtest   → core, signals, strategies, sim, risk, execution
```

`backtest → execution`은 journaled paper replay를 담기 위한 경계다. 모든 전략 backtest가 PaperEngine을 거친다는 뜻은 아니다. CarryEngine은 PaperEngine의 이름만 바꾼 버전이 아니라 별도 paired-account 계약이다. [AllowedDependencies](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla) · [paper replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs)

## 값을 받는 것과 권한을 받는 것

- `Price`, `Qty`, `Amount`, `Ratio`는 의미를 나눈 fixed-point 타입이다. 주로 `10^8` scale을 쓰며 계산은 checked arithmetic을 사용한다. `Price`/`Qty`의 일반 타입이 허용하는 0과 주문 경계에서 요구하는 양수를 혼동하지 않는다.
- `EventTs`, `AvailableTs`, `ReceivedTs`는 같은 UTC 정수를 담더라도 역할이 다르다. `Mono`는 주입된 단조 시계이며 UTC 판단과 구별된다.
- `Causal<T>`의 공개 생성자가 없으므로 신호는 관측의 availability gate를 거친 view를 받는다.
- `ApprovedOrder`는 private 필드이고 `Clone`, `Copy`, `Default`, parser가 없다. 읽기 가능한 `SpentApproval`은 다시 dispatch할 수 있는 토큰이 아니다.
- `PaperSnapshot`, `CarryAccountState`는 관찰용 복사본이다. 엔진에 임의 상태를 되돌려 넣는 mutable authority가 아니다.

[fixed types](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/fixed.rs) · [causal access](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Risk 승인 타입](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [carry snapshot](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/carry.rs)

## 중요한 단일 소유자

| 상태 | 소유자와 변경 경계 |
| --- | --- |
| 단일 포지션 회계 | `sim::Ledger`의 private cash/position/fees/funding, 검증 후 commit |
| paper 위험 권한 | `RiskGate.portfolio`, per-instance 승인과 prepared dispatch/settlement |
| paper 조정 | `PaperEngine`이 gate·ledger·order·receipt history를 함께 소유 |
| carry 자본 풀 | `CarryLedger.account_state`, spot·perp·idle 계정을 분리 |
| carry 조정 | `CarryEngine`의 private 승인·단계·receipt/funding 경계 |
| collector trial | generated fold가 비교·group·종료 결과를 소유; 저장 wrapper가 I/O 담당 |

준비 단계에서 실패 가능한 검사를 끝낸 뒤 commit하는 구조는 중간에 일부 회계 필드만 바뀌는 문제를 줄인다. 이것이 여러 파일의 트랜잭션이나 crash atomicity를 자동으로 제공하지는 않는다. [Ledger](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/sim/src/ledger.rs) · [PreparedSettlement](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/risk/src/gate.rs) · [PaperEngine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [generated fold 한계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 정책의 역할

`ArchitecturePolicy.tla`는 module, dependency, writer, effect, capability, path owner의 유일한 규범 사본이다. TLC는 선언 집합의 well-formedness를, `xtask`는 지원하는 source 규칙을 검사한다. 이는 behavioral refinement 증명이 아니다. compiler의 privacy·ownership과 실제 경계 테스트를 대체하지 않는다.

정책에 `network_order_submit` 이름이 있어도 실제 함수나 transport가 구현된 것은 아니다. 일부 crate의 넓은 effect 허용은 dev dependency와 예제의 영향도 포함한다. 허용 목록과 실제 기능을 분리해서 읽는다. 정책 변경은 `.tla`에서 검토하며 `#[allow]`나 Wiki 문장으로 우회하지 않는다. [정책과 명시적 한계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)

다음: [[데이터와 시점 정합성|Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time]].
