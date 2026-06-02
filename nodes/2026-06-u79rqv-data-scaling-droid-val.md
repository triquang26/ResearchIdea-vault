---
id: u79rqv
slug: data-scaling-droid-val
type: experiment
status: active
hypothesis: |
  The whole project used droid_subset_100 (only ~9 active-gripper trajs). The per-init gripper
  sign-failure / "blindness wall" (held-out traj13 sign-inverted, rate 0/3, 12 methods plateaued)
  may be a GENERALIZATION failure from data-starvation, NOT an architectural wall of the frozen
  UNet (user's hypothesis: Ctrl-World base was trained on lots of DROID -> the prior is strong;
  our FIX was starved). Test: scale the active-gripper training set ~5-10x with REAL DROID data,
  re-train the gjcujd output-slice + signed-steer, and check whether held-out following becomes
  SIGN-CONSISTENT (box>0 on many held-out) vs the per-init inversion on 3 trajs. Decisive: if more
  data -> consistent following, the wall was data-starvation; if still per-init / unstable, architectural.
parents: ["[[2026-06-gjcujd-unfreeze-thin-output]]", "[[2026-05-d3ytta-root-cause-learned-invariance]]"]
links: ["[[2026-06-5x1tps-cfg-amplification]]"]
github-repo: null
github-branch: exp/itlzrc-gated-residual
github-commit: 416c4a4
date-created: 2026-06-02
date-started: 2026-06-02
date-completed: null
tags: [data-scaling, droid-val, generalization, gripper, infra]
metrics:
  active_trajs_before: 9
  active_trajs_after: 85
  transition_fraction_before: 0.20
  transition_fraction_after: 0.36
  gjcujd_lr1e4_box_s200: -0.16
  gjcujd_lr1e4_rate_s200: 0.30
  gjcujd_lr1e4_psnr_delta_s200: -10.66
  baseline_box: -0.71
---

# u79rqv — data-scaling-droid-val

## Hypothesis
(see frontmatter) Is the gripper per-init sign-failure a data-starvation generalization failure
(fixable with more DROID data) or an architectural wall of the frozen UNet?

## Parents
- [[2026-06-gjcujd-unfreeze-thin-output]]
- [[2026-05-d3ytta-root-cause-learned-invariance]]

## Method
**Data infra (new, reusable):** the local `droid_subset_100` had only ~9 active-gripper trajs. Found
`yilin-wu/droid_val` on HF (the Ctrl-World author's val set): ~1000 raw 3-cam DROID videos (192x960 =
3x[192x320]) + full DROID annotations with `states[:,6]`=gripper. (Two other HF sets — `huiliu1314/
droid-latent-shards...` = Wan-16ch VAE, `yilin-wu/world_model_data_preprocessed_ours` = SD3 VAE —
were VAE-INCOMPATIBLE with our SVD Ctrl-World 4-ch and discarded.) `scripts/extract_droid_val_svd.py`:
downloads each active traj's video, TRIMS a 64-frame window around the gripper transition (so the
loader's default start_idx=0 window captures the open<->close motion), splits the 3 cams, SVD-encodes
each with our `model.pipeline.vae` (mirroring extract_latent.py) -> `data/droid_val_svd/` in the
droid_subset_100 schema, loadable by `DroidSubsetLoader` unchanged. Extracted **85 active-gripper
trajs** (gripper span >=0.35 on states[:,6]); verified a held-out traj loads with gripper spanning
0.0->0.934 in-window. `train_prompt_following.py` made env-overridable (DROID_DATA/ACTIVE/HELDOUT/PASSIVE).

**Run:** `train_rollout_gated.py --clean-roi --lora-encoder --unfreeze-output --output-lr 1e-4
--lam-steer 2.0` (= the gjcujd recipe) on **30 active / 10 held-out** droid_val trajs (vs 6/3 before).

## Results
**FOLLOWING IS DATA-LIMITED (the user was right on the following axis).** On-policy refresh
transition_fraction rose 0.20 -> **0.36** (droid_val is richer in gripper motion). At s200:

| | box (held-out) | rate | PSNR Δ |
|---|---|---|---|
| baseline (frozen) | −0.71 | — | — |
| droid_subset (9 trajs, gjcujd) | ~−0.6 plateau | 0/3 | −1.5 |
| **droid_val (30 trajs, gjcujd) s200** | **−0.16** | **3/10** | **−10.66** |

Held-out box jumped −0.71 -> **−0.16** (+0.55) and **3/10 held-out crossed >0** (vs 0/3 on the small
set) — a large, real following gain from data. So the per-init sign-failure was substantially a
**generalization failure from ~9-traj starvation**, NOT purely architectural.

**BUT PSNR COLLAPSED −10.66 dB** (recon blew up 0.27->1.8): at output-lr 1e-4 the stronger gradient
from 30 trajs over-drives the unfrozen output slice -> instability (tunable, not architectural).

**lr tradeoff (data + B2 preserve-anchor, the PSNR-protected variant `dscale_b2`):**

| output-lr | box (held-out) | rate | PSNR Δ | recon |
|---|---|---|---|---|
| 1e-4 (no anchor) | −0.16 (s200) | 3/10 | **−10.66 crash** | blows up 1.8 |
| 1e-5 + B2 anchor | −0.54 → −0.50 (s200→400, plateau) | 1-2/10 | **+0.08 / −0.08 preserved** | stable 0.08-0.21 |
| 3e-5 + B2 anchor | (running) | — | — | — |

So with data: lr 1e-5 gives MODEST but STABLE following (box −0.71→−0.50, +0.21 over baseline) at
**preserved PSNR (Δ±0.08)** — the FIRST following-with-preserved-quality of the whole project (the
9-traj set never did this). But low-lr plateaus ~−0.50 (too conservative). Intermediate lr 3e-5 testing.

**Demo caveat (box vs sep disagree — the deeper gap):** the dscale_b2 adapter on held-out traj 10033
(box +0.55) renders constant-cmd sep = cam0 −0.73 / cam1 +0.12 / cam2 +7.08 — per-cam INCONSISTENT.
The held-out `follow_flip_corr_box` (flip-TRAJECTORY temporal corr) improves, but the constant-command
ABSOLUTE-state sep does NOT consistently. ⇒ the model follows gripper TRANSITIONS (temporal dynamics)
better with data, but ABSOLUTE open/close state rendering is still not clean — the box/sep split seen
all session. Real control needs absolute state.

## Plots
<!-- results/dscale_demo/10033_cam{0,1,2}_dscale_b2.mp4 (PSNR-preserved, per-cam inconsistent) -->

## Conclusion
**PARTIAL POSITIVE — the user's data hypothesis is CONFIRMED on the following axis.** Scaling active-
gripper data ~5x (9->30 trajs) lifts held-out following (box −0.71->−0.16 at lr 1e-4; −0.50 stable at
lr 1e-5+anchor) and, with the B2 anchor, gives the project's FIRST following-with-PRESERVED-PSNR. So
the per-init "wall" was substantially DATA-STARVATION of the FIX (not purely the frozen UNet). BUT (1)
a lr/optimization tradeoff remains (1e-4 strong-but-crashes, 1e-5 stable-but-modest -> tune 3e-5 / more
data), and (2) the box-vs-sep / transition-vs-absolute-state gap persists -> following the gripper
DYNAMICS improves with data, absolute-state control does not yet. This REOPENS the project thesis: the
"gripper-blindness" headline was partly an artifact of the ~9-active-traj audit subset; with real DROID
data the WM CAN be pushed toward gripper-following at preserved quality.

## Conclusion-status

## Next directions
- [ ] dscale_b2 (lr 1e-5 + preserve-anchor): following + PSNR together on large data.
- [ ] If clean: scale to all 85 active + decode-to-pixel demo; this REOPENS the project thesis
      (blindness was partly a small-data artifact of the audit subset).
- [ ] Download more droid_val annotations (only 100/1052 fetched) for ~800 active trajs.
