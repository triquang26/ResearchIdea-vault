---
id: bmb860
slug: droid100-joint-train
type: experiment
status: completed
hypothesis: 'Joint pixel + RankNet training on droid_subset_100 (1000 steps, alpha=1.0, beta=0.1). WM frozen; head + pixel loss term updated. Track loss decomposition over time.

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-bcnpa6-mini-train-synthetic]]'
  relation: extends
- to: '[[2026-05-c06bl7-paper-fair-eval]]'
  relation: extended-by
github-repo: null
github-branch: exp/bmb860-droid100-joint-train
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  n_pairs: 50
  n_steps: 500
  feature_dim: 1280
  alpha: 1.0
  beta: 0.1
  initial_total_loss: 1.5697
  final_total_loss: 1.5007
  final_rank_acc: 1.0
  final_rank_loss: 0.0
  ww_l_mean_l2: 27.0
  wall_time_sec: 1537.9
  dataset_size_train: 99
  dataset_pairs_used: 50
  verdict: PASS (acc=1.0); pixel proxy is constant w.r.t. head, so total loss barely moves
---

# bmb860 — droid100-joint-train

## Hypothesis
Joint pixel + RankNet training on droid_subset_100 (1000 steps, alpha=1.0, beta=0.1). WM frozen; head + pixel loss term updated. Track loss decomposition over time.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
- env: `ctrl-world` GPU (H100), `python wm_ranking_pipeline.py --mode droid100_train --n_pairs 50 --steps 500`
- Train data: 50 trajectories from `data/droid_subset_100/annotation/train/` (sampled from 99 distinct demos)
- Per-trajectory pair: winner = recorded eef poses; loser = recorded + N(0, 0.3) Gaussian noise (n_chunks=4 → 20-frame autoregressive rollout)
- Joint loss = α · L_pixel + β · L_rank with α=1.0, β=0.1 (Phase 3 default)
- Pixel loss term = feature-space proxy (see `notes/DECISIONS.md`) — held constant w.r.t. head params
- 500 head steps, batch=16, lr=1e-3
- Pairs cached at `results/droid100_pairs.pt` (re-runs only do head training)

## Results
- 50 pairs built; mean ‖w−l‖₂ ≈ **27.0** (range 23.3 – 30.3) — consistent with mini-train
- Dataset shape: `[50, 1280]` per side
- Step 0: total=1.78 / pix=1.65 / rank=1.31 / acc=0.50
- Step 10: rank=0.00, acc=1.000 — head locks in within 10 updates
- Step 500: total=1.50, pix=1.50, rank=0.00, acc=1.000 — pixel proxy floor (constant) dominates
- **Initial loss** (mean first 5) = 1.5697, **final** (mean last 10) = 1.5007 (≈ 5% drop, all from rank term)
- **Final rank accuracy** = **1.000**
- Wall time: **1537.9 s** (25.6 min, dominated by 50×2×4×50 = 20 000 diffusion steps)
- Head saved → `results/droid100_head.pt`

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
PASS (perfect rank accuracy on train), but the rank task at σ=0.3 saturates in 10 steps for a 99-trajectory training set — same story as mini-train. Two read-outs:

1. **Good**: WM features at `unet.mid_block` carry enough signal that a small MLP separates demo from σ=0.3-perturbed actions trivially. The frozen Ctrl-World backbone is doing useful work for downstream selection tasks.

2. **Diagnostic gap**: the joint-loss as wired here cannot exercise the rank loss usefully past step 10. The pixel proxy is constant w.r.t. head parameters, so it contributes no gradient — total loss barely decreases. To meaningfully sweep α/β we'd need a learnable pixel term (i.e. unfreeze SVD — out of scope) or to switch the proxy to a learnable feature-reconstruction term.

Promotes the **harder-negatives** idea node (`4k2rve`) for the next hop: shrink σ and add structured perturbations, find the regime where the head is not trivially correct.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
