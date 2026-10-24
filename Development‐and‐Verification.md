# 개발 절차와 검증

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English)

완료의 기준은 “컴파일됨”이 아니라 바뀐 경계에 맞는 증거다. 다만 모든 녹색 검사를 전체 시스템 증명이나 전략 승인으로 확대해서는 안 된다. 이 페이지는 저장소의 작업 절차를 설명하며 이 Wiki 작성 중 아래 실행을 수행했다는 뜻이 아니다. [AGENTS 원칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## 먼저 변경 경계를 찾기

1. AGENTS와 해당 source/model을 읽고 `cargo xtask spec inspect`로 소유 상태를 확인한다.
2. 버그라면 외부 observer가 볼 수 있는 값·error·남은 reservation으로 failing case를 만든다.
3. 한 가지 검증 가능한 변화로 나눈다. production code, scenario/model, test가 같은 행동을 가리켜야 한다.
4. 구조로 제거할 수 있는 잘못된 경로는 type·privacy·ownership·generated API로 제거한다.
5. 정책 변경은 정본 `.tla`에서 검토한다. architecture/xtask 변경은 Ops/Release review 대상이다.

테스트를 통과시키기 위해 invariant, domain, case 수나 rejection budget을 줄이지 않는다. clamp로 원인을 숨기지 않는다. 테스트는 호출 순서보다 관찰 가능한 값과 typed error를 확인한다. [개발 규칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## 검증 수단별 의미

| 수단 | 답하는 질문 | 자동으로 답하지 않는 질문 |
| --- | --- | --- |
| Rust type/privacy와 compile-fail | caller가 금지된 생성·변경·복제를 할 수 있는가 | 외부 source가 참인가 |
| unit/Gherkin observer | 구체적 입력의 값·오류·상태가 계약과 맞는가 | 모든 입력·운영 조건을 포괄하는가 |
| proptest | 생성한 domain에서 불변식이 유지되는가 | domain 밖·generator 편향은 없는가 |
| Kani harness | 해당 Rust 함수와 harness 조건의 속성이 유지되는가 | 전체 engine 또는 경제 모델이 옳은가 |
| TLC | 명시한 finite model/config의 safety/liveness가 성립하는가 | 제한하지 않은 실제 시스템과 같은가 |
| generated source/binding check | 지원된 model/source semantics와 생성물이 연결되는가 | arbitrary Rust/TLA+, storage effects가 증명되는가 |
| architecture enforcement | 선언된 owner/dependency/effect 규칙을 위반하는가 | 모든 행동이 명세와 일치하는가 |
| independent arithmetic/replay | 계산과 restart를 별도 기대값과 비교했는가 | market realism·운영 내구성을 입증했는가 |

[검증 규칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [generated 보장 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [lifecycle model 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## 저장소의 기본 명령

다음은 현재 AGENTS가 정한 application-root 명령이다. prerequisite와 대상 변경에 맞는 추가 model/scenario/harness를 먼저 확인한다.

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo xtask spec validate --jar specs/tla/tla2tools.jar
cargo xtask spec generate --check
cargo xtask spec enforce
npm --prefix spec/sgd ci
npm --prefix spec/sgd run verify -- --jar specs/tla/tla2tools.jar
```

generated contract를 의도적으로 바꿀 때만 `npm --prefix spec/sgd run update` 후 readonly verify와 native 검증을 수행한다. verify가 tracked generated output을 자동으로 고쳐주는 것으로 기대하지 않는다. SDK pin/lockfile/model/binding/native diff를 함께 검토한다. [명령 정본](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [pilot prerequisite와 update](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 기준 main의 CI

2026-10-24 확인한 main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`의 [CI run 40084744457](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457):

| job | 관측한 결과 |
| --- | --- |
| changes, fmt, clippy, test, cucumber, spec-arch, gate | success |
| standalone tla, kani | skipped |

현재 workflow는 `ubuntu-latest`를 사용한다. standalone TLC/Kani는 변경 경로에 따라 실행되며 기반 diff를 판단할 수 없으면 fail-safe로 둘 다 실행하도록 정의돼 있다. `spec-arch`는 별도로 architecture 검증과 pinned SDK의 readonly Fact pilot verification을 실행한다. 따라서 “TLC 관련 검증이 전혀 없었다”와 “standalone tla job이 실행되었다”는 모두 부정확할 수 있다. job과 step을 구분한다. [CI 정의](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml)

## 증거 기록을 읽는 법

PR 본문의 local test·independent review 보고와 직접 관측한 exact-head CI 결과를 구분한다. 모델 config, harness, 실행 version이 다른 결과를 현재 코드 전체의 증거로 합치지 않는다. stopped/partial search와 path-skipped job은 pass가 아니다. 모델 deliberate mutant가 실패한 것과 실제 Rust 고장 observer가 실패한 것도 다르다.

이 Wiki는 공개 current source, 관련 PR/issue, exact-head CI를 읽어 검토했다. 문서의 source path·내부 navigation·스냅샷을 점검했지만 Rust/TLC/Kani 재실행, 시장 전략 실험, private market data 또는 holdout 열람을 하지 않았다. 재현하지 않은 PR 검증 기록은 그 기록의 범위로만 인용한다.

## 변경 승인 경계

live-trading gate나 order-submit capability, API secrets, mainnet order, required CI/branch protection, force-push, stored market data 삭제는 AGENTS가 별도 인간 승인을 요구한다. 문서 작성이나 녹색 CI가 이 승인을 대신하지 않는다. `python-legacy`는 reference only이며 실행·포팅하지 않는다. [승인과 legacy 제한](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

다음: [[현재 한계와 다음 경계|Limits%E2%80%90and%E2%80%90Roadmap]].
