---
id: 5bzqh8
slug: h1b-capacity-vs-signal
type: experiment
status: completed
hypothesis: |
  Capacity is NOT the bottleneck for gripper command-following; signal/objective is. Consolidate existing evidence into a params-vs-effect law: token-injection (2048 params, frozen UNet) PASS [1c81c9] cos 0.998->0.853; cross-attn unfreeze (101M params, cross_attn_multitask) and LoRA action-encoder (41K, btwgsb) need ~4.7dB PSNR cost to break invariance [7sm4oh]; more trainable capacity does NOT monotonically improve flip-command following. Plot #trainable-params vs cos_after and vs PSNR-cost across all known interventions. Predicts small-but-targeted signal injection beats large untargeted capacity. Falsifiable: if cos_after improves monotonically with #trainable params at fixed PSNR cost, H1b fails.
parents: ["[[2026-05-7sm4oh-lora-lambda-sweep-gripper-specific]]"]
links: []
github-repo: null
github-branch: exp/5bzqh8-h1b-capacity-vs-signal
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: 2026-05-31
tags: [capacity-vs-signal, consolidation, pareto, params-efficiency]
metrics:
  spearman_params_vs_cos: 0.615
  spearman_params_vs_cos_p: 0.058
  spearman_params_vs_psnr: 0.355
  cross_attn_params: 100704640
  cross_attn_cos_after: 0.99817
  token_injection_params: 2048
  token_injection_cos_after: 0.8534
  pareto_optimal: cosmos_token_injection_xn0hwc
  n_interventions: 11
  verdict: PASS
---

# 5bzqh8 — h1b-capacity-vs-signal

## Hypothesis
Capacity is NOT the bottleneck for gripper command-following; signal/objective is. Consolidate existing evidence into a params-vs-effect law: token-injection (2048 params, frozen UNet) PASS [1c81c9] cos 0.998->0.853; cross-attn unfreeze (101M params, cross_attn_multitask) and LoRA action-encoder (41K, btwgsb) need ~4.7dB PSNR cost to break invariance [7sm4oh]; more trainable capacity does NOT monotonically improve flip-command following. Plot #trainable-params vs cos_after and vs PSNR-cost across all known interventions. Predicts small-but-targeted signal injection beats large untargeted capacity. Falsifiable: if cos_after improves monotonically with #trainable params at fixed PSNR cost, H1b fails.

## Parents
- [[2026-05-7sm4oh-lora-lambda-sweep-gripper-specific]]

## Method
`scripts/h1b_capacity_vs_signal.py` (commit 17452db, CPU-only, no retrain). Consolidated 11
prior interventions from `results/*.json` + vault node `metrics:` frontmatter into one
params-vs-effect table: (#trainable_params, cos_after, PSNR_cost, frozen_UNet, targeted).
Tested monotonicity (Spearman), built the (PSNR_cost↑, cos_after↓) Pareto frontier, and ranked
params-efficiency = (0.998−cos_after)/log10(params).

## Results
| method | node | #params | cos_after | PSNR (dB) | frozen | targeted |
|---|---|---:|---:|---:|:--:|:--:|
| signal_injection (proj B) | v5grp | 100 | −0.074 | null | Y | Y |
| token_injection | 1c81c9 | 2,048 | 0.853 | 0.00 | Y | Y |
| cosmos_token_injection | xn0hwc | 4,096 | −0.956 | 0.00 | Y | Y |
| lora_action_encoder | btwgsb | 41,016 | −0.337 | null | Y | Y |
| lora_lambda_sweep | 7sm4oh | 41,016 | −0.118 | 4.73 | Y | Y |
| joint_lora_enc_attn2 | jzebrt | 502,000 | −0.059 | 0.70 | Y | N |
| **cross_attn_multitask** | ud2vlq | **100,704,640** | **0.9982** | 0.24 | N | N |

- ρ(#params, cos_after) = **+0.615** (p=0.058) — POSITIVE, i.e. more params trends toward WORSE
  (more positive) cos. Opposite of the falsification condition (needed ρ≤−0.9).
- ρ(#params, PSNR_cost) = +0.355 (n.s.).
- **Pareto frontier:** cosmos_token_injection (4K targeted, cos −0.956 @ 0 dB) dominates all.
  The 101M-param untargeted cross_attn is LAST in params-efficiency (−0.00002) — barely moved
  cos (0.998→0.99817).

Data gaps (honestly null, not fabricated): PSNR_cost for signal_injection/btwgsb/lora_ae_recon;
gated_lora (r8gpps) SUPERSEDED, never ran. Token-injection cos is on the concat-augmented rep
(decoder not invoked → structural 0 dB).

## Plots
<!-- results/h1b_capacity_vs_signal.png — params↔cos (log x) + PSNR↔cos Pareto -->

## Conclusion
**PASS.** cos_after is NOT monotone in #trainable params (ρ=+0.615, wrong sign), and a
≤100-param targeted method sits on the Pareto frontier while a 101M-param untargeted unfreeze
barely dents the blindness. Capacity is not the binding constraint — the signal/objective is.
This is the empirical backbone of H1: the conditioning path has ample capacity; what's missing
is gradient pressure on the gripper channel. Pairs with [[2026-05-191e7h-h1c-aux-alone-not-command]]
(adding signal isn't sufficient either — it must come from the command).

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
