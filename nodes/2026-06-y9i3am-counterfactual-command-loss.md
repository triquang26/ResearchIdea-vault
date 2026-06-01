---
id: y9i3am
slug: counterfactual-command-loss
type: experiment
status: active
hypothesis: |
  Counterfactual command loss: gives the gripper command channel a GRADIENT it never gets under plain reconstruction (2xcigu showed plain recon + output-side freedom => zero pixel following, because the demo gripper is predictable from visual context). Per window, forward the generative path TWICE with SHARED diffusion noise, differing ONLY in the gripper command (true vs reflected g_flip=0.991-g). Loss = recon(true) + lambda_div * cos_sim(flip_pred, true_pred) restricted to a GT-derived gripper-region latent weight (push the two predictions APART exactly where the gripper lives) + lambda_reg * (flip-true)^2 OUTSIDE the region (keep the rest of the scene identical). Same LoRA scope as 2xcigu (up_blocks[1:3]) so the ONLY change is the loss. Success = held-out follow_flip_corr climbs from -0.86 toward/above 0 with PSNR preserved => confirms the bottleneck was the loss, not freedom, and yields the first method that makes a frozen-backbone WM follow a gripper command at the PIXEL level.
parents: ["[[2026-06-2xcigu-prompt-following-oracle]]"]
links: []
github-repo: null
github-branch: exp/y9i3am-counterfactual-command-loss
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# y9i3am — counterfactual-command-loss

## Hypothesis
Counterfactual command loss: gives the gripper command channel a GRADIENT it never gets under plain reconstruction (2xcigu showed plain recon + output-side freedom => zero pixel following, because the demo gripper is predictable from visual context). Per window, forward the generative path TWICE with SHARED diffusion noise, differing ONLY in the gripper command (true vs reflected g_flip=0.991-g). Loss = recon(true) + lambda_div * cos_sim(flip_pred, true_pred) restricted to a GT-derived gripper-region latent weight (push the two predictions APART exactly where the gripper lives) + lambda_reg * (flip-true)^2 OUTSIDE the region (keep the rest of the scene identical). Same LoRA scope as 2xcigu (up_blocks[1:3]) so the ONLY change is the loss. Success = held-out follow_flip_corr climbs from -0.86 toward/above 0 with PSNR preserved => confirms the bottleneck was the loss, not freedom, and yields the first method that makes a frozen-backbone WM follow a gripper command at the PIXEL level.

## Parents
- [[2026-06-2xcigu-prompt-following-oracle]]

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
