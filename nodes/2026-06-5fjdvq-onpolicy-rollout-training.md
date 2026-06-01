---
id: 5fjdvq
slug: onpolicy-rollout-training
type: experiment
status: active
hypothesis: |
  Fix the train-eval mismatch (barrier u31z7y) that makes counterfactual command-following oscillate/regress. Cause: training conditions on CLEAN GT-latent history (teacher forcing) while eval rolls out AUTOREGRESSIVELY on the model's OWN predicted latents (his_cond buffer), which drift; under that drifted, off-distribution history the LoRA reverts to the memorized demo gripper -> follow_flip_corr swings back negative. Fix (DAgger / scheduled-sampling): collect ON-POLICY history by autoregressively rolling the CURRENT model under the true command (no_grad, exact reconstructor loop, refreshed every N steps), then apply the SAME shared-noise counterfactual divergence loss (recon + lam_div*cos(flip,true|M) + lam_reg) conditioned on that drifted history + drifted cond image, anchoring recon to GT future. The ONLY change vs y9i3am/kzo29v is the HISTORY DISTRIBUTION (GT -> model on-policy). Success = held-out follow_flip_corr converges STABLY above 0 on >=2/3 trajs across the LAST few checkpoints (not just a transient peak) with PSNR preserved.
parents: ["[[2026-06-kzo29v-steered-counterfactual]]"]
links: []
github-repo: null
github-branch: exp/5fjdvq-onpolicy-rollout-training
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# 5fjdvq — onpolicy-rollout-training

## Hypothesis
Fix the train-eval mismatch (barrier u31z7y) that makes counterfactual command-following oscillate/regress. Cause: training conditions on CLEAN GT-latent history (teacher forcing) while eval rolls out AUTOREGRESSIVELY on the model's OWN predicted latents (his_cond buffer), which drift; under that drifted, off-distribution history the LoRA reverts to the memorized demo gripper -> follow_flip_corr swings back negative. Fix (DAgger / scheduled-sampling): collect ON-POLICY history by autoregressively rolling the CURRENT model under the true command (no_grad, exact reconstructor loop, refreshed every N steps), then apply the SAME shared-noise counterfactual divergence loss (recon + lam_div*cos(flip,true|M) + lam_reg) conditioned on that drifted history + drifted cond image, anchoring recon to GT future. The ONLY change vs y9i3am/kzo29v is the HISTORY DISTRIBUTION (GT -> model on-policy). Success = held-out follow_flip_corr converges STABLY above 0 on >=2/3 trajs across the LAST few checkpoints (not just a transient peak) with PSNR preserved.

## Parents
- [[2026-06-kzo29v-steered-counterfactual]]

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
