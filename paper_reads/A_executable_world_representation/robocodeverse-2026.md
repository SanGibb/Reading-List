# RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation

candidate_id: CAND-0001
branch: A
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2612.10470
- Project and videos: https://adonis-galaxy.github.io/RoboCodeVerse/
- Code: https://github.com/Adonis-galaxy/RoboCodeVerse
- Assets: https://huggingface.co/datasets/RoboCodeVerse/RoboCodeVerse-assets
- Policy checkpoints: https://huggingface.co/RoboCodeVerse/RoboCodeVerse-policy

## TL;DR

RoboCodeVerse writes articulated objects as editable Blender/URDF programs, executes simulator tests after each revision, and uses structured failures to repair blocked or implausible assets. The licensed generator/evaluator, 19,849 asset records and downstream policy checkpoints make it a direct construction-and-quality baseline for executable building assets; the main caveat is that only a minority of generated records pass the independent verified criterion.

## Novelty

- What is actually new: scalable articulated-asset generation as code inside a quantitative MuJoCo feedback loop.
- Difference from prior work: unlike post-hoc SimSure verification, generation, failure-localized repair and policy-data production share one editable program representation.
- Why the delta matters: assets can be regenerated, audited, repaired and converted into robot-training supervision rather than treated as opaque meshes.

## Acceptance Rationale / Registry Comparison

- impact_score: 5/5 — released construction/evaluation pipeline and controlled scaling study.
- project_relevance_score: 5/5 — direct generator, validator, corpus and policy-data baseline.
- evidence_strength: 5/5 — Apache-2.0 code, CC-BY-4.0 assets, checkpoints and per-task records.
- selection_basis: reusable_infrastructure
- acceptance_rationale: the release turns simulation-verified articulated generation into an executable, auditable pipeline.
- comparison_to_registry.closest_paper: SimSure.
- comparison_to_registry.material_difference: SimSure verifies and repairs imported assets; RoboCodeVerse constructs assets as programs with simulator feedback and tests their value for policy scaling.
- comparison_to_registry.why_new_entry: it adds construction and training infrastructure, not a redundant verifier.

## Contributions

1. A planner/coding loop emits Blender geometry, URDF joints and declared physics.
2. MuJoCo returns structured operability failures for iterative code repair.
3. An independent evaluator separates operability and structural plausibility from mere delivery.
4. Released assets and checkpoints support point-cloud policy and π0.5 experiments.

## Task

- Input: short product description and generator/evaluator configuration.
- Output: editable articulated asset program, URDF/MJCF package, test records and labels.
- Setting: simulated articulated-object generation and robot manipulation.
- Success criterion: structurally plausible asset whose articulated parts can be opened and closed by an independent evaluator.

## Task Frontier / Lifecycle

- task_ids: `a-programmatic-sim-verified-articulated-assets`
- Role: current for this narrow construction protocol.
- SimSure remains current for broad post-hoc behavior verification; protocols and outputs are complementary.
- No predecessor was marked historical.

## Data

- 10,000 kitchen assets, of which 4,033 are verified.
- 9,849 general assets, of which 1,747 are verified.
- Each released record includes programs, plans, simulation package, evaluation records and verified flag.
- Held-out RoboCasa and PartNet-Mobility test objects must be rebuilt from their original sources.

## Method

A planner produces a typed object plan; a coding model writes meshes, articulation and physics. Simulation gates exercise structure and joints after every revision and return quantitative failures. A separate evaluator then determines whether every target articulation is operable and the delivered geometry is plausible. The resulting assets provide grasps, part motions and task regions for downstream policy training.

## Key Figures / Architecture

figure_status: linked_official

- Pipeline and scaling figures: https://github.com/Adonis-galaxy/RoboCodeVerse
- The official README links generation, feedback, independent verification and downstream policy evaluation.

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: true
- visual_quality_decision: strong

| Official media actually inspected | Modality | Page / figure / time range | Observation and sample/task coverage | Defects / limits |
|---|---|---|---|---|
| Full official demo | video | 0.0–59.97 s; nine samples through 44.47 s | Connects text, code/URDF, blocked-door diagnosis, repair and held-out policy use. | Edited overview; statistics remain author-reported. |
| `grip_r0.mp4` | simulation video | 0.0–3.43 s at 0.5 s intervals | The test probe fails to move the blocked oven door and falls away. | One low-resolution case. |
| `grip_r1.mp4` | simulation video | 0.0–3.43 s at 0.5 s intervals | Repaired door rotates to a full open pose without visible self-collision. | Does not establish corpus-wide reliability. |
| Franka oven clip | simulation video | 0.0–6.47 s at 1 s intervals | Arm contacts and pulls an unseen oven rack while the fixture remains stable. | Simulation only. |
| π0.5 microwave clip | simulation video | 0.0–9.87 s at 1.43 s intervals | Policy grasps and opens a held-out microwave door with sustained contact. | Representative success; repeated failures not shown. |

## Evidence Trail

| Claim | Source | Status | Used for acceptance? | Notes |
|---|---|---|---|---|
| Code, assets and policy checkpoints were released on 2026-12-07. | https://github.com/Adonis-galaxy/RoboCodeVerse | verified | true | Licenses and repository map inspected. |
| 19,849 records include programs, simulation packages and verified flags. | https://huggingface.co/datasets/RoboCodeVerse/RoboCodeVerse-assets | verified | true | Official dataset card. |
| Simulator feedback raises verification yield from 7.5% to 51.0%. | https://arxiv.org/abs/2612.10470 | verified | true | Author-reported; not independently rerun. |

## Evidence

The paper reports matched-budget point-cloud-policy improvements from 10 to 10,000 generated objects and π0.5 improvement as per-task training assets grow from 10 to 100. Release scripts recompute reported macros from per-task records.

## Limitations

- Verified yield is 40.33% for the kitchen pool and 17.74% for the general pool.
- Real-robot evaluation is narrow.
- Generation depends on external model services and a patched Gemini CLI timeout.
- Third-party held-out assets are not redistributed.

## Project Relevance

Use RoboCodeVerse as an asset-construction module before furnishing: generate editable articulated fixtures, run simulator gates, retain provenance and feed verified task regions into manipulation-data generation. Use SimSure afterward as a broader cross-source behavior gate.

## Reproduction / Follow-up

Run the released one-asset recipe, recompute reported records, and audit whether generated cabinets, doors and appliances remain operable after integration into full building scenes.

