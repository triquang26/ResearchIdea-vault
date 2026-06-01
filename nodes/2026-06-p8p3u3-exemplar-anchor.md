---
id: p8p3u3
slug: exemplar-anchor
type: experiment
status: active
hypothesis: |
  Two diagnosis workflows + the CFG experiment (5x1tps) converge: the gripper follows but renders FAINT/GHOSTED
  and SIGN-UNSTABLE because the flipped-command prediction pf is supervised INSIDE the gripper ROI ONLY by
  magnitude-blind COSINE terms (div + steer) toward a rank-1, low-frequency mean-difference direction
  d = mean(GT|g-hi) - mean(GT|g-lo) — with NO appearance/L2 target on pf (loss_preserve uses (1-M) so pf has
  zero L2 inside ROI; recon is on pt only). Cosine is scale-invariant (faint edit scores the same as full
  contrast) and d captures only ~20% of real gripper variance (can't encode high-freq edges). The VAE-defocus
  hypothesis is FALSIFIED (commanded latent decodes as sharply as the demo — it is faintness, not blur). FIX:
  give pf a REAL, sharp, command-correct target inside the ROI = the same-traj GT latent whose gripper openness
  is closest to the FLIPPED command value (the active trajs naturally open<->close, so both states exist as real
  GT). loss_exemplar = lam_ex * ||pf - e_t||^2 * M, replacing the cosine steer; keep B2 pt-anchor for PSNR.
  Predict: SHARP (gripper-ROI Laplacian-var ratio -> GT), DIRECTIONAL (follow_flip_corr_box crosses >0, sep
  monotone + correct sign on both trajs), PSNR preserved (pt L2-pinned). Goal: control gripper + quality unchanged.
parents: ["[[2026-06-itlzrc-gated-residual]]"]
links: ["[[2026-06-5x1tps-cfg-amplification]]", "[[2026-05-d3ytta-root-cause-learned-invariance]]"]
github-repo: null
github-branch: exp/itlzrc-gated-residual
github-commit: 7d919a1
date-created: 2026-06-02
date-started: 2026-06-02
date-completed: null
tags: [exemplar, retrieval, real-target, signed-supervision, sharp-following, video-gen-recipe]
metrics:
  smoke_exemplar_term: 0.0548
  smoke_retrieval_dgap_max: 0.093
  smoke_psnr_delta: -0.12
---

# p8p3u3 — exemplar-anchor

## Hypothesis
(see frontmatter) Replace the magnitude-blind cosine steering (toward a rank-1 mean-difference direction, no
appearance target) with a REAL openness-matched GT latent as an L2 target on the flipped prediction pf inside
the gripper ROI -> sharp + sign-correct following at preserved PSNR.

## Parents
- [[2026-06-itlzrc-gated-residual]]

## Method
`scripts/train_rollout_gated.py --exemplar-anchor --lam-ex` (+ exemplar construction in
`scripts/train_rollout_steered.py collect_onpolicy_windows(build_exemplar=True)`). Per future frame t, retrieve
the same-traj GT latent `e_t = stack_views_latent(s.full_latents, j*)` where `j* = argmin_j |g_lat[j] - g_flip_t|`,
`g_flip_t = (g_open+g_close) - g_demo_t`, `g_lat = s.full_eef[:nlat, GRIP]`. Loss =
recon(pt->GT) + lam_preserve*preserve(pt->frozen all + pf->frozen outside ROI) + lam_ex*||pf-e_t||^2*M
+ lam_div*div(small sign helper); **loss_steer DROPPED**. Builds on B2 (--preserve-anchor --anchor-pt-all),
output slice + LoRA, output-lr 1e-4. Eval/select follow_flip_corr_box; PSNR passive; + render demo_following sep
+ gripper-ROI Laplacian sharpness. Smoke verified: exemplar term 0.055>0, retrieval g_lat[j*]≈g_flip_t (|Δ|≤0.09,
rmse(e_t,true)=0.52-0.60 = non-trivial), PSNR Δ-0.12.

## Results
<RUNNING — fill at /exp-record>

## Plots
<!-- demos: results/itlzrc_exemplar_demo/ -->

## Conclusion
<RUNNING>

## Next directions
- [ ] If directional but not universal: layer CFG amplification (5x1tps) at eval; sweep lam_ex.
- [ ] If exemplar memorizes per-traj: add cross-traj exemplar bank / same-init paired counterfactual.
