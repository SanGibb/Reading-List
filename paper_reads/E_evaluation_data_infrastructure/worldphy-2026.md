# WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics

candidate_id: CAND-0005
branch: E
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2611.34130
- Code: https://github.com/chuziyuan139/WorldPhy

## TL;DR

WorldPhy turns “looks physically plausible” into seven repair-facing labels for robot videos: identity, material/geometry, joints, penetration, contact causality, support/motion and instruction following. Its public evaluator release now clears the prior watchlist trigger.

## Novelty

WorldPhy decomposes robot-video plausibility into repair-facing physical dimensions rather than a single quality score.

## Contributions

1. Three hundred robotics generation conditions span robots, views, effectors, tasks and scenes.
2. More than 12K human annotations supervise dimension-specific reasons and binary scores.
3. WorldPhyReward evaluates the instruction, initial frame and candidate video.
4. Official Apache-2.0 evaluation code is public.

## Acceptance Rationale / Registry Comparison

- impact_score: 4/5
- project_relevance_score: 5/5
- evidence_strength: 4/5
- selection_basis: released_evaluation_infrastructure
- closest paper: RoboJudge: Multimodal Language Models as Judges for Embodied Video Generation.
- material difference: RoboJudge provides broad adherence/alignment scores; WorldPhy isolates six named robotics-physics failures plus instruction following across controlled generation tasks.
- why new entry: these fine-grained labels map directly to geometry, collision, articulation and dynamics repair.

## Task

Diagnose fine-grained physical and instruction failures in generated robot videos.

## Data

Three hundred generation conditions and more than 12K human annotations span robots, views, effectors, tasks and scenes.

## Method

Each task supplies an initial image and instruction. A world model generates a robot video. WorldPhyReward samples the full video and returns a reason and binary score for each dimension. The paper evaluates 13 open and closed models and compares reward-human alignment against general VLM/video reward baselines.

## Key Figures / Architecture

figure_status: linked_official

- Figure 1: benchmark, generation and evaluator flow in https://arxiv.org/pdf/2611.34130
- Figure 2: dimension-specific temporal violations.

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: false
- visual_quality_decision: strong
- Figure 2, page 4: inspected multi-frame examples of object duplication, rigid deformation, detached gripper, penetration, causeless cabinet opening, hovering/rising ball and instruction mismatch.
- These sequences establish that the labels correspond to visible temporal failures; they do not independently validate evaluator accuracy.

## Evidence Trail

| Claim | Source | Status | Used for acceptance? |
|---|---|---|---|
| Official evaluation repository is public under Apache-2.0. | https://github.com/chuziyuan139/WorldPhy | verified | true |
| Benchmark has 300 tasks, over 12K annotations and seven dimensions. | https://arxiv.org/abs/2611.34130 | verified | true |
| Scores constitute independent reproduction of model physics. | — | false | false |

## Evidence

The paper provides human-alignment controls and dimension-level results.

## Limitations

The evaluator is learned and can inherit annotation/model bias. The generation results and correlations remain author-reported; this run did not rerun the model or benchmark.

## Project Relevance

Use WorldPhyReward on generated robot/world-model rollouts to route failures: duplication and deformation to appearance/state consistency, penetration to collision, detached or impossible motion to articulation, and causeless or floating motion to dynamics/contact repair.

## Reproduction / Follow-up

- Pin released model/data revisions and report dimension scores, not only totals.
- Independently annotate a project-specific holdout before trusting automatic thresholds.
- Compare with RoboJudge and PhysTrace on identical generated trajectories.
