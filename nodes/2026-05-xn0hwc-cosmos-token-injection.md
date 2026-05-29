---
id: xn0hwc
slug: cosmos-token-injection
type: experiment
status: active
hypothesis: |
  Cross-WM token injection generalization on Cosmos-Predict2-2B-Action-Conditioned. Ctrl-World token injection (1c81c9) achieved cos 0.836, PSNR 0dB with 2K params. Cosmos is MORE blind (cos=0.9999 vs 0.9984). Applying same token injection on Cosmos mid_block features proves: (1) audit generalizes cross-WM, (2) fix generalizes cross-WM, (3) A* claim: our protocol + fix is WM-architecture-agnostic. Expected: cos_after < 0.9111, PSNR_delta = 0dB by construction.
parents: ["[[2026-05-1c81c9-gripper-token-injection]]", "[[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]]"]
links: []
github-repo: 
github-branch: exp/xn0hwc-cosmos-token-injection
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: null
tags: []
metrics: {}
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
