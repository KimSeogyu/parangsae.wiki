# parangsae 기술 문서

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Home-English)

parangsae는 Binance USD-M BTCUSDT에서 출발한 Rust 시스템 트레이딩 연구·실행 프로토타입이다. 목표 시간대는 1분~4시간 봉과 수십 분~수일 보유다. 이 Wiki는 현재 코드의 데이터 흐름, 상태 소유권, 연구 회계, 오프라인 실행과 검증 한계를 설명한다. **실거래는 구현되지 않았으며, 전략 수익성이나 운영 준비 완료를 뜻하지 않는다.** [프로젝트 개요](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md)

## 현재 구현을 먼저 구분하기

| 영역 | 현재 구현 | 이 구현이 뜻하지 않는 것 |
| --- | --- | --- |
| 데이터 | 공개 Vision archive 수집·검증·Parquet 저장, generated partition fold | 과거 최초 공개 시각의 입증, 완전한 실시간 수집기 |
| 연구 | causal signals, strategy families, fixed-point backtest와 walk-forward | family 코드가 있다는 이유만으로 연구 실행·채택 허용 |
| 단일 심볼 paper | 실제 RiskGate 승인, PaperEngine 부분 체결·회계·reconciliation | 거래소 paper account 또는 live 연결 |
| paper restart | bounded single-writer 입력 journal과 같은 protocol의 재구성 | 다중 writer, 전원 손실 보장, protocol migration |
| paired carry | 별도 CarryLedger와 합성 입력 기반 CarryEngine | C1 전략 실행, 역사적 margin·청산의 인증 |
| 명세 생성 | collector의 closed partition data fold | 전체 주문 lifecycle 또는 물리 저장 권한의 생성·증명 |

이전의 reject-only paper stub은 현재 상태가 아니다. Risk-approved offline paper와 journal replay가 구현되었다. 반면 주문 lifecycle은 여전히 수작성 코드다. [paper engine](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/paper.rs) · [replay](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/offline_replay/mod.rs) · [collector 생성 경계](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 읽는 순서

| 문서 | 답하는 질문 |
| --- | --- |
| [[Specification guided development|Specification%E2%80%90Guided%E2%80%90Development]] | 잘못된 조작을 API에서 어떻게 제거하는가 |
| [[아키텍처와 상태 소유권|Architecture]] | 어느 모듈이 무엇을 소유하는가 |
| [[데이터와 시점 정합성|Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time]] | 어떤 사실을 언제 사용할 수 있는가 |
| [[신호와 전략 인터페이스|Signals%E2%80%90and%E2%80%90Strategies]] | feature와 주문 의도, 실제 체결을 어떻게 나누는가 |
| [[백테스트와 회계|Backtesting%E2%80%90and%E2%80%90Accounting]] | 비용·funding·의사결정 자금·종료 순서는 무엇인가 |
| [[Risk와 주문 lifecycle|Execution%E2%80%90Lifecycle]] | 승인·Unknown·halt를 어떻게 묶는가 |
| [[오프라인 paper와 재시작|Paper%E2%80%90Replay]] | 입력을 기록하고 실제 권한을 어떻게 다시 만드는가 |
| [[Carry 회계와 lifecycle|Carry%E2%80%90Accounting%E2%80%90and%E2%80%90Lifecycle]] | 두 leg와 한 자본 풀을 어떻게 연결하는가 |
| [[개발 절차와 검증|Development%E2%80%90and%E2%80%90Verification]] | 변경을 어떤 근거로 수용하는가 |
| [[현재 한계와 다음 경계|Limits%E2%80%90and%E2%80%90Roadmap]] | 구현·증거·미지원 범위를 어떻게 구별하는가 |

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

세 경로는 목적과 신뢰 전제가 다르다. backtest 성과, scripted paper 성공, carry 합성 테스트를 서로 대체 증거로 쓰지 않는다. `regime`은 classifier 없는 scaffold다. [workspace](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/Cargo.toml) · [실행 계층](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/execution/src/lib.rs)

## 문서 기준과 정본

대상은 공개 저장소 `KimSeogyu/parangsae`, repository ID `1431216477`이다. 설명은 2026-10-24 UTC에 확인한 main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`에 고정했다. 소스 링크도 이 스냅샷을 가리킨다. 열린 issue와 CI 상태는 확인 시점의 기록이다.

Wiki는 설명서다. 작업 규칙은 [AGENTS.md](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md), 아키텍처 정책은 [ArchitecturePolicy.tla](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/arch/ArchitecturePolicy.tla), 현재 동작은 해당 Rust 구현과 시나리오가 정본이다. 연구별 frozen 계약은 Wiki로 수정하지 않는다. 충돌할 때는 오래된 문서를 최신 구현으로 오인하지 말고 계약 버전과 적용 경로부터 확인한다.

현재 main의 [CI](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457)는 성공했지만 standalone `tla`와 `kani`는 path-skipped였다. 이 문서 작업은 소스와 원격 상태를 읽고 대조했으며 전략 실행·시장/holdout 데이터 열람·Rust/TLC/Kani 재실행을 하지 않았다.

## 용어

이 Wiki는 다음 기술 용어를 같은 뜻으로 사용한다. API 이름과 코드 표기는 원본을 유지한다.

| 용어 | 뜻 |
| --- | --- |
| authority | 소유자가 관리하는 실행 권한. 데이터만으로는 이 권한을 얻지 못한다. |
| admission | 입력이 정해진 규칙을 통과하여 사용 가능해지는 경계 판단. |
| canonical payload | equality 비교에 사용하는 정규화된 경제 값. |
| causal view | 선언된 availability가 decision보다 늦지 않은 데이터의 읽기 전용 view. |
| complete cut | 필요한 priced fill을 모두 포함하는 terminal evidence. |
| fold | 제어된 상태를 유지하면서 여러 행을 결합하는 연산. |
| halt epoch | halt 이후 이전 승인을 무효화하는 version. |
| ledger | 회계 잔액과 변경을 소유하는 모듈. |
| provenance | 사실의 source와 clock을 식별하는 정보. |
| reservation | 끝나지 않은 주문을 위해 유지하는 exposure 또는 capital. |
| snapshot | 상태의 관찰용 복사본. 변경 권한이 아니다. |
| commit | 준비한 전체 상태 변경을 적용하는 기술 동사. |
| dispatch | 유효한 권한을 사용하여 주문을 offline 실행에 전달하는 기술 동사. |
| reconcile | 현재 상태를 수용하기 전에 필요한 증거를 대조하는 기술 동사. |

## 문체와 검토 범위

영어 문서는 ASD-STE100 Issue 9를 문체 기준으로 삼는다. 짧은 문장, 능동형, 일관된 기술 용어를 적용했다. 한국어 문서는 같은 뜻을 짧고 명확하게 전달한다. STE는 영어 규칙이며 한국어 준수를 주장하지 않는다. [공식 FAQ](https://www.asd-ste100.org/STE_faq.html)

검토는 문장 길이, 능동형, 기술 용어의 일관성을 다뤘다. 전체 사전의 단어·의미·품사를 모두 검증하지는 않았다. 인증이나 완전한 준수를 주장하지 않는다. 자동 길이 검사는 기술 의미와 전체 표준 검토를 대신하지 않는다. [공식 도구 안내](https://asd-ste100.org/STEsoftware.html)


## 실제 모델 그림

[Pele로 생성한 모델 그림](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations)을 확인하세요. 그림은 저장된 모델을 표시하며, 새로운 검증 결과가 아닙니다.
