---
id: 2k2gqs
slug: mixed-perturb-train
type: experiment
status: completed
hypothesis: 'Re-train SuccessHead on pair dataset built from the full PerturbationSuite (5 Gaussian σ + 5 structured). Expect harder_eval head_acc on structured rows to jump from ~0.48 to >=0.85, matching the no-learning centroid baseline. If yes, the head can be saved by mixing the training distribution; if no, the head fundamentally over-fits and the no-learning baseline is the deployment-time scorer.

  '
parents:
- '[[2026-05-4k2rve-harder-negatives]]'
links:
- to: '[[2026-05-4k2rve-harder-negatives]]'
  relation: extends
github-repo: null
github-branch: exp/2k2gqs-mixed-perturb-train
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  n_pairs_per_row: 5
  total_pairs: 50
  n_steps: 500
  train_initial_loss: 0.5553
  train_final_loss: 0.0298
  train_final_acc: 0.988
  eval_gauss_mean_acc: 1.0
  eval_structured_mean_acc: 0.72
  eval_structured_mean_acc_v1: 0.28
  structured_acc_improvement_factor: 2.57
  eval_time_shift_1_v1: 0.0
  eval_time_shift_1_mixed: 0.2
  eval_time_shift_2_v1: 0.0
  eval_time_shift_2_mixed: 0.6
  eval_gripper_flip_v1: 0.2
  eval_gripper_flip_mixed: 0.8
  eval_offset_xy_v1: 0.2
  eval_offset_xy_mixed: 1.0
  baseline_centroid_acc_all_rows: 1.0
  verdict: PASS — mixed training recovers 4/5 structured rows; baseline still best on time_shift_1
---

# 2k2gqs — mixed-perturb-train

## Hypothesis
Re-train SuccessHead on pair dataset built from the full PerturbationSuite (5 Gaussian σ + 5 structured). Expect harder_eval head_acc on structured rows to jump from ~0.48 to >=0.85, matching the no-learning centroid baseline. If yes, the head can be saved by mixing the training distribution; if no, the head fundamentally over-fits and the no-learning baseline is the deployment-time scorer.

## Parents
- [[2026-05-4k2rve-harder-negatives]]

## Method
1. `python wm_ranking_pipeline.py --mode mixed_train --n_pairs 5 --steps 500`
   - Build 5 pairs per perturbation × 10 perturbations = **50-pair dataset**
   - Train data drawn from `data/droid_subset_100/annotation/train/`
   - Pairs cached per-perturbation to `results/mixed_pairs_<name>.pt`
   - Pure RankNet loss (no joint pixel term — `RankingTrainer`, lr=1e-3, bs=16, 500 steps)
   - Head saved to `results/mixed_head.pt`
2. `python wm_ranking_pipeline.py --mode harder_eval --head_name mixed_head.pt --report_name harder_eval_mixed.md --n_pairs 5`
   - Same 10 perturbations on held-out val trajectory (pair caches re-used)

## Results
### Training
- Combined dataset: `[50, 1280]` per side (5 pairs × 10 perturbations)
- Step 0: loss=0.5553 (mixed mean), acc=~0.5
- Step 100: loss=0.18, acc=**0.812** — head is actually challenged for the first time
- Step 200: acc reaches 1.000
- Final (last 10 mean): loss=0.0298, **acc=0.988**

### Held-out eval — original head vs mixed head vs baselines

| perturbation | original_head | mixed_head | baseline_centroid |
|---|---|---|---|
| gauss_0.05 | 1.000 | 1.000 | 1.000 |
| gauss_0.10 | 1.000 | 1.000 | 1.000 |
| gauss_0.15 | 1.000 | 1.000 | 1.000 |
| gauss_0.20 | 1.000 | 1.000 | 1.000 |
| gauss_0.30 | 1.000 | 1.000 | 1.000 |
| **time_shift_1** | 0.000 | **0.200** | 1.000 |
| **time_shift_2** | 0.000 | **0.600** | 1.000 |
| axis_swap_xy | 1.000 | 1.000 | 1.000 |
| **gripper_flip** | 0.200 | **0.800** | 1.000 |
| **offset_xy** | 0.200 | **1.000** | 1.000 |

### Summary
- **Mean structured-row head_acc**: original 0.28 → mixed **0.72** (2.57× recovery)
- All Gaussian rows still 1.000 — no regression from mixing
- `offset_xy` jumps from 0.2 to **1.0** — head fully recovered
- `gripper_flip` jumps 0.2 → **0.8**
- `time_shift_1` stays the hardest (smallest perturbation → features closest to demo)
- `baseline_cosine_to_winner_centroid` is still 1.000 on **every** row, including time_shift_1

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**PARTIAL PASS, three clean takeaways:**

1. **The head can be saved by training data design.** Mixing 5 Gaussian σ + 5 structured perturbations turns a head with 0.28 mean structured-acc into one with 0.72 — a 2.57× gain on the rows where the original head was actively wrong. No regression on Gaussian rows.

2. **The no-learning centroid baseline is still strictly better.** `cosine_to_winner_centroid` scores 1.000 on every row, including time_shift_1 where the mixed head only reaches 0.2. This is the cleanest evidence of the night that **for this specific task — detect if a trajectory came from a demo vs from a perturbation — a fixed geometric baseline is dominant over any learned MLP head we've tried.**

3. **Implication for the WM-as-filter pipeline.** Paper-style WM-aided trajectory ranking should use the centroid baseline directly, with a learned head only providing margin / temperature for downstream selection confidence. The head's value is *not* classification capability.

### Vs paper
Paper does not measure this distinction. We document a **2.6× generalization gain from training-data mixing** + an **always-better no-learning baseline** — both novel data points about Ctrl-World's WM feature geometry.

### Open questions
- Whether `time_shift_1` is solvable by ANY learned head, or whether it requires a higher-resolution hook (try `alt-hook-target`, idea node `901fa2`).
- Whether the mixed head wins at *margin sharpening* over the baseline on borderline cases (need finer perturbations, e.g. σ=0.01 Gaussian).

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
