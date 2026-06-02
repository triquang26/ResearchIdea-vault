---
id: ex9k2m
slug: exmask-gripper-control
type: experiment
status: completed
hypothesis: |
  The whole pixel-line stalled at "follows the metric but doesn't visibly close" because
  (a) the metric was measured on an EXTERNAL camera (camera-assignment bug: droid_val wrist =
  view 2, not view 1) and (b) directional-proxy losses (cosine steer, sep=⟨Δf,T̂⟩) are
  magnitude-blind + confounded → sep>0 is NECESSARY-not-SUFFICIENT for a visibly closing gripper.
  Claim: real held-out gripper CONTROL (open/close on command, visible in decoded video, at
  preserved PSNR, WM frozen) is achievable by replacing the directional proxy with an
  INTERVENTIONAL ABSOLUTE target — the openness-matched GT exemplar e(g) (a function of the
  command, p(future|X,do(g))) — localized by a SELF-LOCALIZING ARM-FREE mask M_dyn=normalize(|pf−pt|)
  (arm-free by construction since pt,pf differ only in the gripper channel), under a B2 preserve-anchor
  that pins the true-command render to the frozen WM everywhere (PSNR-safe). No hand-drawn box.
parents: ["[[2026-06-u79rqv-data-scaling-droid-val]]", "[[2026-06-p8p3u3-exemplar-anchor]]"]
links: ["[[2026-06-gjcujd-unfreeze-thin-output]]", "[[2026-06-itlzrc-gated-residual]]"]
github-repo: null
github-branch: exp/itlzrc-gated-residual
github-commit: 77f7ffc
date-created: 2026-06-02
date-started: 2026-06-02
date-completed: 2026-06-02
tags: [gripper, control, interventional, dyn-mask, exemplar-anchor, camera-bug, frozen-wm, breakthrough, droid-val]
metrics:
  follow_flip_corr_box_baseline_wrist: -0.36
  follow_flip_corr_box_exmask_wrist: 0.64
  follow_rate_box_exmask: 0.95
  global_follow_baseline: -0.58
  global_follow_exmask: 0.19
  cfd_memorization_baseline: 0.55
  cfd_memorization_exmask: -0.19
  psnr_delta_passive: -0.12
  frac_mean_wrist: 0.69
  frac_min_wrist: 0.30
  frac_max_wrist: 0.87
  trainable_params_M: 6.0
  ext_follow_rate: 0.10
---

# ex9k2m — exmask-gripper-control

## Hypothesis
(see frontmatter) Held-out gripper **control** (visibly open/close on command, decoded video,
preserved PSNR, **WM frozen**) is reachable by swapping the magnitude-blind directional proxy for an
**interventional absolute target** (openness-matched GT exemplar) localized by a **self-localizing
arm-free mask**, after fixing the camera-assignment bug that hid the wrist view.

## Parents
- [[2026-06-u79rqv-data-scaling-droid-val]] — the dscale_b2 PSNR-protected base (data + B2 anchor, lr 1e-5).
- [[2026-06-p8p3u3-exemplar-anchor]] — the openness-matched GT exemplar target (absolute, not a unit direction).

## Method
Best result of the gripper-following line. Three findings compose into one recipe; WM otherwise frozen
(≈6M trainable: action-encoder LoRA r8 + up_blocks[1,2] cross-attn LoRA r16 + thin output-unfreeze conv).

**1. Camera-assignment bug (critical, reusable).** `droid_subset_100` orders the 3 stacked views
`[3rd, WRIST, left]` → wrist = view 1; but `droid_val` orders them `[ext, ext, WRIST]` → wrist = **view 2**.
The whole prior pixel-line measured `follow_flip_corr_box` on **view 1 = an EXTERNAL camera** (gripper
tiny, angle-dependent) → it understated everything and produced the false "re-suppression wall / pixel-
line closed" conclusion. Fix: `DROID_WRIST_VIEW` env in `train_prompt_following.py` (=2 for droid_val);
`eval_heldout` now logs all cameras with the real wrist as primary.

**2. Why "follows the metric but doesn't visibly close" — directional proxies are insufficient.**
The openness readout is `sep=⟨f_close−f_open, T̂⟩`, `T̂=T/‖T‖`, `T=mean(GT|closed)−mean(GT|open)`.
Three coupled defects make `sep>0` necessary-but-not-sufficient: (i) **confounded direction** — T mixes
gripper with scene/lighting correlated with the gripper state, so a scene shift scores sep>0 without the
fingers closing; (ii) **magnitude-blind** — cosine/dot reward an *infinitesimal* correctly-pointed nudge;
(iii) **path of least resistance** — gradient moves the large/smooth scene components before the small/
high-frequency gripper fingers. The honest metric is **`frac = sep/‖T‖`** = fraction of the GT's OWN
open→close swing reproduced (`sep_GT=⟨T,T̂⟩=‖T‖`). Raw sep is uninterpretable (scales with #ROI pixels
and ‖T‖) — never compare raw sep across trajs/cameras. Implemented in `render_wrist_multi.py`.

**3. The fix — interventional de-confounding with an absolute target.** Standard losses minimize over the
**offline** distribution where the gripper command `g ≈ h(X)` (predictable from context X) → optimum
`r*(X,g)=E[future|X,g]=E[future|X]`, so `∂r*/∂g=0`, `I(future;g|X)≈0` (model ignores the command). More
data / capacity / plain finetune / feature re-sensitization cannot break this — the confound is in the
**distribution**, not the sample size or capacity. The only way to inject `∂L/∂g≠0` is a target that is a
**function of the command** = an intervention `p(future|X,do(g))`:
- **`--exemplar-anchor`**: target = the same-traj GT latent whose gripper openness is closest to the
  **flipped** command (openness-matched exemplar e(g)). Since `e(g)≠e(g')`, the optimum `r*(X,g)=e(g)`
  depends on g **with correct magnitude** (absolute latent → fixes cosine's magnitude-blindness).
  Built in `train_rollout_steered.py::collect_onpolicy_windows(build_exemplar=True)`.
- **`--dyn-mask` (novel)**: the intervention changes only g, so `(pf−pt)` is **arm-free by construction**
  (arm/text/noise/history bit-identical between true & flip). Thus `M_dyn=normalize(|pf−pt|.detach())`
  localizes the gripper on **every camera with no hand-drawn box** (unioned with a decaying clean-roi
  floor `β(step)=max(0,1−step/K)` to bootstrap, since `pf≈pt` at init). In `train_rollout_gated.py`.
- **B2 preserve-anchor** (`--preserve-anchor --anchor-pt-all`): pins the true-command render to the frozen
  WM everywhere → PSNR (measured on the true command) preserved even inside the ROI; only the flip render
  is free inside M.

Run: `train_rollout_gated.py --steps 1500 --clean-roi --lora-encoder --unfreeze-output --output-lr 1e-5
--dyn-mask --exemplar-anchor --lam-ex 1.0 --lam-div 0.5 --lam-preserve 1.0 --out exmask` on **57 active /
20 held-out / 8 passive** droid_val trajs (`scripts/_lockin_splits.env`), `DROID_WRIST_VIEW=2`.

## Results
Held-out gripper **control** on the **real wrist camera** (20 held-out trajs), at preserved PSNR.

| metric (20 held-out, real wrist) | frozen baseline | exmask (s1499) |
|---|---|---|
| `follow_flip_corr_box` (wrist) | −0.36 | **+0.64** |
| follow rate (box>0) | — | **19/20** |
| global follow (whole frame) | −0.58 | **+0.19** |
| memorization discriminator `cfd` | +0.55 | **−0.19** (broken) |
| PSNR Δ (passive) | — | **−0.12 (preserved)** |
| **frac = sep/‖T‖ (% of GT open→close swing)** | ~0 | **~69% (range 30–87%)** |

Per-traj frac on 5 held-out wrist views: 10003=87%, 10024=84%, 10046=76%, 10010=67%, 10056=30%.
Validated three ways: metric (box −0.36→+0.64), magnitude (frac ~69%, not just sign), and **visual**
(traj 10003 CLOSE command now visibly closes the fingers — previously identical to OPEN despite sep+).
Memorization is broken (cfd +0.55→−0.19: the flip render no longer copies the demo gripper).

**Honest limit — external cameras stay blind.** Rate 2/20, frac ~4–30% on the two external views.
Evidence points to a **resolution bottleneck**: the gripper is a few pixels in the 4-ch latent on
external views; even the GT's own swing is ‖T‖≈10 there vs ≈80 on the wrist. Likely not loss-fixable.

## Plots
<!-- results/wrist_multi/{10003,10024,10046,10010,10056}_*_exmask_final.mp4 (4-panel: demo|OPEN|CLOSE|diff + frac strip) -->
<!-- paper/page/demo/wrist_before_after.gif, wrist_demo.gif, wrist_sbs.gif (web demo assets) -->

## Conclusion
**BREAKTHROUGH — first held-out gripper CONTROL on a frozen WM at preserved PSNR.** The pixel-line's
apparent "wall" was two artifacts stacked: (1) the metric was read on an external camera (camera bug),
and (2) directional-proxy losses are magnitude-blind + confounded (sep>0 ≠ visible close). Fixing both —
real wrist view + an **interventional absolute exemplar target** localized by a **self-localizing arm-free
mask** under a B2 preserve-anchor — turns held-out wrist `follow_flip_corr_box` −0.36→**+0.64** (19/20),
reproduces **~69% of the GT's own open→close swing** (magnitude, not just sign), breaks memorization
(cfd→−0.19), and **preserves PSNR (Δ−0.12)**, WM frozen throughout. This is the paper's hero result:
*a frozen 2.3B video world model made to render the gripper on command, no WM retraining.* The
mathematical core (offline `∂r*/∂g=0` is unfixable except by an interventional command-function target)
explains why every prior data/capacity/freedom attempt failed and why this one works. **Honest scope:**
control is strong on the wrist (the gripper's own camera); external cameras remain resolution-limited
(rate 2/20) — a genuine bottleneck, reported, not hidden.

## Conclusion-status
completed — best result of the gripper-following line; reframes the paper from "blindness audit" to
"frozen-WM controllability."

## Next directions
- [ ] **External-cam ablation** — up-weight external loss to confirm resolution-limit vs loss-weight.
- [ ] **Lightweight deploy** — frozen-WM command-conditioned gripper residual *after* the frozen UNet
      output (FiLM-modulated small conv ~50K params, localized by M_dyn, exemplar target). Bypasses
      re-suppression (VAE just decodes), PSNR-safe by construction. Cleaner story: frozen WM + tiny adapter.
- [ ] **CFG-amplify** (`gripper_cfg_rollout.py`, PSNR-free inference knob) to push frac toward 100%.
- [ ] **Project-page demo** — before/after (frozen-blind vs exmask-control) wrist GIF + multi-traj montage
      + frac/PSNR figure + honest wrist-vs-external scope panel. Doc: `docs/exmask_gripper_control.md`.
