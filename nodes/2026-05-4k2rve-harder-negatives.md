---
id: 4k2rve
slug: harder-negatives
type: experiment
status: completed
hypothesis: 'Tighten the noise distribution (sigma 0.05 to 0.15) and add structured perturbations (delayed actions, swapped axes) so winner/loser pairs stay on-manifold. Expect rank acc to drop below 1.0, exposing what the head actually models.

  '
parents:
- '[[2026-05-bmb860-droid100-joint-train]]'
links:
- to: '[[2026-05-2k2gqs-mixed-perturb-train]]'
  relation: extended-by
github-repo: null
github-branch: exp/4k2rve-harder-negatives
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  n_pairs_per_row: 5
  total_rows: 10
  gauss_rows_head_acc: 1.0
  gauss_rows_baseline_acc: 1.0
  time_shift_1_head: 0.0
  time_shift_1_baseline: 1.0
  time_shift_2_head: 0.0
  axis_swap_xy_head: 1.0
  gripper_flip_head: 0.2
  offset_xy_head: 0.2
  structured_rows_head_mean: 0.48
  structured_rows_baseline_mean: 1.0
  head_beats_baseline_rows: 0
  baseline_beats_head_rows: 4
  verdict: STRONG NEGATIVE RESULT — head over-fits Gaussian direction, no-learning centroid baseline outperforms trained head on 4/5 structured perturbations
---

# 4k2rve — harder-negatives

## Hypothesis
Tighten the noise distribution (sigma 0.05 to 0.15) and add structured perturbations (delayed actions, swapped axes) so winner/loser pairs stay on-manifold. Expect rank acc to drop below 1.0, exposing what the head actually models.

## Parents
- [[2026-05-bmb860-droid100-joint-train]]

## Method
- `python wm_ranking_pipeline.py --mode harder_eval --n_pairs 5`
- Trained head: `results/droid100_head.pt` (trained on σ=0.3 Gaussian only)
- 10 perturbations on val trajectory:
  - 5 Gaussian σ ∈ {0.05, 0.10, 0.15, 0.20, 0.30}
  - 5 structured: time_shift_1, time_shift_2, axis_swap_xy, gripper_flip, offset_xy
- Each row: 5 pairs × 4 chunks × 50 denoise steps
- Compare head_acc against `winner_mean_direction` and `cosine_to_winner_centroid` (no-learning baselines on same pairs)

## Results
| perturbation | head_acc | head_gap | baseline_winmean_acc | baseline_cos_acc |
|---|---|---|---|---|
| gauss_0.05 | 1.0000 | +12.67 | 1.0000 | 1.0000 |
| gauss_0.10 | 1.0000 | +25.59 | 1.0000 | 1.0000 |
| gauss_0.15 | 1.0000 | +43.57 | 1.0000 | 1.0000 |
| gauss_0.20 | 1.0000 | +63.13 | 1.0000 | 1.0000 |
| gauss_0.30 | 1.0000 | +82.37 | 1.0000 | 1.0000 |
| time_shift_1 | **0.0000** | **-1.17** | 1.0000 | 1.0000 |
| time_shift_2 | **0.0000** | **-1.65** | 1.0000 | 1.0000 |
| axis_swap_xy | 1.0000 | +16.20 | 1.0000 | 1.0000 |
| gripper_flip | **0.2000** | **-0.16** | 1.0000 | 1.0000 |
| offset_xy | **0.2000** | **-0.43** | 1.0000 | 1.0000 |

- Gaussian rows: head saturates at 1.000 (same as baselines).
- Structured rows: head **fails** on 4 of 5 (time_shift_1/2, gripper_flip, offset_xy). Mean structured head_acc = **0.48**.
- No-learning centroid baseline: **1.000 on every row, no exception**.
- The head's score gap goes *negative* on the failing rows — it confidently ranks losers higher than winners.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**Strong negative result, and the most informative finding of the night.**

The head trained on σ=0.3 Gaussian noise has learned a **shortcut**: it identifies "noisy actions" by detecting Gaussian-like feature drift, not by checking proximity to the demo manifold. The moment the perturbation is structured (time shift, sign flip, constant offset) the shortcut points the wrong way and the head confidently mis-ranks.

The no-learning `cosine_to_winner_centroid` baseline does not have this failure mode because it checks the orthogonal question — "is this feature near demo?" — which generalizes across perturbation types.

### Implications for the paper-compare
- The paper's WM-aided policy filter probably benefits from this same demo-centroid geometry (the paper doesn't characterize it).
- A learned head improves *margin* on the Gaussian-noise distribution but DOES NOT improve *acc* and HURTS *OOD generalization*.
- Practical recommendation for a future WM-rank head: train with structured negatives (next: `mixed-perturb-train`), and/or use the no-learning centroid as the deployment-time scorer with the head only providing temperature.

### Promotes
A new child node `mixed-perturb-train` — train the head with the same `PerturbationSuite` used here, then re-run `harder_eval` to see if structured-row acc recovers.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
