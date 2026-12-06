# WorldLeague: Benchmarking Physical Agency

candidate_id: CAND-0002
branch: E
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2611.30989
- Project/video: https://xyangzhou.github.io/WorldLeague/
- Code: https://github.com/xyangzhou/WorldLeague
- Dataset: https://huggingface.co/datasets/xyangzhou/WorldLeague

## TL;DR

WorldLeague measures what an embodied system physically accomplished, not merely whether it produced the correct answer. Sixty tasks expose navigation, grounding, geometry, physics, memory and control through continuous trajectory progress and terminal success.

## Novelty

WorldLeague aligns heterogeneous agent interfaces at the level of achieved physical state and trajectory progress.

## Contributions

1. WorldSeek, WorldShape and WorldShift organize 60 physical goals across six capability dimensions.
2. VLMs, VLAs and WAMs retain native control interfaces while a shared evaluator reads achieved trajectories.
3. Interactive Score captures partial progress when terminal success is too sparse.
4. Official benchmark code, materials and dataset are released.

## Acceptance Rationale / Registry Comparison

- impact_score: 5/5
- project_relevance_score: 5/5
- evidence_strength: 4/5
- selection_basis: decisive_evaluation
- closest paper: RobotAgentBench: Towards Open-world Robot Autonomy.
- material difference: RobotAgentBench evaluates one household autonomy/recovery runtime; WorldLeague compares heterogeneous model families using a cross-task physical-agency profile and trajectory progress.
- why new entry: the cross-family physical-achievement interface is distinct from another household task suite.

## Task

Compare VLM, VLA and WAM systems by what they physically achieve across shared goals.

## Data

Sixty simulated goals span WorldSeek, WorldShape and WorldShift and six capability dimensions.

## Method

The benchmark contains 60 simulated goals. Systems navigate to gather evidence, rearrange geometry and adapt to changes. Evaluators compute progress toward each physical goal from the trajectory and record physical success, yielding a six-dimensional profile. Thirteen systems are reported in the first release.

## Key Figures / Architecture

figure_status: linked_official

- Official task/profile overview and video: https://xyangzhou.github.io/WorldLeague/
- Released evaluation code: https://github.com/xyangzhou/WorldLeague

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: true
- visual_quality_decision: strong
- Official 130.17 s video inspected at 0, 19.5, 39.1, 58.6, 78.1, 97.6 and 117.2 s.
- Observed household spatial navigation, goal grounding, geometric rearrangement, temporal-memory and constraint-management episodes, followed by aggregate physical-success/profile statistics.

## Evidence Trail

| Claim | Source | Status | Used for acceptance? |
|---|---|---|---|
| Evaluation code and WorldLeague-authored materials are MIT licensed. | https://github.com/xyangzhou/WorldLeague | verified | true |
| Sixty tasks use progress and success across six dimensions. | https://arxiv.org/abs/2611.30989 | verified | true |
| Reported model ranking generalizes to real robots. | — | unverified | false |

## Evidence

The paper reports low terminal success and a frequent mismatch between correct final answers and physical progress. Results are author-reported.

## Limitations

The benchmark is simulated, system-native controllers differ, and the profile should not be read as a controlled causal ranking of model architectures.

## Project Relevance

Use WorldLeague after generating an executable environment to test whether agents can navigate, ground, rearrange, remember, follow rules and adapt. Continuous progress avoids treating every long-horizon failure as an indistinguishable zero.

## Reproduction / Follow-up

- Pin simulator, task assets, controller interfaces and seeds.
- Report both Interactive Score and physical success.
- Add generated-building tasks only with unchanged trajectory semantics and explicit protocol versioning.
