---
id: yyeqk7
slug: real-features
type: experiment
status: completed
hypothesis: 'load the public Ctrl-World checkpoint frozen, register a forward hook on UNet mid_block, replay one droid_subset trajectory and produce a finite non-NaN feature_dim-vector on CUDA.

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-2poaqe-dry-run-validate]]'
  relation: extends
- to: '[[2026-05-bcnpa6-mini-train-synthetic]]'
  relation: extended-by
github-repo: null
github-branch: exp/yyeqk7-real-features
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  feature_dim: 1280
  model_param_count: 2319978217
  trainable_params: 0
  traj_loaded: '1799'
  n_chunks: 2
  has_nan: false
  wall_time_sec: 34.6
  gpu: NVIDIA H100 80GB
---

# yyeqk7 — real-features

## Hypothesis
load the public Ctrl-World checkpoint frozen, register a forward hook on UNet mid_block, replay one droid_subset trajectory and produce a finite non-NaN feature_dim-vector on CUDA.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
- env: `ctrl-world` (torch 2.5.1+cu121, H100)
- `python wm_ranking_pipeline.py --mode real_features`
- Loads `checkpoints/ctrl-world/checkpoint-10000.pt` (8.7 GB) into `CrtlWorld`
- Freezes all 2.32 B params, registers forward hook on `unet.mid_block`
- Loads trajectory `1799` from `data/droid_subset/val/` (3-view VAE encode, `n_chunks=2`)
- Replays the action sequence through `CtrlWorldDiffusionPipeline` (50 denoise steps × 2 chunks)
- Mean-pools captured mid-block tensors across (batch, frames, H, W) → single [1280] vector

## Results
- feature_dim = **1280** (SVD UNet mid block channel)
- Model total params = 2,319,978,217 | trainable = 0  (frozen ✓)
- Feature shape `torch.Size([1280])`, dtype `float32`, has_nan=False, all finite
- Wall time: **34.6 s** (model load ≈ 27 s, 2 rollout chunks ≈ 7 s)

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
PASS. End-to-end Ctrl-World loading + frozen-backbone hook extraction works on real DROID data. Feature_dim of 1280 lines up with SVD-1.5B's mid-block channel dim (also matches what `pool_features` expects for the `mean` pool mode). Unblocks mini_train and droid100_train.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
