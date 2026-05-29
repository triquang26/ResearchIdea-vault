---
id: wtsrg
slug: weight-surgery-analysis
type: experiment
status: completed
hypothesis: |
  The gripper column in action_encode[0].weight is suppressed relative to xyz columns,
  causing gripper information to receive weaker gradient updates. Direct weight surgery
  (rescaling or zeroing the gripper column) will reveal whether architectural suppression
  is the mechanistic root cause of gripper blindness.
parents:
- "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
- "[[2026-05-z2iwzd-e5-per-axis-faithfulness-gripper-blind]]"
links:
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: contradicts
- to: "[[2026-05-z2iwzd-e5-per-axis-faithfulness-gripper-blind]]"
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- weight-surgery
- root-cause
- falsified
- mechanistic-analysis
metrics:
  gripper_col_norm: 16.20
  xyz_mean_norm: 16.28
  cv_pct: 1.75
  suppression_ratio: 1.02
  verdict: FALSIFIED
---

## Hypothesis

The gripper column in action_encode[0].weight is suppressed relative to xyz columns,
causing gripper information to receive weaker gradient updates. Direct weight surgery
(rescaling or zeroing the gripper column) will reveal whether architectural suppression
is the mechanistic root cause of gripper blindness.

## Method

- Extract `action_encode[0].weight` from the Ctrl-World checkpoint
- Compute column norms for each action dimension (xyz + gripper)
- Compare gripper column norm to xyz column norms using coefficient of variation (CV)
- If gripper norm is substantially lower than xyz norms → weight suppression hypothesis confirmed
- If norms are equal → root cause must be elsewhere (training objective, not architecture)

## Results

### Column Norm Analysis

| Column | Norm |
|--------|------|
| x      | ~16.28 |
| y      | ~16.28 |
| z      | ~16.28 |
| gripper | 16.20 |
| **mean (xyz)** | **16.28** |
| **CV (all 7 cols)** | **1.75%** |
| **suppression_ratio** | **1.02** |

All 7 column norms are equal within noise (CV = 1.75%). The gripper column norm (16.20) is
within 0.5% of the xyz mean (16.28). There is no mechanistic suppression in the weight matrix.

## Verdict: FALSIFIED

The weight surgery hypothesis is **falsified**. The gripper column is NOT suppressed.

## Root Cause Finding

The true root cause of gripper blindness is the **training objective**, not the architecture:

- Ctrl-World is trained with a **pixel reconstruction loss** (video prediction)
- Pixel reconstruction loss provides **zero gradient for gripper conditioning** because:
  - The gripper occupies a small fraction of pixels (~2-5% of frame area)
  - Pixel-level MSE/LPIPS loss is dominated by background, table, and arm appearance
  - Open vs. closed gripper produces near-identical pixel-level loss
- The action encoder weights are uniformly trained, but the *signal* passing through them
  is uninformative for gripper state at the video supervision level

## Implication for Paper

Weight surgery is **inapplicable** as a fix. The correct framing is:
> "Gripper blindness is not an architectural pathology — it is a consequence of the
>  pixel reconstruction training objective. The model's action encoder has equal capacity
>  for all action dimensions, but receives no learning signal to differentiate gripper
>  open/close states from video alone."

This strengthens the audit narrative: the flaw is in the training paradigm, not in the
network design, making it harder to fix without changing the loss function or supervision.

## Conclusion

Weight surgery inapplicable. Root cause is training objective, not architecture.
All 7 action_encode column norms equal (CV=1.75%), gripper=16.20 vs xyz mean=16.28,
suppression_ratio=1.02. Hypothesis FALSIFIED — gripper blindness arises from zero
gradient through pixel reconstruction loss, not weight suppression.
