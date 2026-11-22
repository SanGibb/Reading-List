# HARP-Bench: Benchmarking Robot Manipulation Around Active Humans

candidate_id: CAND-0004
branch: E
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2611.11123
- Project: https://harp-bench.vercel.app/
- Code: https://github.com/UMass-Embodied-AGI/harp

## TL;DR

Treats human activity as causal task state rather than passive visual background, with released executable conditions and compatibility aliases. The main caveat is that results are author-reported and were not independently reproduced.

## Novelty

- What is actually new: Treats human activity as causal task state rather than passive visual background, with released executable conditions and compatibility aliases.
- Difference from prior work: Makes an active human a causal source of goal, availability, timing and safety variation instead of evaluating fixed robot-only tasks.
- Why the delta matters: Adds a distinct human-robot shared-workspace protocol and released task-condition suite.

## Acceptance Rationale / Registry Comparison

- impact_score / justification: 5/5; controlled evidence and a substantive method or reusable release.
- project_relevance_score / direct interface, validator or baseline: 5/5; Direct evaluator for generated interactive scenes where another agent changes goals, constraints, timing and collision/safety conditions.
- evidence_strength / primary supporting evidence: 4/5; paper plus official project/repository and temporal media.
- selection_basis: reusable_infrastructure
- acceptance_rationale: Treats human activity as causal task state rather than passive visual background, with released executable conditions and compatibility aliases. Official repository releases environments, baselines, eval sets, tests and pinned Genesis runtime.
- comparison_to_registry.closest_paper: BiGym 2.0
- comparison_to_registry.material_difference: Makes an active human a causal source of goal, availability, timing and safety variation instead of evaluating fixed robot-only tasks.
- comparison_to_registry.why_new_entry: Adds a distinct human-robot shared-workspace protocol and released task-condition suite.

## Contributions

1. Treats human activity as causal task state rather than passive visual background, with released executable conditions and compatibility aliases.
2. Official repository releases environments, baselines, eval sets, tests and pinned Genesis runtime.
3. Supplies a direct repository baseline or evaluation interface.

## Task

- Input / output / setting: Evaluate robot manipulation policies while humans actively share and change the workspace.
- Success criterion: reported task success under the stated protocol, with resource or safety conditions where applicable.

## Task Frontier / Lifecycle

- task_ids: e-active-human-shared-workspace-manipulation
- Role: current in a new narrow task.
- No predecessor was marked historical; protocols remain complementary.

## Data

49 canonical Genesis manipulation tasks, 37 paper-evaluation task-condition instances, four active-human conditions and six robot embodiments.

## Method

Animated human avatars alter implicit goals, object availability, timing and safe motion; executable task variants and eval manifests isolate cueing, contribution, interruption and co-presence.

## Key Figures / Architecture

figure_status: linked_official

- Figure / demo: official method and task media on the project page.
- Source: https://harp-bench.vercel.app/
- What it shows: architecture, evaluation setup and representative temporal execution.

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: true
- visual_quality_decision: strong

| Official media actually inspected | Modality | Page / figure / time range | Observation and sample/task coverage | Defects / limits |
|---|---|---|---|---|
| https://harp-bench.vercel.app/ | video / interactive project page | official task selectors and representative rollouts | Official benchmark media and released animated task environments show human cueing, object contribution, interruption and co-presence changing the robot task and collision envelope. | Author-selected official media; no independent execution and not every benchmark episode was watched. |

## Evidence Trail

| Claim | Source | Status | Used for acceptance? | Notes |
|---|---|---|---|---|
| Central release/result | https://github.com/UMass-Embodied-AGI/harp | verified | true | The release ships 49 canonical tasks and a 37-task paper evaluation set across six embodiments. |
| Code / evaluator availability | https://github.com/UMass-Embodied-AGI/harp | verified | true | Official surface inspected. |

## Evidence

- Main evidence: Official repository releases environments, baselines, eval sets, tests and pinned Genesis runtime.
- Reproducibility signals: official project materials, released code and configs.

## Limitations

- Simulation avatars do not establish real-human safety transfer; release has no tagged GitHub release.
- Scientific claims were source-verified but not independently reproduced.

## Project Relevance

- Direct evaluator for generated interactive scenes where another agent changes goals, constraints, timing and collision/safety conditions.

## Reproduction / Follow-up

- Re-run the released protocol when compute/assets permit and preserve exact data, hardware and task budgets.
- Recheck code/checkpoint availability before adoption.
