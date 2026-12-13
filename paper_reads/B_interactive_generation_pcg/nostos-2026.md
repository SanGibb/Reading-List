# Nostos: Towards Place Permanence in Interactive World Generation

candidate_id: CAND-0002
branch: B
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2612.04759
- Project: https://bincver.github.io/nostos
- Repository and official video: https://github.com/BinCVER/nostos
- Reader weights: https://huggingface.co/laputazz/nostos
- Benchmark: https://huggingface.co/datasets/laputazz/nostos-bench
- Training data: https://huggingface.co/datasets/laputazz/nostos-data

## TL;DR

Nostos gives streaming interactive video worlds a view-aligned memory: when the camera leaves and returns, static places stay recognizable while people and vehicles can continue moving. Released weights, revisit trials and a playable Windows build make place permanence directly testable; the main caveats are pending training/inference code, slow generation and lower-quality quantized playback.

## Novelty

- What is new: projective retrieval and re-encoding of prior views for revisit consistency.
- Difference from prior work: it targets return-to-place identity rather than only long context or short-horizon action-conditioned prediction.
- Why it matters: navigable generated buildings are unusable if rooms, facades or landmarks change after a loop.

## Acceptance Rationale / Registry Comparison

- impact_score: 4/5
- project_relevance_score: 5/5
- evidence_strength: 4/5
- selection_basis: substantial_improvement
- acceptance_rationale: weights, benchmark/data, generated trials and a playable build operationalize an important interactive-world failure.
- comparison_to_registry.closest_paper: Long-WAM.
- comparison_to_registry.material_difference: Long-WAM extends robot-control context; Nostos explicitly aligns past places into the returning camera and evaluates revisit fidelity.
- comparison_to_registry.why_new_entry: it provides a distinct place-memory mechanism and validator.

## Contributions

1. Frustum-overlap retrieval selects recent and long-lag views.
2. Pixel-space reprojection and causal reliability cues align memory to the live camera.
3. Static-surface priors and Null-slotted attention avoid copying dynamic subjects into old poses.
4. Nostos-Bench measures return fidelity in game, CARLA and first-person settings.

## Task

- Input: prompt/reference image, streaming camera commands and past generated views.
- Output: new video segments with stable static place identity and moving foreground actors.
- Setting: revisitable interactive video worlds.
- Success criterion: return view matches the initial place at the same camera pose without freezing dynamic content.

## Task Frontier / Lifecycle

- task_ids: `b-revisit-place-permanence`
- Role: current for this narrow revisit protocol.
- No maintained paper uses the same explicit return-pose benchmark, so no predecessor is superseded.

## Data

Nostos-Bench releases prompts, paths, seeds, generated videos and per-trial metrics for 84 third-person, 43 CARLA and 176 held-out first-person trials. Training data are public separately.

## Method

The frozen Hy-Nomas backbone and lifelong KV cache remain unchanged. A 9.87M-parameter reader retrieves overlapping historical views, warps them through estimated geometry, and conditions only high-noise denoising steps so coarse structure is anchored without over-blurring fine texture.

## Key Figures / Architecture

figure_status: linked_official

- Official repository overview and revisit comparisons: https://github.com/BinCVER/nostos

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: true
- visual_quality_decision: strong

| Official media actually inspected | Modality | Page / figure / time range | Observation and sample/task coverage | Defects / limits |
|---|---|---|---|---|
| Official leave-explore-return video | video | 0.0–140.08 s; sampled 0/12.5/25/37.5/50/62.5/75/87.5 s | Snow village, Mars, forest, city and driving paths leave or look away and return. At 75 s, city landmarks align with the initial view; at 87.5 s, baseline panels replace layout while Nostos retains it. | Edited cases; fine lighting/texture shimmer remains and full benchmark trials were not replayed. |

## Evidence Trail

| Claim | Source | Status | Used for acceptance? | Notes |
|---|---|---|---|---|
| Reader weights, benchmark/data and Windows build are public. | https://github.com/BinCVER/nostos | verified | true | Dated official release log inspected. |
| Third-person revisit PSNR rises from 10.78 to 16.46 dB. | https://arxiv.org/abs/2612.04759 | verified | true | Author-reported; not independently rerun. |
| Full training/inference code is released. | https://github.com/BinCVER/nostos | unverified | false | Explicitly marked coming soon. |

## Evidence

Reported improvements cover background PSNR/LPIPS on third-person game loops, CARLA ground-truth loops and held-out first-person endpoints. The official video makes the qualitative failure mode observable.

## Limitations

- Core code remains pending.
- The consumer build uses INT8/FP8, shorter history and a smaller depth model.
- A 1280×704 two-second segment takes about 42 seconds on RTX 4090.
- Monocular warp errors still produce texture and lighting drift.

## Project Relevance

Add a navigation-loop acceptance test to generated buildings: leave a room, traverse a corridor, return to the same pose, and compare static geometry separately from dynamic agents. Nostos supplies both a memory design and an evaluation protocol.

## Reproduction / Follow-up

Re-run released benchmark videos and scores, test multi-floor indoor loops, and revisit when training/inference code ships.

