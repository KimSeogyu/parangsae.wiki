# Pele model diagrams

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English)

Rendered from committed Parangsae IR at 2f7b2afe with the project's pinned SGD dcdca31c and Pele 1.9.0. This task generated diagrams only. It did not rerun TLC or application verification. These diagrams do not prove whole-system architecture or operational safety.

Green nodes are initial states. Yellow dashed cards list self-transitions; they are not additional model states. Dashed links show annotations or structural containment, not a refinement proof.

## ManifestWrite: abstract payload contract

Shows the payload equality-and-copy relation. Atom names are local to each state. This is not an enumeration of all data values.

![ManifestWrite: abstract payload contract](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f)

[Open the full-size image](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/manifest-write/symbolic-model.json)

## FactWriteEnvelope: complete-row payload and provenance

Shows the equality-and-copy relation that retains complete-row payload and provenance. It does not establish file access, writer authority, or atomic storage.

![FactWriteEnvelope: complete-row payload and provenance](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889)

[Open the full-size image](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/symbolic-model.json)

## PartitionMergeControl: partition merge control

Shows the finite controller for partition merge observations, closing, and one-time consumption. It does not represent the whole application or physical storage effects.

![PartitionMergeControl: partition merge control](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e)

[Open the full-size image](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/automaton.json)

## Output path

The SGD plugin produces SVG images and an offline HTML viewer from the same IR. The verification script writes them to `.runtime/sgd-view/`. Git excludes this folder. This page shows the generated SVG files. The Wiki does not run the HTML viewer.

[Generator integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/verify.mjs)
