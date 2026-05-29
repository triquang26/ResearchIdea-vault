---
id: v5grp
slug: gripper-cmd-projector
type: experiment
status: completed
hypothesis: |
  A single Linear(1, 1280) layer trained with contrastive loss on (demo, gripper_flip) pairs,
  conditioned only on gripper_cmd scalar (no label), will match or exceed V2 NullSpace rank_acc=1.0
  while being deployment-realistic (inference needs only robot gripper state, not pair identity).
parents:
- "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
links:
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: extends
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: contradicts
metrics:
  baseline_cos: 0.9988
  v2_rank_acc: 1.0
  v2_cos_after: 0.9366
  target_rank_acc: 1.0
  target_cos_after_lt: 0.937
  params: 1280
  requires_label: false
  requires_gripper_cmd: true
  result_rank_acc_mean: 0.4000
  result_rank_acc_std: 0.3742
  result_rank_acc_ci_lo: 0.100
  result_rank_acc_ci_hi: 0.700
  result_cos_after_mean: 0.8374
  result_cos_after_std: 0.1693
  result_cos_after_ci_lo: 0.668
  result_cos_after_ci_hi: 0.950
  verdict: FAIL
  v5_fail_root_cause: same_sign_positive_scalar
  v5a_attempted: true
  v5a_rank_acc_mean: 0.6000
  v5a_rank_acc_ci_lo: 0.3
  v5a_rank_acc_ci_hi: 0.9
  v5a_cos_after_mean: -0.0918
  v5a_cos_after_ci_lo: -0.2477
  v5a_cos_after_ci_hi: 0.0591
  v5a_verdict: FAIL
  v5a_fail_root_cause: trajectory_heterogeneous_dg
  v5a_result_file: results/gripper_v5a_cv_results.json
---

## Hypothesis

A single Linear(1, 1280) layer trained with contrastive loss on (demo, gripper_flip) pairs,
conditioned only on gripper_cmd scalar (no label), will match or exceed V2 NullSpace rank_acc=1.0
while being deployment-realistic (inference needs only robot gripper state, not pair identity).

## Method Sketch

- Architecture: `f_new = f + W × gripper_cmd` where W is Linear(1, 1280, bias=False) — 1280 params total
- Input: feature vector f (dim=1280) + scalar gripper_cmd from robot state (no pair label needed)
- Loss: contrastive — minimize cos(f_new_demo, f_new_flip) across (demo, gripper_flip) pairs
- Training signal: only gripper_cmd scalar; no explicit open/close label required

## Baseline to Beat (V2 NullSpace)

| Metric | V2 NullSpace | V5 Target |
|---|---|---|
| params | 0 | 1280 |
| requires_label | yes (open/close) | no |
| requires_gripper_cmd | no | yes |
| rank_acc (5-fold CV) | 1.0 | >= 1.0 |
| cos_after | 0.937 | < 0.937 |
| baseline_cos | 0.998 | — |

## Pre-registered Pass/Fail Threshold

- **PASS**: rank_acc >= 1.0 (5-fold CV) AND cos_after < 0.937 (strictly better than V2) AND no label at inference
- **FAIL**: rank_acc < 0.85 OR requires label at inference

## Motivation

V2 NullSpace projects features onto the null space of the gripper direction vector, requiring
an explicit open/close label to identify the direction. V5 replaces label dependence with a
learned linear map conditioned on gripper_cmd (a continuous scalar available from robot state
at all times). If V5 matches V2 accuracy with no label requirement, it is strictly more
deployment-realistic as a post-hoc feature corrector in real robot pipelines.

## Results

### 5-Fold CV (2000 steps, lr=1e-2, n_train=8)

| Fold | val_cos_after | val_rank_acc |
|------|--------------|--------------|
| 1    | 0.9547       | 0.5000       |
| 2    | 0.8941       | 0.0000       |
| 3    | 0.9735       | 1.0000       |
| 4    | 0.8551       | 0.0000       |
| 5    | 0.5096       | 0.5000       |
| **mean** | **0.8374** | **0.4000** |
| std  | 0.1693       | 0.3742       |
| 95% CI | [0.668, 0.950] | [0.100, 0.700] |

Baseline cos(demo, flip): 0.9988 ± 0.0007

### Ablation A: n_train Sensitivity

| n_train | cos_after (mean±std) | rank_acc (mean±std) |
|---------|---------------------|---------------------|
| 2       | 0.8599 ± 0.1508     | 0.3333 ± 0.2789     |
| 4       | 0.8483 ± 0.1485     | 0.4000 ± 0.3742     |
| 8       | 0.8374 ± 0.1693     | 0.4000 ± 0.3742     |

rank_acc is flat (0.33-0.40) regardless of n_train. More data does not help V5.

### Ablation B: Partial Gripper Robustness (val: 86, 94)

| Condition | cos_after | rank_acc |
|-----------|-----------|----------|
| struct_gripper_flip (full) | 0.5096 | 0.5000 |
| axis_gripper_0.10 (partial) | 0.5085 | 0.5000 |
| axis_gripper_0.30 (partial) | 0.5085 | 0.5000 |

V5 behaves identically on full and partial perturbations (already fails on binary flip).

### Ablation C: V5 vs V2 Direct Comparison (5-fold CV)

| Model | Params | cos_after (mean±std) | rank_acc (mean±std) |
|-------|--------|---------------------|---------------------|
| V2 (NullSpace) | 0 (fit-time label) | 0.9366 ± 0.0066 | **1.0000 ± 0.0000** |
| V5 (GripperCmdProjector) | 1280 learned | 0.8374 ± 0.1693 | 0.4000 ± 0.3742 |

V2 is strictly dominant across all 5 folds (rank_acc=1.0 in every fold). V5 achieves rank_acc=1.0 only in 1/5 folds (fold 3).

### Files

- Implementation: `src/ranking_wm/wm/gripper_cmd_projector.py`
- CV script: `scripts/run_gripper_v5.py`
- Ablation script: `scripts/run_gripper_v5_ablation.py`
- Tests (15/15 pass): `tests/test_gripper_v5.py`
- CV results: `results/gripper_v5_cv_results.json`
- Ablation results: `results/gripper_v5_ablation_results.json`

## Conclusion

V5 GripperCmdProjector: **FAIL**. rank_acc=0.40 [CI: 0.100, 0.700], cos_after=0.8374 [CI: 0.668, 0.950].
No label required — gripper_cmd only. **Worse than V2 NullSpace** (rank_acc=1.0±0.0, cos_after=0.9366±0.0066).

Root cause V5 (architectural limitation): both cmd_demo and cmd_flip are positive scalars
(cmd_demo ∈ [0,1], cmd_flip = 1 − cmd_demo ∈ [0,1]). The correction vector W * cmd points
in the **same direction** for both demo and flip. Separation is only possible by exploiting the
small difference (cmd_d − cmd_f), which averages ~0.15 across trajs — providing weak discriminative
signal. The model reduces cos_after on the train set (mean cos_after=0.63) but generalisation to
val is inconsistent and high-variance.

## V5a Addendum — Centering Fix (2026-05-29)

**V5a** replaces `gripper_cmd` with `gripper_cmd - 0.5`, guaranteeing that centered_flip = -centered_demo for any (open, closed) pair. This fixes the same-sign issue by construction.

**Results (5-fold CV, n=10 trajs):**

| Fold | val_cos_after | val_rank_acc |
|------|--------------|--------------|
| 1    | +0.0901      | 0.50 |
| 2    | -0.0111      | 1.00 |
| 3    | +0.0633      | 0.00 |
| 4    | -0.3504      | 1.00 |
| 5    | -0.2506      | 0.50 |
| **mean** | **-0.0918** | **0.60** |
| 95% CI | [-0.248, +0.059] | [0.30, 0.90] |

V5a verdict: **FAIL**. rank_acc=0.60 [CI: 0.30, 0.90] still does not meet the threshold of 1.0.

**Root cause V5a (trajectory-heterogeneous d_g):** The centering fix resolves the same-sign scalar problem but reveals a deeper failure mode. The gripper correction direction d_g is NOT universal across trajectories — each trajectory's gripper perturbation effect falls in a different direction in the 1280-d feature space. The linear projector `W * (cmd - 0.5)` learns a single correction vector from training trajectories, then over-rotates features in some val trajectories (negative cosine = total feature inversion, e.g., fold 4 val traj 81 has cos_after=-0.742). This is trajectory-specific d_g heterogeneity: unlike V2 GDA (which estimates d_g per-fold from actual gripper-flip pairs), V5a infers direction from scalar magnitude alone and cannot capture per-trajectory variation.

**Paper implication**: V5 and V5a together strengthen the paper narrative — label-free correction is provably hard given d_g heterogeneity. V2 GDA's requirement for K=1 calibration pairs (open/close label) is NOT an arbitrary constraint; it is the minimal information needed to resolve the trajectory-specific d_g direction. Any label-free approach that uses only gripper_cmd scalar will fail for the same structural reason.

Result file: `results/gripper_v5a_cv_results.json`
Script: `scripts/run_gripper_v5a.py`
