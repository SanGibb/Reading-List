# ScaleVLA: Scaling Vision-Language-Action Models to 552 Billion Parameters

candidate_id: CAND-0002
branch: D
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2611.21607
- Project: https://galaxygeneralrobotics.github.io/scalevla/
- Code: https://github.com/GalaxyGeneralRobotics/ScaleVLA

## TL;DR

First controlled frontier-scale VLA backbone study up to 552B with a released end-to-end training and closed-loop evaluation stack. The main caveat is that results are author-reported and were not independently reproduced.

## Novelty

- What is actually new: First controlled frontier-scale VLA backbone study up to 552B with a released end-to-end training and closed-loop evaluation stack.
- Difference from prior work: Controls backbone scale up to 552B and releases cache/serving/evaluation code while holding the action-learning setup fixed.
- Why the delta matters: Adds a direct representation-scale and systems-cost study, not another world-representation design comparison.

## Acceptance Rationale / Registry Comparison

- impact_score / justification: 4/5; controlled evidence and a substantive method or reusable release.
- project_relevance_score / direct interface, validator or baseline: 5/5; Reusable scale/latency/data-efficiency baseline plus closed-loop evaluation code for deciding whether stronger representations justify deployment cost.
- evidence_strength / primary supporting evidence: 4/5; paper plus official project/repository and temporal media.
- selection_basis: decisive_evaluation
- acceptance_rationale: First controlled frontier-scale VLA backbone study up to 552B with a released end-to-end training and closed-loop evaluation stack. Official code covers data, feature extraction, training, serving and three benchmark families; project page reports matched scaling and real insertion trials.
- comparison_to_registry.closest_paper: What Matters for World Modeling in Vision-Language-Action Models?
- comparison_to_registry.material_difference: Controls backbone scale up to 552B and releases cache/serving/evaluation code while holding the action-learning setup fixed.
- comparison_to_registry.why_new_entry: Adds a direct representation-scale and systems-cost study, not another world-representation design comparison.

## Contributions

1. First controlled frontier-scale VLA backbone study up to 552B with a released end-to-end training and closed-loop evaluation stack.
2. Official code covers data, feature extraction, training, serving and three benchmark families; project page reports matched scaling and real insertion trials.
3. Supplies a direct repository baseline or evaluation interface.

## Task

- Input / output / setting: Measure how VLM backbone scale affects robot-policy sample efficiency, generalization, precision and latency.
- Success criterion: reported task success under the stated protocol, with resource or safety conditions where applicable.

## Task Frontier / Lifecycle

- task_ids: d-vla-backbone-scale-efficiency
- Role: current in a new narrow task.
- No predecessor was marked historical; protocols remain complementary.

## Data

LIBERO Goal/Long and LIBERO-PRO, RoboCasa, DexJoCo charger insertion, with controlled 2B/8B/32B/552B comparisons.

## Method

Frozen DeepSeek-V4.1-Flash 552B MoE visual-language features condition a trainable flow-matching action DiT through cache-first training and vLLM serving.

## Key Figures / Architecture

figure_status: linked_official

- Figure / demo: official method and task media on the project page.
- Source: https://galaxygeneralrobotics.github.io/scalevla/
- What it shows: architecture, evaluation setup and representative temporal execution.

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: true
- visual_quality_decision: strong

| Official media actually inspected | Modality | Page / figure / time range | Observation and sample/task coverage | Defects / limits |
|---|---|---|---|---|
| https://galaxygeneralrobotics.github.io/scalevla/ | video / interactive project page | official task selectors and representative rollouts | Official multi-view charger-insertion trial selectors expose in-domain/OOD successes and failures; head and wrist views make contact alignment and completion/failure visible. | Author-selected official media; no independent execution and not every benchmark episode was watched. |

## Evidence Trail

| Claim | Source | Status | Used for acceptance? | Notes |
|---|---|---|---|---|
| Central release/result | https://galaxygeneralrobotics.github.io/scalevla/ | verified | true | 10 demonstrations at 552B reach 87.8% on LIBERO-Goal versus 85.6% for 2B with 50 demonstrations. |
| Code / evaluator availability | https://github.com/GalaxyGeneralRobotics/ScaleVLA | verified | true | Official surface inspected. |

## Evidence

- Main evidence: Official code covers data, feature extraction, training, serving and three benchmark families; project page reports matched scaling and real insertion trials.
- Reproducibility signals: official project materials, released code and configs.

## Limitations

- Deployment requires four >=141GB GPUs and the real insertion study has only 10 in-domain and 15 OOD trials.
- Scientific claims were source-verified but not independently reproduced.

## Project Relevance

- Reusable scale/latency/data-efficiency baseline plus closed-loop evaluation code for deciding whether stronger representations justify deployment cost.

## Reproduction / Follow-up

- Re-run the released protocol when compute/assets permit and preserve exact data, hardware and task budgets.
- Recheck code/checkpoint availability before adoption.
