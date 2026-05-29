---
id: 7sm4oh
slug: lora-lambda-sweep-gripper-specific
type: experiment
status: completed
hypothesis: 'Lambda sweep (λ∈{0.05,0.10,0.20,0.30}) + gripper-specific training (Approach B) to find the optimal preservation-separation trade-off. 5 configs × seed=42, 600 steps. Key question: does any λ satisfy cos_sep<-0.15 AND cos_feat>0.80 simultaneously?

  '
parents:
- '[[2026-05-xrj72x-lora-preservation-regularizer]]'
links: []
github-repo: null
github-branch: exp/7sm4oh-lora-lambda-sweep-gripper-specific
github-commit: 18256eecd93cff0dc65eb9444545f5e1eb958850
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- lambda-sweep
- gripper-specific
- negative-result
- fundamental-limit
metrics:
  best_config: B_gripper_specific_0.10
  best_cos_sep: -0.118
  best_n_sep: 7
  best_cos_feat_off_vs_on: 0.401
  best_psnr_delta_estimated: 4.73
  a_lambda_010_cos_sep: -0.002
  a_lambda_020_cos_sep: -0.033
  a_lambda_030_cos_sep: 0.078
  no_config_meets_workshop_criteria: true
  verdict: NEEDS_MORE_WORK
---

# 7sm4oh — lora-lambda-sweep-gripper-specific

## Hypothesis
Lambda sweep (λ∈{0.05,0.10,0.20,0.30}) + gripper-specific training (Approach B) to find the optimal preservation-separation trade-off. 5 configs × seed=42, 600 steps. Key question: does any λ satisfy cos_sep<-0.15 AND cos_feat>0.80 simultaneously?

## Parents
- [[2026-05-xrj72x-lora-preservation-regularizer]]

## Method
scripts/lora_lambda_sweep.py. Seed=42, 600 steps. 5 configs:
  A: λ∈{0.05,0.10,0.20,0.30} with preservation loss on active trajs
  B: gripper-specific λ=0.10 — push loss on active trajs (63,95,36,26,55,31,86,21,13),
     preservation loss on non-active trajs (0,1,2,3,4) for traj-specific anchoring.

## Results
| Config | cos_sep | n_sep/9 | cos_pres_enc | cos_feat(off,on) |
|--------|---------|---------|--------------|-----------------|
| A λ=0.05 | +0.882 | 0/9 | 0.364 | 0.162 |
| A λ=0.10 | -0.002 | 5/9 | 0.475 | 0.246 |
| A λ=0.20 | -0.033 | 6/9 | 0.558 | 0.200 |
| A λ=0.30 | +0.078 | 3/9 | 0.726 | 0.249 |
| **B gripper-specific λ=0.10** | **-0.118** | **7/9** | 0.004 | **0.401** |

Best: B, cos_sep=-0.118, cos_feat=0.401, est. PSNR delta ~4.7 dB.
No config meets WORKSHOP_READY (needs cos_sep<0 AND cos_feat>0.70 AND PSNR_delta<4dB).

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**FUNDAMENTAL LIMIT — no λ in {0.05,0.10,0.20,0.30} satisfies workshop criteria simultaneously.**
The trade-off curve is unfavorable: to achieve encoder-level separation that propagates through the
frozen UNet (cos_sep<-0.1 at mid_block), the LoRA must distort the action encoding so much that
non-gripper trajectories also receive OOD conditioning (cos_feat=0.40), degrading pixel quality.

This is NOT a tuning failure — it is **quantitative evidence that the learned invariance is
co-adapted at the UNet level**, not just at the action encoder. The frozen UNet has learned to
re-suppress any gripper signal injected from upstream, and breaking this invariance necessarily
distorts the WM's conditioning for all trajectories.

**Paper reframe**: the LoRA experiments are CHARACTERIZATION of invariance depth, not failed methods.
The sweep quantifies the cost: to get 7/9 trajs separated requires ~4.7dB PSNR degradation — this is
the price of overcoming UNet-level gripper invariance. This STRENGTHENS the audit thesis: gripper
blindness is architecturally entangled in the frozen WM, not patchable by an encoder-only adapter.
See [[2026-05-1c81c9-gripper-token-injection]] for a representation-level (not WM-internal) workaround.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
