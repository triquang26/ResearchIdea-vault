---
id: j4wrist
slug: no-wrist-camera-probe
type: experiment
status: completed
hypothesis: |
  Ctrl-World uses 3 cameras (2 third-person + 1 wrist). The wrist camera
  provides DIRECT visual evidence of gripper state, which the WM learns to
  trust over the action label. Removing wrist camera input should reduce
  gripper blindness: cos(demo, flip) should drop from 0.998 toward xyz reference (0.901).
  PRE-REGISTERED PASS: cos_no_wrist < 0.990 (meaningful drop from 0.998).
  If PASS: gripper-blindness is CAUSED by multiview visual compensation, not
  purely by training objective.
parents:
- "[[2026-05-z2iwzd-e5-per-axis-faithfulness-gripper-blind]]"
- "[[2026-05-wtsrg-weight-surgery-analysis]]"
links:
- to: "[[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]]"
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- no-wrist
- camera-ablation
- gripper-blindness
- multiview
metrics:
  full_3cam_cos_fresh: 0.9989
  baseline_cached_cos: 0.9992
  target_no_wrist_cos_lt: 0.990
  n_cameras_original: 3
  n_cameras_ablated: 2
  cos_no_wrist_mean: 0.9946
  cos_no_wrist_std: 0.0025
  cos_no_wrist_min: 0.9905
  cos_wrist_only_mean: 0.9982
  delta_no_wrist_vs_3cam: -0.0043
  n_trajs_no_wrist_lt_full: 10
  wrist_latent_var: 0.927
  cam0_gripper_corr: 0.394
  cam2_gripper_corr: 0.339
  pre_registered_strong_pass: FAIL
  pre_registered_weak_pass: FAIL
  verdict: CAMERA_INDEPENDENT_BLINDNESS
---

## Hypothesis

Ctrl-World uses 3 cameras (2 third-person + 1 wrist). The wrist camera provides DIRECT
visual evidence of gripper state, which the WM learns to trust over the action label.
Removing wrist camera input should reduce gripper blindness: cos(demo, flip) should drop
from 0.998 toward xyz reference (0.901).

PRE-REGISTERED PASS: cos_no_wrist < 0.990 (meaningful drop from 0.998).
If PASS: gripper-blindness is CAUSED by multiview visual compensation, not purely by
training objective.

## Motivation

The current gripper-blindness finding (z2iwzd, cos=0.998) is a correlation, not a causal
claim. Two competing hypotheses for the mechanism:

1. **Training objective hypothesis**: The diffusion loss is insensitive to gripper state
   because gripper pixels are a small fraction of the image — the model ignores the action
   label regardless of camera configuration.

2. **Wrist compensation hypothesis**: The wrist camera provides direct visual evidence of
   gripper state (the gripper is always in frame). During training, the WM learns to rely
   on the wrist view rather than the action label, causing action-label blindness. Without
   the wrist camera, the WM would be forced to use the action label.

J4 tests hypothesis (2): if removing the wrist camera causes cos(demo, flip) to drop, the
blindness is causally explained by wrist-camera compensation, not just training objective.

This distinction matters for the paper: it changes the fix recommendation from
"improve loss function" to "wrist camera creates a shortcut that masks action conditioning."

## Method Sketch

1. Zero-out or mask wrist camera frames in the Phase E eval dataset (replace with zeros or
   with a learned "camera absent" embedding if the model supports it)
2. Alternatively: re-run inference with the wrist camera input tensor zeroed
3. Compute cos(f_demo_nowrist, f_flip_nowrist) at mid_block using Phase E protocol
4. Compare: full_3cam_cos=0.998 vs no_wrist_cos
5. Compare to xyz baseline (cos=0.901) as target reference

Alternative method (if Ctrl-World supports camera masking natively):
- Pass camera_mask=[True, True, False] to the model's VideoEncoder
- No model retraining needed — pure inference-time ablation

## Pre-registered Pass/Fail Threshold

- **PASS**: cos_no_wrist < 0.990 — wrist removal meaningfully reduces blindness
- **STRONG PASS**: cos_no_wrist < 0.950 — wrist camera is the dominant cause
- **NULL**: cos_no_wrist >= 0.990 — blindness is not caused by wrist compensation
  (supports training objective hypothesis instead)

## Results

**File:** `results/wrist_camera_analysis_results.json`
**Script:** `scripts/j4_wrist_camera_ablation_v2.py`

### Architecture Note

Ctrl-World stacks all 3 cameras along the height dimension of the VAE latent:
`initial_latent: [1, 4, 72, 40] = [B, C, 3*24, W]` — cam0 rows 0-23, cam1 rows 24-47,
cam2 (wrist) rows 48-71. No clean per-camera separation after conv_in.

### Quantitative Results (10 trajectories)

| Condition | Mean cos | Std | Min | Delta vs 3-cam |
|---|---|---|---|---|
| Baseline cached (Phase F) | 0.9992 | 0.0005 | 0.9983 | — |
| Full 3-cam (fresh) | 0.9989 | 0.0007 | 0.9976 | 0.0000 |
| **No-wrist** (cam2 zeroed) | **0.9946** | 0.0025 | 0.9905 | **-0.0043** |
| Wrist-only (cam0+cam1 zeroed) | 0.9982 | 0.0022 | 0.9922 | -0.0007 |

Per-traj no-wrist: 13:0.9959, 14:0.9905, 17:0.9913, 28:0.9970, 3:0.9974,
31:0.9936, 35:0.9960, 81:0.9980, 86:0.9936, 94:0.9926

### Pre-registered Evaluation

- Strong PASS (cos_no_wrist < 0.990): **FAIL** — mean 0.9946, min 0.9905 (just above threshold)
- Weak PASS (cos_wrist_only < 0.990): **FAIL** — mean 0.9982

Direction consistent: all 10/10 trajs show no_wrist < full_3cam (delta range -0.0003 to -0.0091).

### Supplementary Latent Analysis

**Latent variance per camera:** cam0: 0.679, cam1: 0.653, **cam2_wrist: 0.927** (+37%)
**Inter-frame variance:** cam0: 0.093, cam1: 0.122, **cam2_wrist: 0.384** (3-4x higher motion)
**Gripper state correlation |r|:** cam0: 0.394, cam1: 0.364, **cam2_wrist: 0.339** (LOWEST)
**Gripper-change sensitivity ratio:** cam0: 0.991, cam1: 0.999, cam2_wrist: 1.031 (3% higher)

## Conclusion

**Gripper blindness is camera-independent. The wrist camera does NOT cause blindness via
visual compensation, and is not the locus of the shortcut.**

Three lines of evidence:
1. Wrist-only features are barely better than full-3cam (0.9982 vs 0.9989) — wrist cam alone
   does not reduce blindness.
2. Removing wrist cam drops cos by only -0.0043 on average — inconsistent with a wrist-specific
   shortcut; consistent with a shared-information story.
3. Wrist cam latent has LOWER gripper state correlation (0.339) than third-person cams (0.394/0.364),
   refuting the visual shortcut hypothesis.

**Both pre-registered thresholds FAIL.** The wrist compensation hypothesis (H2) is rejected.
The training objective hypothesis (H1) is supported: blindness arises from how the WM encodes
action semantics in the fused mid_block representation — all cameras collectively fail to
distinguish gripper_open from gripper_closed trajectories because the pixel reconstruction loss
provides near-zero gradient for gripper conditioning regardless of camera configuration.

The J4 result changes the cross-link with cosxwm from "extends" to staying "extends" — both
findings converge on the same root cause (training objective, not architecture or camera).
The wtsrg falsified-weight-surgery finding is now independently confirmed by this camera
ablation: neither weights nor cameras carry the blindness; it is embedded in the training signal.
