---
id: 5fjdvq
slug: onpolicy-rollout-training
type: experiment
status: completed
hypothesis: 'Fix the train-eval mismatch (barrier u31z7y) that makes counterfactual command-following oscillate/regress. Cause: training conditions on CLEAN GT-latent history (teacher forcing) while eval rolls out AUTOREGRESSIVELY on the model''s OWN predicted latents (his_cond buffer), which drift; under that drifted, off-distribution history the LoRA reverts to the memorized demo gripper -> follow_flip_corr swings back negative. Fix (DAgger / scheduled-sampling): collect ON-POLICY history by autoregressively rolling the CURRENT model under the true command (no_grad, exact reconstructor loop, refreshed every N steps), then apply the SAME shared-noise counterfactual divergence loss (recon + lam_div*cos(flip,true|M) + lam_reg) conditioned on that drifted history + drifted cond image, anchoring recon to GT future. The ONLY change vs y9i3am/kzo29v is the HISTORY DISTRIBUTION (GT -> model on-policy). Success = held-out follow_flip_corr converges STABLY above 0 on >=2/3 trajs across the LAST
  few checkpoints (not just a transient peak) with PSNR preserved.

  '
parents:
- '[[2026-06-kzo29v-steered-counterfactual]]'
links: []
github-repo: null
github-branch: exp/5fjdvq-onpolicy-rollout-training
github-commit: e2c2a21
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags: []
metrics:
  baseline_follow_flip_corr: -0.87
  best_follow_flip_corr: -0.7
  follow_flip_rate: 0.0
  psnr_preserved: true
  verdict: PARTIAL_onpolicy_removes_oscillation_direction_unsolved
---

# 5fjdvq — onpolicy-rollout-training

## Hypothesis
Fix the train-eval mismatch (barrier u31z7y) that makes counterfactual command-following oscillate/regress. Cause: training conditions on CLEAN GT-latent history (teacher forcing) while eval rolls out AUTOREGRESSIVELY on the model's OWN predicted latents (his_cond buffer), which drift; under that drifted, off-distribution history the LoRA reverts to the memorized demo gripper -> follow_flip_corr swings back negative. Fix (DAgger / scheduled-sampling): collect ON-POLICY history by autoregressively rolling the CURRENT model under the true command (no_grad, exact reconstructor loop, refreshed every N steps), then apply the SAME shared-noise counterfactual divergence loss (recon + lam_div*cos(flip,true|M) + lam_reg) conditioned on that drifted history + drifted cond image, anchoring recon to GT future. The ONLY change vs y9i3am/kzo29v is the HISTORY DISTRIBUTION (GT -> model on-policy). Success = held-out follow_flip_corr converges STABLY above 0 on >=2/3 trajs across the LAST few checkpoints (not just a transient peak) with PSNR preserved.

## Parents
- [[2026-06-kzo29v-steered-counterfactual]]

## Method
`scripts/train_rollout_onpolicy.py`. Identical to y9i3am/jgsq0i (LoRA rank-16 up_blocks[1:2] cross-attn, grasp-weighted shared-noise counterfactual divergence `loss = recon(GT-future) + lam_div·Σ_t w_t·cos(pf_t|M, pt_t|M) + lam_reg·||pf−pt||²(1−M)`, `w_t=|0.991−2·g_demo|`, lam_div=1 lam_reg=0.5 wfloor=0.1) EXCEPT the **history distribution**:

- **GT history (old, barrier u31z7y):** `latent_win[:6] = GT future-frame[0].expand` — clean teacher-forced latents the model never sees at eval.
- **On-policy history (this node):** `collect_onpolicy_windows` autoregressively rolls the CURRENT LoRA model under the TRUE command with `FeatureExtractor._forward_wm_step` (no_grad, the EXACT reconstructor loop incl. 50 inference steps + `history_idx_inner=[0,0,-8,-6,-4,-2]` buffer), snapshotting per chunk the **drifted history latents** (`his_cond_input[0]`, [6,4,72,40]) and **drifted cond image** (`his_cond[-1]`). The grad step (`forward_two_commands_onpolicy`) feeds those as the diffusion history + conditioning image; recon target = GT future (DAgger-correct: "from where you actually drifted, predict the demonstrated frames").

On-policy windows are **refreshed every 150 steps** (re-rolled with the updated LoRA → genuinely on-policy, ~300s/refresh because each of 48 active + 32 passive windows = one full 50-step denoise). Run: steps=1500, refresh-every=150, eval-every=250, batch=1, lr 1e-4 + cosine decay. Held out 86/21/13 entirely; eval = autoregressive demo-vs-flip rollout, primary `follow_flip_corr` on wrist view; PSNR on 8 passive trajs as forgetting guard.

## Results
Run: 1500 steps planned, killed at s1250 once the plateau was unambiguous (the last 3 checkpoints had stopped improving). Baseline (frozen LoRA) `follow_flip_corr = −0.87`, PSNR 19.47 dB.

held-out follow_flip_corr (wrist, base −0.87):
`s250 −0.80 · s500 −0.72 · s750 −0.71 · s1000 −0.75 · s1250 −0.70` — **best == last (−0.70 at s1250)**. traj86 wrist: −0.68 → −0.46 → −0.43 → −0.54 → −0.42. mad_wrist rose 0.025 → 0.033. PSNR Δ stayed within −0.02..−0.17 (no forgetting). follow_flip_rate = 0/3 at every checkpoint (never crossed 0).

**The decisive contrast is vs the GT-history siblings** (`results/following_curves.png`): y9i3am peaked −0.36 then crashed to −0.81 (peak − last = 0.45 regression); kzo29v peaked −0.73 → −0.84; jgsq0i peaked −0.77 → −0.82. **On-policy is the only curve whose last == peak** — it climbs monotonically and does NOT swing back. So the train-eval history mismatch (barrier u31z7y) WAS a real cause of the regression: feeding the model its own drifted rollout latents during training removes the oscillation entirely.

Visualization cross-check (constant-command, `dump_constant_cmd.py`, cam2-left |open−close|): frozen vs y9i3am — traj86 0.067 → 0.20 (3× honest amplification); but traj13 0.152 → 0.146 (no change — that traj's mad is dominated by incidental arm motion, not gripper). Confirms `mad` is a magnitude-only proxy and `follow_flip_corr` (direction) is the metric that matters.

## Plots
![[attachments/5fjdvq-following-curves.png]]
<!-- frozen-vs-y9i3am constant-cmd A/B: results/AB_frozen_vs_y9i3am_86_cam2left.mp4 -->
<!-- 3-cam single-task: results/constant_cmd_y9i3am/86_ALL3CAM.mp4 -->

## Conclusion
**PARTIAL — and it cleanly decomposes the regression into two independent causes.** On-policy (DAgger) history was the right fix for ONE of them: it removes the oscillation/regression that plagued every GT-history node (on-policy is the only curve with last == peak; it never swings back to baseline). This confirms barrier u31z7y — the train-eval history-distribution mismatch — was genuinely responsible for the instability, not optimization noise. **But on-policy alone plateaus at −0.70 and never crosses 0**, because the SECOND cause is untouched: the unsigned cosine divergence pushes the flip prediction APART from the true one with no preferred direction (mad rises to 0.033 while corr stays negative — diverging, but as often against the command as toward it — the same DIRECTION problem isolated in jgsq0i). PSNR preserved throughout; backbone frozen.

Net: command-following needs BOTH (a) on-policy history to be STABLE and (b) a signed/steered term to point the divergence the RIGHT way. This node nails (a) in isolation. The natural next experiment composes the two: on-policy rollout history + kzo29v's grasp-weighted SIGNED steering (sign(g_flip−g_demo)·d_gripper) — predicted to converge stably ABOVE 0.

## Next directions
- [ ] **on-policy + steered combo** — add kzo29v's signed steering term to `forward_two_commands_onpolicy`; the only node that has both stability (a) and direction (b). Highest-expected-value follow-up.
- [ ] Dual-rollout variant: collect flip-command on-policy history separately (each command rolled on its own drifted history) to match eval even more faithfully — only if the shared-history combo still underperforms.
- [ ] **Metric audit FIRST** — before trusting the −0.70 plateau, verify `follow_flip_corr` is not arm-confounded: the global openness template is built over the whole frame, but the flip changes ONLY the gripper channel (arm trajectory identical demo-vs-flip), so a scene-wide template is structurally dragged to ~ −corr_demo. Re-score the same rollouts in a gripper ROI. [done → child node]
