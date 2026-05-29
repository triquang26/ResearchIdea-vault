---
id: j4wrist
slug: no-wrist-camera-probe
type: experiment
status: active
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
date-completed: null
tags:
- no-wrist
- camera-ablation
- gripper-blindness
- multiview
metrics:
  full_3cam_cos: 0.998
  target_no_wrist_cos_lt: 0.990
  n_cameras_original: 3
  n_cameras_ablated: 2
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

*Not run yet.*

## Conclusion

*Pending execution.*
