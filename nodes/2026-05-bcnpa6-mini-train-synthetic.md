---
id: bcnpa6
slug: mini-train-synthetic
type: experiment
status: completed
hypothesis: '100 SuccessHead optimizer steps on synthetic winner/loser pairs (recorded vs N(0,0.3)-perturbed actions). Gate: rank acc >= 0.85, final loss < initial * 0.5.

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-yyeqk7-real-features]]'
  relation: extends
- to: '[[2026-05-bmb860-droid100-joint-train]]'
  relation: extended-by
github-repo: null
github-branch: exp/bcnpa6-mini-train-synthetic
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  n_pairs: 20
  feature_dim: 1280
  initial_loss: 0.2215
  final_loss: 0.0
  final_rank_accuracy: 1.0
  mean_score_gap_final: 63.847
  n_steps: 100
  wall_time_sec: 635.6
  noise_scale: 0.3
  ww_l_mean_l2: 26.7
  verdict: PASS
---

# bcnpa6 — mini-train-synthetic

## Hypothesis
100 SuccessHead optimizer steps on synthetic winner/loser pairs (recorded vs N(0,0.3)-perturbed actions). Gate: rank acc >= 0.85, final loss < initial * 0.5.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
- env: `ctrl-world` GPU (H100)
- 20 pairs from `data/droid_subset/val/` (4 distinct trajectories, 5 noise realizations each)
- For each pair: extract winner features from recorded actions; extract loser from `recorded + N(0, 0.3)` Gaussian noise (n_chunks=4, ie. 4×5 = 20-step rollout)
- Pairs cached to `results/synthetic_pairs.pt` for re-runs
- 100 head steps, batch=8, lr=1e-3, RankNet loss
- Head saved at `results/minitrain_head.pt`

## Results
- Pair-build mean ‖w−l‖₂ = **26.7** (range 21.6–29.3) — noise visibly perturbs WM features
- Step 0 loss=0.6996 (≈ln 2), acc=0.375 — random init
- Step 10 onward: loss drops to ~0, **acc = 1.000**, score gap monotonically opens to +63.8
- Initial loss (avg first 5) = **0.2215**, Final loss (avg last 10) = **0.0000**
- Final rank accuracy (avg last 10) = **1.000**
- Asserts in pipeline (acc ≥ 0.85 and final < initial × 0.5) both pass
- Wall time: **635.6 s** (≈ 10.6 min, dominated by 20 × 2 × 4 × 50 = 8 000 diffusion steps in pair build)

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
PASS. The pipeline backprops cleanly through `SuccessHead`, the noise-as-loser proxy is strong enough that a linear head finds the separating direction in ~10 steps, and feature extraction caches via `results/synthetic_pairs.pt` so re-runs only train the head.

Caveat: rank accuracy saturating to 1.000 in 10 steps tells us the *separability* of demo-vs-noisy in WM feature space is very high — this is good news for the WM (recorded demos cluster tightly) but means the *mini-train task is too easy to be a hyperparameter benchmark*. For ablations / hyperparam sweeps, we'd need a harder negative (e.g. noisy but feasible policies, smaller perturbations).

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
