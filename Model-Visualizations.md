# Pele 모델 그림

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English)

Parangsae 2f7b2afe의 커밋된 IR을, 프로젝트가 고정한 SGD dcdca31c / Pele 1.9.0으로 렌더링했습니다. 이번 작업은 그림만 생성했습니다. TLC와 애플리케이션 검증은 다시 실행하지 않았습니다. 전체 시스템 아키텍처나 운영 안전성의 증명이 아닙니다.

초록 노드는 초기 상태입니다. 노란 점선 카드는 자기 전이 목록이며, 추가 모델 상태가 아닙니다. 점선 연결은 주석 또는 구조적 포함 관계를 나타내며, 정제 증명이 아닙니다.

## ManifestWrite: 추상 페이로드 계약

페이로드의 동등성·복사 관계를 보여 줍니다. 원자 이름은 각 상태 안에서만 의미가 있습니다. 전체 데이터 값의 열거가 아닙니다.

![ManifestWrite: abstract payload contract](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f)

[원본 크기로 보기](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/manifest-write/symbolic-model.json)

## FactWriteEnvelope: 완전한 행의 페이로드와 출처

완전한 행의 페이로드와 출처를 함께 유지하는 동등성·복사 관계입니다. 이 그림은 파일 읽기·쓰기 권한이나 저장 원자성을 보장하지 않습니다.

![FactWriteEnvelope: complete-row payload and provenance](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889)

[원본 크기로 보기](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/symbolic-model.json)

## PartitionMergeControl: 파티션 병합 제어

파티션 병합의 관찰, 종료, 단회 소비를 제어하는 유한 상태 모델입니다. 전체 애플리케이션이나 물리적 저장 효과를 나타내지 않습니다.

![PartitionMergeControl: partition merge control](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e)

[원본 크기로 보기](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/automaton.json)

## 생성 경로

SGD 플러그인은 같은 IR에서 SVG와 오프라인 HTML 뷰어를 생성합니다. 기존 검증 스크립트의 출력 경로는 `.runtime/sgd-view/`입니다. 이 폴더는 Git에서 제외됩니다. 이 페이지는 실제 생성한 SVG를 표시합니다. Wiki는 HTML 뷰어를 실행하지 않습니다.

[Generator integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/verify.mjs)
