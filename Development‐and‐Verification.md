# 개발 절차와 검증

**한국어** · [English](https://github.com/KimSeogyu/parangsae/wiki/Development%E2%80%90and%E2%80%90Verification-English)

개발 절차는 변경할 상태의 소유자를 찾고, 그 경계에서 기대하는 동작을 명확히 한 뒤, 실제 관찰로 확인하는 순서로 진행한다. 타입과 private ownership은 잘못된 조작 경로를 줄이고, 테스트와 모델 검증은 남은 동작을 각자의 범위에서 확인한다. 완료 판단에는 컴파일 결과와 함께 변경한 경계에 맞는 증거가 필요하다. [AGENTS 원칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## 변경 경계에서 시작하기

1. AGENTS와 관련 source/model을 읽는다. `cargo xtask spec inspect`로 상태 소유 관계를 확인한다.
2. 버그는 외부 observer가 확인할 수 있는 값, typed error, 남은 reservation을 기준으로 재현한다.
3. 작업을 한 가지 검증 가능한 행동 변화로 나눈다. Production code, scenario/model, test가 같은 행동을 설명하도록 맞춘다.
4. 타입, privacy, ownership, generated API로 제거할 수 있는 잘못된 경로는 그 경계에서 없앤다.
5. 정책은 정본 `.tla`에서 변경한다. Architecture와 xtask 변경은 Ops/Release review를 거친다.

좋은 회귀 테스트는 호출 순서를 그대로 옮기기보다 결과 값과 typed error를 관찰한다. 실패를 해결할 때는 invariant, domain, case 수, rejection budget을 유지한 채 원인을 고친다. 이를 줄이거나 clamp로 증상을 가리면 검사가 설명해야 할 동작도 함께 사라진다. [개발 규칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

## 검증 수단을 조합하는 방법

검증 수단마다 관찰하는 대상과 전제가 다르다. 구조적 제약, 구체적 실행, 생성한 입력, 유한 모델을 함께 사용하면 서로 다른 종류의 오류를 찾을 수 있다.

| 수단 | 확인하는 내용 | 함께 고려할 범위 |
| --- | --- | --- |
| Rust type/privacy와 compile-fail | caller의 금지된 생성·변경·복제 경로 | 외부 source의 진실성은 별도 확인 |
| unit/Gherkin observer | 구체적 입력의 값·오류·상태와 계약의 일치 | 선택한 case 밖의 입력과 운영 조건 |
| proptest | 생성한 domain에서의 불변식 | domain 밖의 입력과 generator 편향 |
| Kani harness | 해당 Rust 함수와 harness 조건에서의 속성 | 전체 engine 및 경제 모델과의 차이 |
| TLC | 명시한 finite model/config의 safety/liveness | 실제 시스템을 모델에 연결하는 근거 |
| generated source/binding check | 지원된 model/source semantics와 생성물의 연결 | arbitrary Rust/TLA+와 storage effects는 별도 계약 |
| architecture enforcement | 선언된 owner/dependency/effect 규칙의 위반 | 개별 동작과 명세의 일치 여부 |
| independent arithmetic/replay | 계산·restart와 독립적으로 구한 기대값의 일치 | market realism과 운영 내구성 |

각 결과는 이 범위 안에서 읽어야 한다. 여러 검사가 성공해도 전체 시스템 증명이나 전략 실행 승인으로 자동 확장되지는 않는다. [검증 규칙](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [generated 보장 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md) · [lifecycle model 범위](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/specs/tla/execution/README.md)

## 기본 명령과 generated contract 변경

AGENTS는 application root에서 다음 명령을 사용하도록 정한다. 실행 전 prerequisite를 확인하고, 변경 대상에 필요한 model, scenario, harness 검증을 추가한다.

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

Generated contract를 의도적으로 바꿀 때는 `npm --prefix spec/sgd run update`로 생성물을 갱신한 뒤 readonly verify와 native 검증을 수행한다. Verify는 tracked generated output을 수정하는 명령이 아니라 freshness를 확인하는 단계다. Review에서는 SDK pin, lockfile, model, binding, native diff를 함께 확인한다. [명령 정본](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md) · [pilot prerequisite와 update](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## 기준 main의 CI 구성과 결과

2026-10-24에 확인한 main `2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8`의 [CI run 40084744457](https://github.com/KimSeogyu/parangsae/actions/runs/40084744457)은 다음과 같다.

| job | 관측한 결과 |
| --- | --- |
| changes, fmt, clippy, test, cucumber, spec-arch, gate | success |
| standalone tla, kani | skipped |

Workflow는 `ubuntu-latest`에서 동작한다. Standalone TLC/Kani는 변경 경로에 따라 실행하며, 기반 diff를 판단할 수 없으면 fail-safe로 둘 다 실행한다. 이와 별도로 `spec-arch`는 architecture 검증과 pinned SDK의 readonly Fact pilot verification을 수행한다. 따라서 실행 범위는 job 이름뿐 아니라 내부 step까지 확인해야 한다. Standalone `tla`가 skipped인 결과를 TLC 관련 검증 전체의 부재로 읽거나, 반대로 standalone job이 실행된 것으로 기록하면 이 구분을 놓치게 된다. [CI 정의](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/.github/workflows/ci.yml)

## 검증 기록의 해석

검증 기록에는 대상 commit, model config, harness, 실행 version을 함께 남긴다. PR 본문의 local test·independent review 보고와 직접 확인한 exact-head CI는 출처가 다른 증거다. Stopped/partial search와 path-skipped job은 완료된 pass와 구분하고, deliberate model mutant의 실패도 실제 Rust 고장을 드러낸 observer 결과와 나누어 읽는다. 범위가 다른 결과를 합쳐 현재 코드 전체에 대한 증거로 만들 수는 없다.

직접 재현하지 않은 PR 검증 결과는 기록된 범위 그대로 인용한다.

## 별도 승인이 필요한 변경

AGENTS는 live-trading gate, order-submit capability, API secrets, mainnet order, required CI/branch protection, force-push, stored market data 삭제에 별도 인간 승인을 요구한다. 개발 검증과 이 승인은 목적이 다르므로 문서 작성이나 녹색 CI로 대체할 수 없다. `python-legacy`의 사용 범위는 reference only이며 실행과 포팅은 허용하지 않는다. [승인과 legacy 제한](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/AGENTS.md)

다음: [현재 한계와 다음 경계](https://github.com/KimSeogyu/parangsae/wiki/Limits%E2%80%90and%E2%80%90Roadmap).
