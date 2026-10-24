# Pele 모델 그림

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English)

이 그림은 collector fold를 구성하는 모델의 상태와 전이를 보여 준다. Parangsae `2f7b2afe`에 커밋된 IR을 프로젝트가 고정한 SGD `dcdca31c`와 Pele 1.9.0으로 렌더링했다. 각 그림은 payload 관계, 행의 출처, 병합 제어라는 서로 다른 관점에서 모델을 설명한다.

초록 노드는 초기 상태이고, 노란 점선 카드는 해당 상태의 자기 전이 목록이다. 카드는 별도의 모델 상태가 아니라 전이를 모아 표시한 것이다. 점선 연결은 주석이나 구조적 포함 관계를 나타낸다.

## ManifestWrite: 추상 페이로드 계약

`ManifestWrite`는 payload의 동등성과 복사 관계를 표현한다. 원자 이름은 각 상태 안에서만 의미를 가지므로, 실제 데이터 값의 전체 목록 대신 관계의 구조를 읽는 데 사용한다.

![ManifestWrite: abstract payload contract](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f)

[원본 크기로 보기](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/manifest-write/symbolic-model.json)

## FactWriteEnvelope: 완전한 행의 페이로드와 출처

`FactWriteEnvelope`는 complete row의 payload와 provenance를 함께 유지하는 동등성·복사 관계를 보여 준다. 행을 다룰 때 경제 값과 출처 정보가 어떻게 연결되는지 확인할 수 있다.

![FactWriteEnvelope: complete-row payload and provenance](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889)

[원본 크기로 보기](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/symbolic-model.json)

## PartitionMergeControl: 파티션 병합 제어

`PartitionMergeControl`은 병합 중의 관찰, 종료 선택, 결과의 단회 소비를 제어하는 유한 상태 모델이다. 화살표를 따라가며 fold가 관찰을 받아들이고 결과를 반환하기까지의 제어 흐름을 읽는다.

![PartitionMergeControl: partition merge control](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e)

[원본 크기로 보기](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/automaton.json)

## 생성 경로와 그림의 범위

SGD 플러그인은 같은 IR에서 SVG와 오프라인 HTML 뷰어를 생성한다. 기존 검증 스크립트의 출력 경로는 Git에서 제외된 `.runtime/sgd-view/`다. 이 Wiki에는 생성한 SVG를 표시하며, HTML 뷰어는 별도의 오프라인 환경에서 사용한다. [Generator integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/verify.mjs)

이번 생성 작업은 커밋된 IR의 시각화에 한정되며, TLC와 애플리케이션 검증을 다시 실행하지 않았다. 그림의 범위도 위 세 모델에 한정된다. 파일 접근·writer 권한·저장 원자성과 물리적 저장 효과는 애플리케이션 계층의 별도 책임이다. 점선 관계를 refinement 증명으로 읽거나, 이 모델을 전체 시스템 아키텍처 및 운영 안전성의 증거로 확장해서는 안 된다.
