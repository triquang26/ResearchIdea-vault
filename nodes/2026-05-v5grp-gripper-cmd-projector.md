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

Root cause (architectural limitation): both cmd_demo and cmd_flip are positive scalars
(cmd_demo ∈ [0,1], cmd_flip = 1 − cmd_demo ∈ [0,1]). The correction vector W * cmd points
in the **same direction** for both demo and flip. Separation is only possible by exploiting the
small difference (cmd_d − cmd_f), which averages ~0.15 across trajs — providing weak discriminative
signal. The model reduces cos_after on the train set (mean cos_after=0.63) but generalisation to
val is inconsistent and high-variance. This is an honest FAIL result: the inductive bias of V5
is fundamentally incompatible with the same-sign scalar structure of gripper_cmd.
