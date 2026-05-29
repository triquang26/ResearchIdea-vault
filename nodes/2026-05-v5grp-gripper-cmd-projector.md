---
id: v5grp
slug: gripper-cmd-projector
type: experiment
status: active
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
  baseline_cos: 0.998
  v2_rank_acc: 1.0
  v2_cos_after: 0.937
  target_rank_acc: 1.0
  target_cos_after_lt: 0.937
  params: 1280
  requires_label: false
  requires_gripper_cmd: true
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
