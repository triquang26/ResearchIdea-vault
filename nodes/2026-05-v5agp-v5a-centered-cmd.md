---
id: v5agp
slug: v5a-centered-cmd-projector
type: experiment
status: completed
hypothesis: |
  Centering the gripper_cmd scalar (subtracting 0.5 before passing to the projector)
  fixes the sign ambiguity problem in V5 GripperCmdProjector. The centered cmd gives
  opposite signs for open (cmd-0.5 > 0) vs closed (cmd-0.5 < 0), providing a
  discriminative signal that V5 lacked. V5a should match V2 NullSpace rank_acc=1.0.
parents:
- "[[2026-05-v5grp-gripper-cmd-projector]]"
links:
- to: "[[2026-05-v5grp-gripper-cmd-projector]]"
  relation: extends
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: contradicts
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- gripper-cmd-projector
- v5a
- centered
- fail
metrics:
  val_rank_acc_mean: 0.60
  val_rank_acc_ci_lo: 0.30
  val_rank_acc_ci_hi: 0.90
  val_cos_after_mean: -0.092
  verdict: FAIL
---

## Hypothesis

Centering the gripper_cmd scalar (subtracting 0.5 before passing to the projector)
fixes the sign ambiguity problem in V5 GripperCmdProjector. The centered cmd gives
opposite signs for open (cmd-0.5 > 0) vs closed (cmd-0.5 < 0), providing a
discriminative signal that V5 lacked. V5a should match V2 NullSpace rank_acc=1.0.

## Motivation

V5 failed (rank_acc=0.40) because cmd_demo and cmd_flip are both positive scalars
in [0,1]. The correction vector W * cmd pointed in the same direction for both,
providing only weak discriminative signal from the small difference (cmd_d - cmd_f ≈ 0.15).

V5a addresses this by centering: `cmd_centered = cmd - 0.5`, so:
- Open gripper: cmd_centered ≈ +0.35 → correction in +W direction
- Closed gripper: cmd_centered ≈ -0.35 → correction in -W direction

This should give opposite corrections for demo vs. flip, enabling separation.

## Method

- Architecture: `f_new = f + W × (gripper_cmd - 0.5)` where W is Linear(1, 1280, bias=False)
- Same training setup as V5: contrastive loss, 5-fold CV, 2000 steps, lr=1e-2, n_train=8
- Compare to V5 (rank_acc=0.40) and V2 NullSpace (rank_acc=1.0)

## Pre-registered Pass/Fail Threshold

- **PASS**: rank_acc >= 1.0 (5-fold CV) — matching V2 NullSpace
- **FAIL**: rank_acc < 0.85

## Results

### 5-Fold CV

| Metric | V5a (centered) | V5 (uncentered) | V2 NullSpace |
|--------|---------------|----------------|--------------|
| rank_acc (mean) | 0.60 | 0.40 | 1.0 |
| rank_acc [CI] | [0.30, 0.90] | [0.10, 0.70] | [1.0, 1.0] |
| cos_after (mean) | -0.092 | 0.837 | 0.937 |

V5a improves over V5 (0.60 vs 0.40) but falls far short of V2 (1.0). High variance (CI width=0.60)
indicates unstable training across folds.

**Note**: cos_after_mean = -0.092 indicates the model is over-rotating — training loss drives
cos → -1 on train set, causing negative generalisation to val. The optimizer finds a degenerate
solution that collapses feature similarity on training pairs but fails to generalise.

## Root Cause of Failure

Centering helps (0.40 → 0.60) but does not solve the fundamental problem:

1. **Trajectory heterogeneity**: d_g (gripper direction in feature space) varies across
   trajectories. A single global W cannot serve all trajectories simultaneously.
2. **Over-rotation**: W learned from cosine minimization over-rotates features
   (train cos → -0.11). The model memorises training pairs rather than learning a
   generalizable projection.
3. **Single W limitation**: V2 NullSpace computes a trajectory-specific null space projection,
   adapting to each trajectory's gripper direction. V5a uses one fixed W for all trajectories.

## Implication

The V5 family (gripper_cmd projector) is architecturally limited. Trajectory-heterogeneous
d_g requires either:
- Trajectory-conditioned W (per-trajectory adaptation) — increases inference complexity
- V2's explicit null-space approach (requires label, but generalises perfectly)

The right conclusion is that deployment-realistic gripper correction (no label, no pair identity)
requires a fundamentally different approach than a global linear map.

## Conclusion

V5a GripperCmdProjector (centered cmd): FAIL. rank_acc=0.60 [0.30, 0.90]. Not better than V5
in a meaningful way; still far below V2 NullSpace (rank_acc=1.0). Root cause: d_g is
trajectory-heterogeneous (single global W cannot serve all trajs). W learned from cosine
minimization over-rotates features (train cos → -0.11). Weight surgery inapplicable pattern
repeats here: the inductive bias of V5a is incompatible with trajectory-variable gripper direction.
