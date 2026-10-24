# Pele model diagrams

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English)

These diagrams show states and transitions in the models that compose the collector fold. They render committed Parangsae IR at `2f7b2afe` with the project's pinned SGD `dcdca31c` and Pele 1.9.0. Each diagram explains a different aspect: payload relations, row provenance, or merge control.

Green nodes identify initial states. Yellow dashed cards collect self-transitions for a state, rather than additional model states. Dashed links indicate annotations or structural containment.

## ManifestWrite: abstract payload contract

`ManifestWrite` represents payload equality and copying. Atom names have meaning within each state. Use them to read the structure of these relations rather than an enumeration of actual data values.

![ManifestWrite: abstract payload contract](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f)

[Open the full-size image](https://github.com/user-attachments/assets/18c56d3a-1b1e-4f39-920c-5aef50d2790f) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/manifest-write/symbolic-model.json)

## FactWriteEnvelope: complete-row payload and provenance

`FactWriteEnvelope` shows equality and copying that retain a complete row's payload and provenance together. It explains how the model connects economic values with their source information.

![FactWriteEnvelope: complete-row payload and provenance](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889)

[Open the full-size image](https://github.com/user-attachments/assets/1362ab51-1b79-446c-bf23-add1648ca889) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/symbolic-model.json)

## PartitionMergeControl: partition merge control

`PartitionMergeControl` is a finite controller for merge observations, closing, and one-time consumption of the result. Follow its arrows to read the control flow from accepted observations to the fold's returned result.

![PartitionMergeControl: partition merge control](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e)

[Open the full-size image](https://github.com/user-attachments/assets/59394950-3561-4508-808d-39cead1fad3e) · [IR](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/generated/fact-write/automaton.json)

## Output path and diagram scope

The SGD plugin generates SVG images and an offline HTML viewer from the same IR. The verification script writes them to `.runtime/sgd-view/`, which Git excludes. This Wiki displays the generated SVG files; the HTML viewer runs separately in an offline environment. [Generator integration](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/verify.mjs)

This rendering step visualized committed IR without rerunning TLC or application verification. The diagrams cover the three models above. File access, writer authority, storage atomicity, and physical storage effects remain separate application responsibilities. Dashed relations provide structural information, not refinement proofs. The diagrams alone cannot establish whole-system architecture or operational safety.
