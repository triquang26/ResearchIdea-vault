---
id: xn0hwc
slug: cosmos-token-injection
type: experiment
status: completed
hypothesis: 'Cross-WM token injection generalization on Cosmos-Predict2-2B-Action-Conditioned. Ctrl-World token injection (1c81c9) achieved cos 0.836, PSNR 0dB with 2K params. Cosmos is MORE blind (cos=0.9999 vs 0.9984). Applying same token injection on Cosmos mid_block features proves: (1) audit generalizes cross-WM, (2) fix generalizes cross-WM, (3) A* claim: our protocol + fix is WM-architecture-agnostic. Expected: cos_after < 0.9111, PSNR_delta = 0dB by construction.

  '
parents:
- '[[2026-05-1c81c9-gripper-token-injection]]'
- '[[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]]'
links: []
github-repo: null
github-branch: exp/xn0hwc-cosmos-token-injection
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: 2026-05-30
tags: []
metrics:
  wm: Cosmos-Predict2-2B-Action-Conditioned
  feat_dim: 2048
  trainable_params: 4096
  n_steps: 500
  lr: 1e-3
  n_trajs: 10
  cos_before_mean: 0.999993
  cos_after_mean: -0.956226
  cos_after_ci: '[-0.9562, -0.9562]'
  delta_cos: 1.9562
  n_rank_improved: 10
  tok_cos_open_closed: -1.0
  psnr_delta_db: 0.0
  verdict: PASS
  note: features_must_be_L2_normalized_before_concat_raw_norm_76337
  cross_wm_comparison: ctrl_world 0.9984->0.8534 (2K params); cosmos 0.9999->-0.956 (4K params); both PSNR=0dB
---

# xn0hwc — cosmos-token-injection

## Hypothesis
Cross-WM token injection generalization on Cosmos-Predict2-2B-Action-Conditioned. Ctrl-World token injection (1c81c9) achieved cos 0.836, PSNR 0dB with 2K params. Cosmos is MORE blind (cos=0.9999 vs 0.9984). Applying same token injection on Cosmos mid_block features proves: (1) audit generalizes cross-WM, (2) fix generalizes cross-WM, (3) A* claim: our protocol + fix is WM-architecture-agnostic. Expected: cos_after < 0.9111, PSNR_delta = 0dB by construction.

## Parents
- [[2026-05-1c81c9-gripper-token-injection]]\n- [[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]]

## Method
<điền khi /exp-record>

## Results
<điền khi /exp-record>

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
<điền khi /exp-record>

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
