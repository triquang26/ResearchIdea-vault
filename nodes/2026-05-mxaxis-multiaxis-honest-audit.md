---
id: mxaxis
slug: multiaxis-honest-audit
type: experiment
status: completed
hypothesis: |
  The naive cosine filter's failure on structured negatives (gripper 0.2,
  time_shift 0.0, offset 0.2) conflates two causes: SCORER FAILURE (signal is
  in the WM features, wrong scorer) vs TRUE BLINDNESS (no signal in features).
  A leak-free LinearDirectionProbe (rank by projection f·d, d=mean(demo-pert))
  with a random-direction control should separate them: recoverable axes give
  real>>random, truly-blind axes give real≈random.
parents: ["[[2026-05-laleak-signed-amp-label-leak-artifact]]"]
links:
  - "extends [[2026-05-4k2rve-harder-negatives]]"
  - "extends [[2026-05-2mes9a-fair-baselines-leak-fix]]"
github-repo: null
github-branch: exp/ec1u8c-cpc-temporal-gripper-direction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags: [audit, method, multi-axis, random-control]
metrics:
  gripper_real_acc: 0.53
  gripper_random_acc: 0.51
  time_shift_1_real_acc: 1.0
  time_shift_2_real_acc: 1.0
  offset_xy_real_acc: 1.0
  axis_swap_xy_real_acc: 1.0
  random_control_acc: 0.50
---

# mxaxis — multi-axis honest audit

## Hypothesis
Disentangle scorer-failure from true-blindness per axis with a leak-free
projection probe + random-direction control.

## Method
`LinearDirectionProbe` (src/ranking_wm/wm/direction_probe.py): fit unit
d=normalise(mean(demo−pert)) on train, rank by raw projection f·d applied
identically to both candidates (leak-free). 5-fold CV, bootstrap CI (n=5000),
random-direction control averaged over 20 seeds. scripts/multiaxis_audit.py →
results/multiaxis_audit_results.json.

## Results
| axis | n | cos(demo,pert) | real proj | random | gap | verdict |
|---|---|---|---|---|---|---|
| gripper_flip | 30 | 0.9992 | 0.53 | 0.51 | +0.03 | **TRULY_BLIND** |
| time_shift_1 | 12 | 0.9977 | 1.00 | 0.47 | +0.53 | RECOVERABLE |
| time_shift_2 | 11 | 0.9963 | 1.00 | 0.50 | +0.50 | RECOVERABLE |
| offset_xy | 11 | 0.9967 | 1.00 | 0.51 | +0.49 | RECOVERABLE |
| axis_swap_xy | 11 | 0.8988 | 1.00 | 0.48 | +0.52 | RECOVERABLE |

## Conclusion
The honest method cleanly separates the two causes the naive filter conflated.
time_shift / offset / axis_swap are **scorer failures** — a leak-free linear
probe recovers them to 1.0 and the random control (0.5) proves it is not
inflation. **gripper is the one TRULY-BLIND axis** (0.53 ≈ random 0.51): no
linear direction in WM features separates it. This is the honest method that
"beats the negatives" where signal exists, and reports chance where it does
not. Gripper blindness is studied confound-free in
[[2026-05-gactiv-gripper-active-only]]; rescue attempt in
[[2026-05-grescu-gripper-action-augmentation]].
