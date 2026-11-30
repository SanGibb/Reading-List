# Keep or Roll Back? Out-of-Loop Judges for Self-Improving VLA and End-to-End Embodied Policies

candidate_id: CAND-0003
branch: E
decision: accepted_for_registry
acceptance_policy_version: 2

## Source Links

- Paper: https://arxiv.org/abs/2611.33794
- Project: https://www.huang-zilin.com/SealedLoop/
- Code: https://github.com/zilin-huang/SealedLoop
- Data: https://huggingface.co/datasets/zilinhuang/SealedLoop
- Videos: https://www.huang-zilin.com/SealedLoop/#video

## TL;DR

SealedLoop prevents a self-improvement loop from grading its own homework: a hidden evaluator scores paired current/candidate policies, and an anytime-valid sequential test promotes the candidate only when independent evidence confirms a gain.

## Novelty

It separates in-loop judge error from transfer gap to unseen conditions and turns independent sequential evidence into an operational keep/rollback gate with bounded false-promotion risk.

## Contributions

1. A sealed-judge protocol for embodied-policy improvement.
2. An anytime-valid betting confidence-sequence decision rule.
3. Public NumPy code, paired records for 174 generations, and scripts that recompute 348 decisions.

## Acceptance Rationale / Registry Comparison

- impact_score: 5/5; decisive evaluation design backed by manipulation, driving and full-scale vehicle evidence.
- project_relevance_score: 5/5; directly callable as the promotion gate for iterative VLA/WAM/agent campaigns.
- evidence_strength: 4/5; primary paper, official code and official records are public, though results remain author-reported.
- selection_basis: decisive_evaluation
- closest paper: Sensorimotor Alignment: A Platonic Proxy for Embodied Policy Success.
- material difference: Sensorimotor Alignment screens fixed policies from representation geometry; SealedLoop decides whether an update is safe to promote using evidence inaccessible to the improver.
- why new entry: it adds a different decision interface and failure model, rather than another offline success proxy.

## Task

- Input: paired current/candidate scores on sealed evaluation items.
- Output: accept, reject, unresolved-at-budget or empty-confidence-sequence decision.
- Setting: iterative embodied-policy improvement across manipulation and driving.
- Success criterion: promote only when the confidence sequence establishes a positive paired gain.

## Data

The release records 114 manipulation and 60 driving generations plus paired full-scale vehicle drives. Each generation retains in-loop and sealed paired scores.

## Method

A betting confidence sequence tracks the mean paired gain and may be read after every item. Only `accept` replaces the current policy; every other terminal state rolls back. The same loops expose judge error on LIBERO and transfer gaps on held-out NAVSIM conditions.

## Key Figures / Architecture

figure_status: linked_official

- Official framework figure: https://www.huang-zilin.com/SealedLoop/assets/figures/framework.png
- It shows the improver and in-loop judge separated from the sealed judge and sequential promotion test.

## Visual / Demo Inspection

- requires_visual_review: false
- requires_temporal_demo: false
- visual_quality_decision: not_applicable
- not_applicable_reason: admission rests on the released statistical gate and paired records, not generated-video quality or a claimed robot capability.
- The official project page and field-video inventory were checked for provenance; videos were not used to establish acceptance.

## Evidence Trail

| Claim | Source | Status | Used for acceptance? | Notes |
|---|---|---|---|---|
| Gate implementation and records for 174 generations are public, with scripts that recompute 348 decisions. | https://github.com/zilin-huang/SealedLoop | verified | true | Official repository checked 2026-11-30. |
| The sealed test accepted 11/12 known gains and none of 59 losses in reported driving pairs. | https://arxiv.org/abs/2611.33794 | verified | true | Author-reported primary result. |
| Remaining loop scripts will be released. | https://github.com/zilin-huang/SealedLoop | partial | false | README says they are coming soon. |

## Evidence

The paper reports that an in-loop manipulation classifier accepted 65 of 196 failures in one generation and that an exact in-loop driving judge would retain 8 of 15 candidates that lose in an unseen city. The public artifact exposes the gate and paired records rather than only aggregate tables.

## Limitations

- The sealed pool must represent the intended deployment distribution.
- Conservative budgets may roll back real but unresolved improvements.
- Remaining end-to-end loop scripts are not yet public.
- No result was independently reproduced in this run.

## Project Relevance

Use SealedLoop between candidate training and deployment: freeze hidden evaluation evidence, produce paired current/candidate scores, and permit promotion only on `accept`. This directly guards iterative embodied-generation or VLA campaigns against overfitting their own critic.

## Reproduction / Follow-up

- Run repository tests and `scripts/verify_decisions.py` against the released records.
- Define the sealed distribution, score bounds, alpha and budget before optimization.
- Revisit on release of the remaining loop scripts or independent cross-domain reproduction.
