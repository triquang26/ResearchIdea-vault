---
id: ntrns
slug: ntrain-sensitivity
type: experiment
status: completed
hypothesis: |
  GDA V2 (NullSpace Amplifier) works with very few training pairs. Even a single
  demo-flip pair (n_train=1) should be sufficient to identify the gripper direction
  vector and achieve rank_acc=1.0, demonstrating that V2 is a few-shot diagnostic
  requiring minimal labelled data.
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
- ntrain-sensitivity
- few-shot
- gda-v2
- pass
metrics:
  n1_rank_acc: 1.0
  n2_rank_acc: 1.0
  n4_rank_acc: 1.0
  n8_rank_acc: 1.0
  verdict: PASS
---

## Hypothesis

GDA V2 (NullSpace Amplifier) works with very few training pairs. Even a single
demo-flip pair (n_train=1) should be sufficient to identify the gripper direction
vector and achieve rank_acc=1.0, demonstrating that V2 is a few-shot diagnostic
requiring minimal labelled data.

## Motivation

V2 NullSpace computes a direction vector d_g from paired (demo, gripper_flip) features,
then projects out that direction. The key question is: how many pairs are needed to
estimate d_g reliably? If n_train=1 suffices, V2 is practically a zero-cost diagnostic
on any dataset with even a single gripper-flip pair. This matters for real-world applicability:
practitioners may not have large paired datasets, and knowing V2 works at n=1 makes it
immediately deployable.

## Method

- Sweep n_train ∈ {1, 2, 4, 8}
- For each n_train, estimate d_g from n_train (demo, flip) pairs
- Evaluate rank_acc on held-out val set (5-fold CV)
- Compare to baseline V2 (n_train=8, rank_acc=1.0)

## Pre-registered Pass/Fail Threshold

- **PASS**: rank_acc=1.0 at n_train=1 (perfect even at minimal data)
- **DEGRADED**: rank_acc < 1.0 at n_train=1 but = 1.0 at n_train >= 4
- **FAIL**: rank_acc < 1.0 at n_train=8 (regression from established baseline)

## Results

| n_train | rank_acc |
|---------|----------|
| 1       | 1.0 |
| 2       | 1.0 |
| 4       | 1.0 |
| 8       | 1.0 |

**rank_acc=1.0 even at n_train=1 (single demo-flip pair).** No sensitivity to n_train.

## Analysis

The result is striking: a single paired demonstration is sufficient to identify the
gripper direction vector in feature space. This implies:

1. The gripper direction d_g is **highly consistent** across trajectories — a single
   example perfectly captures the direction the WM ignores
2. Feature space geometry is clean: the gripper subspace is well-isolated, so even
   one data point defines it precisely
3. V2 requires essentially zero data overhead as a diagnostic tool

This contrasts sharply with learned methods (V5, V5a) which need multiple training
pairs and still fail to generalise. The null-space approach succeeds exactly because
it exploits the geometry rather than learning from data.

## Implication for Paper

The n_train=1 result is a strong practical argument for V2 as the correct diagnostic:
- Deployable with a single robot demonstration
- No hyperparameter tuning, no training loop, no convergence concerns
- Immediately interpretable (d_g is a single vector)

This supports the paper's recommendation that practitioners can audit any VLA world model
with minimal experimental overhead.

## Conclusion

PASS. GDA V2 rank_acc=1.0 at all n_train ∈ {1, 2, 4, 8}. Works with a single demo-flip pair.
No sensitivity to training set size — the gripper direction is perfectly identifiable from
one example, confirming V2 as a few-shot, nearly zero-data diagnostic tool for gripper
blindness in video prediction world models.
