---
id: 2mes9a
slug: fair-baselines-leak-fix
type: experiment
status: completed
hypothesis: 'fair-baselines: fix data leak in cosine_to_winner_centroid, audit if "baseline matches head" is real or artifact

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-c06bl7-paper-fair-eval]]'
  relation: contradicts
github-repo: null
github-branch: exp/2mes9a-fair-baselines-leak-fix
github-commit: c5893a314d73be1abee0faa59b80cc87b4d26715
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  head_acc_gauss_0.3: 1.0
  head_acc_time_shift_1: 0.0
  head_acc_gripper_flip: 0.2
  head_acc_offset_xy: 0.2
  fair_centroid_time_shift_1: 0.0
  fair_centroid_gripper_flip: 0.6
  fair_LDA_gripper_flip: 0.8
  leaky_cos_time_shift_1: 1.0
  leaky_cos_offset_xy: 1.0
  n_train_pairs: 50
---

# 2mes9a — fair-baselines-leak-fix

## Hypothesis
fair-baselines: fix data leak in cosine_to_winner_centroid, audit if "baseline matches head" is real or artifact

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
Added `src/ranking_wm/eval/fair_baselines.py` (244 lines) with `TrainStats` dataclass + `fit_train_stats()` that fits centroid, mean-direction, and a closed-form ridge-LDA classifier ONCE on `droid100_pairs_full.pt` (50 train pairs, σ=0.3 Gaussian). The frozen stats are saved to `results/train_stats.pt` and re-used unchanged across every eval row — no eval feature ever leaks into a baseline parameter. Added `--mode fair_rerun` (151 lines) that loads every cached val/harder pair tensor (3 paper-eval σ rows + 10 harder perturbation rows) and reports {head, fair_centroid, fair_mean_dir, fair_LDA, leaky_cos} side-by-side. Runs in <2s on cached features — no WM forward pass.

## Results
## Paper-eval (Gaussian)

| σ | head | fair_centroid | fair_mean_dir | fair_LDA | leaky_cos |
|---|---|---|---|---|---|
| 0.1 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| 0.3 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| 0.5 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |

Gaussian is saturated for everyone (with or without the leak). Expected.

## Harder-eval (structured perturbations)

| perturbation | head | fair_centroid | fair_mean_dir | fair_LDA | leaky_cos |
|---|---|---|---|---|---|
| time_shift_1 | **0.000** | **0.000** | 0.000 | 0.000 | 1.000 |
| time_shift_2 | **0.000** | **0.000** | 0.000 | 0.000 | 1.000 |
| axis_swap_xy | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| gripper_flip | 0.200 | 0.600 | 0.200 | **0.800** | 1.000 |
| offset_xy | 0.200 | 0.200 | 0.200 | 0.200 | 1.000 |

The leak made the cosine baseline read 1.000 on EVERY row. With the leak fixed, the held-out baselines collapse to the same 0.000 the head reaches on time_shift_1/2. Two structurally different signals emerge:

- **WM-feature failure** (time_shift_1/2): every method that uses mid_block features fails. The temporal flatten in `external/Ctrl-World/models/ctrl_world.py:432` destroys the only info that would distinguish a 1-step shift.
- **Head overfitting** (gripper_flip): fair_LDA hits 0.800 while the trained head only 0.200 — the head latched onto Gaussian-noise geometry and lost the simpler linear separation that ridge-LDA finds for free.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**CONTRADICTS** [[2026-05-c06bl7-paper-fair-eval]]. The original overnight headline ("no-learning baseline matches the trained head") was a pure data-leakage artifact: `baselines.py:73-86` computed its centroid on the same eval batch it scored. With the leak fixed, the baseline collapses on exactly the rows where the head also fails (time_shift_1: 0.000 everywhere), revealing the real story:

1. **WM features cannot encode 1-step time shifts** (architectural limit, not a method failure).
2. **The trained head OVERFITS the Gaussian training distribution** — ridge-LDA on the same features gets 0.800 on gripper_flip vs the head 0.200.
3. **Gaussian σ ∈ {0.05, …, 0.5} is trivially saturated** with or without learning; the calibration story (2.83× margin) still holds but only as a temperature claim.

Next: Phase B (counterfactual K-way listwise) to replace the saturated binary task with a paper-faithful K-way ranking; Phase C (VQ bottleneck) to test if discretization helps the head generalize to structured perturbations.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
