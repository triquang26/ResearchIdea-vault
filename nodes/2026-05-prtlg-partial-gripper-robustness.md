---
id: prtlg
slug: partial-gripper-robustness
type: experiment
status: completed
hypothesis: |
  GDA V2 (NullSpace Amplifier) is robust to partial gripper perturbations beyond binary flip.
  Gaussian noise perturbations (sigma=0.10, 0.30) and half-interpolation should all yield
  rank_acc=1.0, confirming that V2 detects gripper-space direction regardless of perturbation magnitude.
parents:
- "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
links:
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- partial-perturbation
- robustness
- gda-v2
- pass
metrics:
  gripper_flip_rank_acc: 1.0
  gaussian_010_rank_acc: 1.0
  gaussian_030_rank_acc: 1.0
  interp_rank_acc: 1.0
  verdict: PASS
---

## Hypothesis

GDA V2 (NullSpace Amplifier) is robust to partial gripper perturbations beyond binary flip.
Gaussian noise perturbations (sigma=0.10, 0.30) and half-interpolation should all yield
rank_acc=1.0, confirming that V2 detects gripper-space direction regardless of perturbation magnitude.

## Motivation

Previous experiments established V2 NullSpace rank_acc=1.0 on binary gripper flip (open→closed,
closed→open). However, real robot scenarios involve partial gripper states — partially open,
slight tremor, interpolated transitions. If V2 fails on partial perturbations, its applicability
as a diagnostic tool is limited. If it succeeds, this strengthens the claim that gripper blindness
is a robust, stable property of the feature space.

## Method

Four perturbation conditions applied to gripper action dimension:
1. **binary_flip**: `gripper_cmd_flip = 1 - gripper_cmd_demo` (standard binary flip)
2. **gaussian_010**: `gripper_cmd_perturb = gripper_cmd_demo + N(0, 0.10)` clipped to [0,1]
3. **gaussian_030**: `gripper_cmd_perturb = gripper_cmd_demo + N(0, 0.30)` clipped to [0,1]
4. **half_interp**: `gripper_cmd_perturb = 0.5 * gripper_cmd_demo + 0.5 * gripper_cmd_flip`
   (halfway between demo and full flip)

V2 NullSpace projection applied identically for all conditions. rank_acc evaluated on 5-fold CV.

## Pre-registered Pass/Fail Threshold

- **PASS**: rank_acc=1.0 for all 4 conditions
- **PARTIAL**: rank_acc=1.0 for binary + gaussian_010, degrades at gaussian_030 or half_interp
- **FAIL**: rank_acc < 1.0 for binary flip (regression from baseline)

## Results

| Condition | rank_acc |
|-----------|----------|
| binary_flip | 1.0 |
| gaussian_010 | 1.0 |
| gaussian_030 | 1.0 |
| half_interp | 1.0 |

**All conditions: rank_acc=1.0.** V2 NullSpace is perfectly robust across all perturbation types.

## Analysis

The result confirms that:
1. Gripper blindness is not threshold-dependent — it holds for continuous perturbations
2. V2 NullSpace is a reliable diagnostic regardless of perturbation magnitude
3. The gripper direction vector in feature space is stable enough that even 30% Gaussian
   noise on the gripper command produces reliably distinguishable features

The half-interpolation result is particularly notable: even a 50% partial flip (halfway between
demo and full flip) produces rank_acc=1.0, meaning V2 can detect even weak gripper changes.
This implies the gripper subspace in feature space is well-separated, which paradoxically
makes the blindness more severe (the WM ignores a clearly-encodable signal).

## Implication for Paper

The robustness result strengthens the audit contribution:
- The GDA V2 diagnostic tool is not brittle
- Gripper blindness is not a threshold artifact but a fundamental property
- This supports the claim that Ctrl-World's gripper conditioning is systematically absent

## Conclusion

PASS. GDA V2 rank_acc=1.0 for all 4 perturbation conditions: binary flip, Gaussian sigma=0.10,
Gaussian sigma=0.30, and half-interpolation. V2 NullSpace is robust to partial gripper
perturbations — gripper blindness is a stable, magnitude-independent property of Ctrl-World features.
