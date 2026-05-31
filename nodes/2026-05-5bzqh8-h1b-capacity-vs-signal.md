---
id: 5bzqh8
slug: h1b-capacity-vs-signal
type: experiment
status: active
hypothesis: |
  Capacity is NOT the bottleneck for gripper command-following; signal/objective is. Consolidate existing evidence into a params-vs-effect law: token-injection (2048 params, frozen UNet) PASS [1c81c9] cos 0.998->0.853; cross-attn unfreeze (101M params, cross_attn_multitask) and LoRA action-encoder (41K, btwgsb) need ~4.7dB PSNR cost to break invariance [7sm4oh]; more trainable capacity does NOT monotonically improve flip-command following. Plot #trainable-params vs cos_after and vs PSNR-cost across all known interventions. Predicts small-but-targeted signal injection beats large untargeted capacity. Falsifiable: if cos_after improves monotonically with #trainable params at fixed PSNR cost, H1b fails.
parents: ["[[2026-05-7sm4oh-lora-lambda-sweep-gripper-specific]]"]
links: []
github-repo: null
github-branch: exp/5bzqh8-h1b-capacity-vs-signal
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: null
tags: []
metrics: {}
---

# 5bzqh8 — h1b-capacity-vs-signal

## Hypothesis
Capacity is NOT the bottleneck for gripper command-following; signal/objective is. Consolidate existing evidence into a params-vs-effect law: token-injection (2048 params, frozen UNet) PASS [1c81c9] cos 0.998->0.853; cross-attn unfreeze (101M params, cross_attn_multitask) and LoRA action-encoder (41K, btwgsb) need ~4.7dB PSNR cost to break invariance [7sm4oh]; more trainable capacity does NOT monotonically improve flip-command following. Plot #trainable-params vs cos_after and vs PSNR-cost across all known interventions. Predicts small-but-targeted signal injection beats large untargeted capacity. Falsifiable: if cos_after improves monotonically with #trainable params at fixed PSNR cost, H1b fails.

## Parents
- [[2026-05-7sm4oh-lora-lambda-sweep-gripper-specific]]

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
