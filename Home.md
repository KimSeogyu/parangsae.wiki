# parangsae 기술 문서

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Home-English)

parangsae는 시장 데이터를 수집하고, 전략을 연구하며, 주문과 회계의 상태 전이를 오프라인에서 재현하는 Rust 프로젝트다. Binance USD-M BTCUSDT를 출발점으로 삼아 1분부터 4시간까지의 봉과 수십 분부터 수일까지의 보유 기간을 다룬다. [프로젝트 개요](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

시스템은 데이터 수집, 연구 백테스트, 합성 paper 실행으로 나뉜다. collector는 공개 archive를 정규화하고, 백테스트는 의사결정 시점에 사용할 수 있는 데이터로 전략을 평가한다. paper 실행 계층은 위험 승인과 체결 증거를 바탕으로 주문 상태와 장부를 함께 갱신한다. 이 Wiki는 각 경로의 구조와 동작, 그리고 경로 사이의 데이터·권한 경계를 설명한다.

## 주요 구성

| 영역 | 주요 동작 |
| --- | --- |
| 데이터 | 공개 Vision archive를 수집·검증하고, generated partition fold의 결과를 Parquet로 저장한다. |
| 연구 | causal signal과 strategy family를 fixed-point 백테스트 및 walk-forward 도구로 평가한다. |
| 단일 심볼 paper | `RiskGate` 승인에 따라 `PaperEngine`이 부분 체결, 회계, reconciliation을 처리한다. |
| paper 재시작 | bounded single-writer 입력 journal을 다시 읽어 같은 protocol의 엔진 상태를 재구성한다. |
| paired carry | 합성 입력을 받는 `CarryEngine`이 별도 `CarryLedger`로 두 leg와 한 자본 풀을 관리한다. |
| 명세 기반 생성 | collector의 closed partition data fold를 생성하여 행 비교·그룹화·종료 결과를 처리한다. |

현재 실행 환경은 합성 입력을 사용하는 오프라인 환경이다. 세부 지원 범위와 개발 과제는 [현재 한계와 다음 경계](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap)에 정리했다. [paper engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [collector 생성 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 읽는 순서

| 문서 | 답하는 질문 |
| --- | --- |
| [Specification guided development](https://github.com/KimSeogyu/parangsae/wiki/Specification%E2%80%90Guided%E2%80%90Development) | 잘못된 조작을 API에서 어떻게 제거하는가 |
| [아키텍처와 상태 소유권](https://github.com/KimSeogyu/parangsae/wiki/Architecture) | 어느 모듈이 무엇을 소유하는가 |
| [데이터와 시점 정합성](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time) | 어떤 사실을 언제 사용할 수 있는가 |
| [신호와 전략 인터페이스](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies) | feature와 주문 의도, 실제 체결을 어떻게 나누는가 |
| [백테스트와 회계](https://github.com/KimSeogyu/parangsae/wiki/Backtesting%E2%80%90and%E2%80%90Accounting) | 비용·funding·의사결정 자금·종료 순서는 무엇인가 |
| [Risk와 주문 lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Execution%E2%80%90Lifecycle) | 승인·Unknown·halt를 어떻게 묶는가 |
| [오프라인 paper와 재시작](https://github.com/KimSeogyu/parangsae/wiki/Paper%E2%80%90Replay) | 입력을 기록하고 실제 권한을 어떻게 다시 만드는가 |
| [Carry 회계와 lifecycle](https://github.com/KimSeogyu/parangsae/wiki/Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle) | 두 leg와 한 자본 풀을 어떻게 연결하는가 |
| [개발 절차와 검증](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification) | 변경을 어떤 근거로 수용하는가 |
| [현재 한계와 다음 경계](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap) | 구현·증거·미지원 범위를 어떻게 구별하는가 |

모델의 상태와 전이를 함께 보려면 [Pele 모델 그림](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations)을 참고한다.

## 세 가지 실행 경로

```text
공개 archive → collector → generated partition fold → application Parquet I/O
                                   ↓
admitted tape → signals / strategies → backtest::run_targets → sim::Ledger → 연구 보고서

합성 PaperCommand → OfflineReplay journal → PaperEngine
                                           ├─ RiskGate 승인과 reservation
                                           ├─ 수작성 lifecycle
                                           └─ sim::Ledger

합성 CarryCommand → CarryEngine → 별도 CarryLedger
                       └─ spot / perpetual 단계와 완전한 receipt cut
```

연구 경로는 tape에서 신호와 전략 의도를 만들고, 체결·비용을 장부에 반영해 보고서를 계산한다. paper 경로는 입력 journal과 위험 승인을 중심으로 주문의 진행 상태를 재현한다. carry 경로는 spot과 perpetual의 단계별 실행을 하나의 자본 풀에 연결한다. 각 경로의 결과는 해당 입력과 실행 계약을 기준으로 해석한다. [workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [실행 계층](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## 소스와 문서 기준

이 문서는 공개 저장소 `KimSeogyu/parangsae`의 main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`을 기준으로 한다. 확인 날짜는 2026-10-24 UTC이며 repository ID는 `1431216477`이다. 소스 링크는 이 스냅샷을 가리킨다.

작업 규칙은 [AGENTS.md](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md), 아키텍처 정책은 [ArchitecturePolicy.tla](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla)에 정의되어 있다. 현재 동작은 Rust 구현과 시나리오에서 확인할 수 있다. 연구 결과를 읽을 때는 해당 연구의 frozen 계약 버전과 실행 경로를 함께 확인한다.

## 용어

아래 용어는 문서 전체에서 같은 뜻으로 사용한다. API 이름과 코드 표기는 소스와 같다.

| 용어 | 뜻 |
| --- | --- |
| authority | 해당 상태의 소유자가 발급하고 관리하는 실행 권한. |
| admission | 입력이 정해진 규칙을 통과하여 사용 가능해지는 경계 판단. |
| canonical payload | equality 비교에 사용하는 정규화된 경제 값. |
| causal view | 선언된 availability가 decision보다 늦지 않은 데이터의 읽기 전용 view. |
| complete cut | 필요한 priced fill을 모두 포함하는 terminal evidence. |
| fold | 제어된 상태를 유지하면서 여러 행을 결합하는 연산. |
| halt epoch | halt 이후 이전 승인을 무효화하는 version. |
| ledger | 회계 잔액과 변경을 소유하는 모듈. |
| provenance | 사실의 source와 clock을 식별하는 정보. |
| reservation | 끝나지 않은 주문을 위해 유지하는 exposure 또는 capital. |
| snapshot | 외부에서 상태를 관찰할 때 사용하는 복사본. |
| commit | 준비한 전체 상태 변경을 적용하는 동작. |
| dispatch | 유효한 권한을 사용하여 주문을 offline 실행에 전달하는 동작. |
| reconcile | 현재 상태를 수용하기 전에 필요한 증거를 대조하는 동작. |
