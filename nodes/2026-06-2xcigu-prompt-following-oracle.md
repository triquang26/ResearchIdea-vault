---
id: 2xcigu
slug: prompt-following-oracle
type: experiment
status: completed
hypothesis: |
  Gripper-blindness is a frozen-UNet FREEDOM deficit, not a signal deficit. Prior fixes (btwgsb) achieved feature-space separation (mid_block cos 0.998->-0.34) but never moved PIXELS, and re-suppression (7sm4oh/ud2vlq) shows a frozen UNet re-converges its output latent so encoder-side fixes never reach the rendered video. Test: unfreeze a small slice of the OUTPUT-side generative path (LoRA rank-16 on up_blocks[1:3] cross-attn to_q/to_k/to_v/to_out), keep the existing 7D action conditioning, train through the model's own plain EDM diffusion loss (NO spatial gripper mask) with transition-window oversampling, and measure whether decoded pixels follow a FLIPPED gripper command on HELD-OUT initial conditions (trajs 86/21/13 never trained). Primary metric: held-out wrist-view demo-vs-flip mean-abs pixel diff (mad) >> frozen-model mad (target >=5x), plus an openness sign-agreement test (anti-memorization: pred_flip must DIVERGE from GT_demo in the commanded direction) and a both-directions table (command axis must dominate GT axis). Two publishable outcomes: pixels follow command => blindness was missing freedom (frozen UNet), re-suppression explained; pixels still frozen => blindness is intrinsic (gripper footprint too small for the pixel loss to penalize), motivating explicit reweight with evidence.
parents: ["[[2026-05-btwgsb-lora-action-encoder-resensitize]]"]
links: []
github-repo: null
github-branch: exp/2xcigu-prompt-following-oracle
github-commit: a870e60b60a5a6d035045632de48da62db1be2e8
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags:
  - method
  - training-based
  - negative-result
  - pixel-level
  - frozen-backbone
  - gripper-fix
  - falsification
metrics:
  baseline_follow_flip_corr: -0.86
  baseline_corr_demo_to_democmd: 0.87
  baseline_mad_wrist: 0.026
  up12_params: 1499136
  up12_follow_flip_corr_final: -0.87
  up123_params: 1880064
  up123_follow_flip_corr_final: -0.87
  follow_flip_rate: 0.0
  psnr_delta_max: 0.10
  verdict: FREEDOM_DEFICIT_FALSIFIED_LOSS_BOTTLENECK
---

# 2xcigu — prompt-following-oracle

## Hypothesis
Gripper-blindness is a frozen-UNet FREEDOM deficit, not a signal deficit. Prior fixes (btwgsb) achieved feature-space separation (mid_block cos 0.998->-0.34) but never moved PIXELS, and re-suppression (7sm4oh/ud2vlq) shows a frozen UNet re-converges its output latent so encoder-side fixes never reach the rendered video. Test: unfreeze a small slice of the OUTPUT-side generative path (LoRA rank-16 on up_blocks[1:3] cross-attn to_q/to_k/to_v/to_out), keep the existing 7D action conditioning, train through the model's own plain EDM diffusion loss (NO spatial gripper mask) with transition-window oversampling, and measure whether decoded pixels follow a FLIPPED gripper command on HELD-OUT initial conditions (trajs 86/21/13 never trained). Primary metric: held-out wrist-view demo-vs-flip mean-abs pixel diff (mad) >> frozen-model mad (target >=5x), plus an openness sign-agreement test (anti-memorization: pred_flip must DIVERGE from GT_demo in the commanded direction) and a both-directions table (command axis must dominate GT axis). Two publishable outcomes: pixels follow command => blindness was missing freedom (frozen UNet), re-suppression explained; pixels still frozen => blindness is intrinsic (gripper footprint too small for the pixel loss to penalize), motivating explicit reweight with evidence.

## Parents
- [[2026-05-btwgsb-lora-action-encoder-resensitize]]

## Method
Test freedom-deficit vs loss/signal-deficit for PIXEL-level gripper-blindness. LoRA rank-16 on the OUTPUT-side cross-attn (attn2 `to_q/to_k/to_v/to_out.0`) of `up_blocks[1:3]` (1.5M params) and escalated `up_blocks[1:4]` (1.88M params); 2.3B SVD-UNet otherwise frozen, 7D action conditioning unchanged. Trained through the model's OWN EDM diffusion loss (`model.forward`, NO spatial gripper mask) with transition-window oversampling; 2000 steps each, lr 1e-4, bf16, gradient checkpointing. Held out trajs **86/21/13 entirely** (never in any training batch). Eval = decode demo-cmd vs flipped-gripper-cmd (`g_flip = 0.991 − g`, in-distribution reflect) rollouts via `VideoReconstructor`; primary metric **`follow_flip_corr`** = Pearson corr between the FLIP rollout's rendered openness (GT-derived per-traj pixel template, open−close frames) and the flipped command. `>0` = follows command; `<0` = ignores it (renders the demo gripper). PSNR on 8 passive trajs = forgetting guard. Code: `scripts/train_prompt_following.py`, `scripts/dump_allviews_pf.py`.

## Results
**Baseline (frozen, LoRA-identity at init):** `follow_flip_corr = −0.86` (per-traj 86/21/13 = −0.85/−0.92/−0.82) — the flip rollout renders the gripper tracking the DEMO trajectory and **ignores the flipped command**. Yet `corr_demo_to_democmd = +0.87` → the WM **can** render a gripper when command==visual. `mad_wrist ≈ 0.026`.

**Both unfreeze scopes — dead flat, 8 evals each (step 250→1999):**

| scope | params | baseline | checkpoint range | follow_rate | PSNR Δ |
|---|---|---|---|---|---|
| `up_blocks[1:3]` | 1.50M | −0.86 | −0.87 … −0.81 | **0/3 every eval** | [−0.09, +0.04] |
| `up_blocks[1:4]` | 1.88M | −0.86 | −0.87 … −0.84 | **0/3 every eval** | [−0.06, +0.10] |

Pixel `mad_wrist` stayed ~0.025 = baseline (no increase). No forgetting, no memorization. Visual confirmation across all 3 cams (third/wrist/left): demo and flip rollouts near-identical (mean|diff| 0.016–0.044; one outlier traj13-cam2=0.137 was scene/arm drift, not gripper-following).

## Plots
<!-- side-by-side demo|flip|diff GIFs in results/prompt_following/allviews/ ; wrist H.264 in results/prompt_following/wrist_h264_*.mp4 -->

## Conclusion
**FREEDOM-DEFICIT FALSIFIED — the bottleneck is the LOSS, not output-side freedom.** Adding output-side generative freedom (two escalating LoRA scopes, 1.5M→1.88M params) + plain reconstruction loss induces **zero** pixel-level gripper command-following on held-out inits (`follow_flip_corr` stuck at ≈−0.86, `follow_rate=0` at every checkpoint, PSNR flat). The mechanism: at training time the demo gripper is predictable from visual context (visual→gripper shortcut, [[2026-05-191e7h-h1c-aux-alone-not-command]] / [[2026-05-i4ptty-h1d-dropout-removes-shortcut]]), so plain recon loss gives the command channel ~zero gradient **even with capacity AND freedom**. This is the **first PIXEL-level (decoded-video, held-out) confirmation** of gripper-blindness — all prior nodes measured only feature space. Re-suppression ([[2026-05-7sm4oh-lora-lambda-sweep-gripper-specific]] / [[2026-05-ud2vlq-cross-attn-lora-unet]]) is thus a **symptom of the loss**, not the frozen weights. Next: a counterfactual / transition-supervised loss that explicitly penalizes command-disagreement (train on flipped commands with a divergence target), which is the only thing that can put gradient on the command channel.

## Next directions
- [ ] Child node: **counterfactual command loss** — train on (demo, flip) pairs with an explicit term forcing the flip rollout's gripper region to diverge in the commanded direction (the only way to give the command channel gradient under the visual shortcut).
- [ ] Optional control: full unfreeze of `up_blocks[1:4]` (freedom ceiling) to close the "not enough freedom" objection definitively — expected flat / onset of forgetting.
- [ ] Sharpen the openness proxy with a true gripper ROI (vs current GT-template) for a cleaner command-following scalar.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
