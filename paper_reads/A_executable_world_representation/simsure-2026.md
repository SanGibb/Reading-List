# SimSure: Towards Behavior Guarantees for Interactive 3D Assets

candidate_id: CAND-0001
branch: A
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2612.04156
- Project and videos: https://sjauhri.github.io/simsure/
- Code: https://github.com/sjauhri/simsure
- Dataset: https://huggingface.co/collections/3dailab/simsure

## TL;DR

SimSure replaces the vague label “simulation-ready” with executable behavior specifications: test an asset in physics, diagnose why it fails, repair joints/colliders/rest pose/mass, and retest. Its released verifier/refiner and 104,904 profiled assets are a direct quality gate for executable-world pipelines.

## Novelty

SimSure makes executable behavior, rather than file importability or visual appearance, the definition of simulation readiness.

## Contributions

1. Profile-conditioned tests cover settling, auto-opening, joint opening, tipping, mass/collider plausibility and numerical stability.
2. Failed tests invoke targeted refinements instead of a generic regeneration loop.
3. SimSure-100K retains joints, mass, materials, colliders and interaction profiles.
4. Official MuJoCo/Newton verifier code, refiners and dataset tools are released.

## Acceptance Rationale / Registry Comparison

- impact_score: 5/5
- project_relevance_score: 5/5
- evidence_strength: 5/5
- selection_basis: decisive_method_and_release
- closest paper: PhysX: Physical-Grounded Asset Generation.
- material difference: PhysX predicts asset attributes; SimSure executes behavior tests, localizes failures, repairs assets and records verified interaction profiles.
- why new entry: this is an operational verifier/refiner layer, not another asset generator.

## Task

Verify and repair whether a rigid or articulated asset behaves correctly under the interactions implied by its profile.

## Data

Eight source datasets totaling 145K assets are processed; the official project reports 104,904 verified outputs.

## Method

Input source assets are classified as rigid/articulated and standing/unposed/mounted. Their profile selects tests. Dynamic MuJoCo rollouts exercise stability, joints and contact; static checks cover scale, mass and colliders. The refiner modifies the implicated property and repeats verification. The paper processes eight source datasets (145K assets) and the official project reports 104,904 verified assets.

## Key Figures / Architecture

figure_status: linked_official

- Official test/refine flow and result tables: https://sjauhri.github.io/simsure/
- The page links behavior failures, corrected assets, robot task generation and policy learning.

## Visual / Demo Inspection

- requires_visual_review: true
- requires_temporal_demo: true
- visual_quality_decision: strong
- `pol_open.mp4`, 0.0–10.0 s, sampled at 0/1.5/3.0/4.5/6.0/7.5/9.0 s: synchronized Franka views show door/drawer contact and marked success/failure outcomes.
- `pol_rby1.mp4`, 0.0–12.0 s, sampled at 0/1.8/3.6/5.4/7.2/9.0/10.8 s: mobile base and arm coordinate across articulated furniture; failed panels expose incomplete opening and usability limits.

## Evidence Trail

| Claim | Source | Status | Used for acceptance? |
|---|---|---|---|
| Verifier, refiner, dataset tooling and Newton verifier are public under MIT. | https://github.com/sjauhri/simsure | verified | true |
| SimSure-100K contains 104,904 verified assets with behavior profiles. | https://sjauhri.github.io/simsure/ | verified | true |
| Image-to-3D and TaskGen implementations are available. | https://github.com/sjauhri/simsure | not yet | false |

## Evidence

The paper reports direct pass rate rising from 36% to 80% across the pooled sources and improved feasibility/policy success when assets are selected by interaction profile. These are author-reported results.

## Limitations

Image-to-3D and TaskGen code remain “coming soon”; the dataset inherits source licenses; Newton/MuJoCo differences persist for auto-opening tests.

## Project Relevance

Place SimSure between asset generation/retrieval and scene assembly. Reject or repair assets that tip, self-open, resist plausible forces, penetrate or destabilize before they contaminate task generation, furnishing or policy data.

## Reproduction / Follow-up

- Run the released fixtures and cross-simulator checks.
- Audit per-source license metadata before redistribution.
- Revisit when TaskGen and image-to-3D code ship or independent asset families are verified.
