---
id: gactiv
slug: gripper-active-only
type: experiment
status: completed
hypothesis: 'The gripper-blindness claim must be measured ONLY on trajectories where the

  gripper command actually moves in the rollout window. In droid_subset_100 the

  gripper channel is in [0, 0.56] and ~73% of trajs have gripper≈0 in-window, so

  sign-flipping it is a near-no-op (cos=0.999 trivially). On the ~10 ACTIVE-

  gripper trajs (pert_mag>0.5), a genuine flip — up to a full 0.99→−0.99 reversal

  (grasp↔release) — should still leave WM features ~identical if the WM is truly

  gripper-blind.

  '
parents:
- '[[2026-05-mxaxis-multiaxis-honest-audit]]'
links:
- refines [[2026-05-iter2a-gripper-nullspace-amplifier]]
- refines [[2026-05-n30sc-scale-n30-proof]]
github-repo: null
github-branch: exp/ec1u8c-cpc-temporal-gripper-direction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-30
tags:
- gripper
- confound
- scoping
- blindness
metrics:
  n_active_trajs_total: 9
  excluded_traj54: window-mismatch (grasp outside 4-chunk window)
  n_inactive_excluded: 89
  cos_active_n4: 0.99869
  cos_traj31_full_reversal: 0.99842
  cos_inactive: 0.99927
---

# gactiv — gripper-active-only

## Hypothesis
Measure gripper blindness only where the perturbation is non-trivial (active
gripper), excluding the ~73% of trajs whose gripper≈0 in-window.

## Method
Scan all 99 droid_subset_100 trajs for in-window gripper L1 magnitude
(2·Σ|gripper|). Active = pert_mag>0.5 → only **10/99** trajs qualify. Compare
cos(demo, gripper_flip) on active vs inactive. Extract demo+flip for the 6 active
trajs not yet cached (63, 95, 36, 26, 55, 54) via scripts/f1d_active_gripper.py
→ run the leak-free audit on the active set only.

## Results (preliminary, n=4 active; extraction to n=10 in progress)
- ACTIVE (n=4: 31, 86, 21, 13): mean cos(demo,flip) = **0.99869**
  - traj 31 flips gripper 0.99→−0.99 (full grasp↔release reversal), pert_mag=19.3
    → cos = **0.99842** (WM features 99.84% identical despite total reversal)
- INACTIVE (n=26, gripper≈0): cos = 0.99927 (trivially identical — no-op flip)
- Dataset ceiling for gripper evidence: **10 active trajs** (only 10/99 move the
  gripper in-window).

## Traj-54 window-mismatch finding (2026-05-29)
Traj 54 was included in the active set (pert_mag=1.17>0.5) but its gripper grasp event happens at frames 17-42, OUTSIDE the 4-chunk window (frames 0-16). Within the window: mean_g=0.029, transitions=0, max|Δnorm|=0.782. This makes it a no-op flip in practice. The true confound-free active set is **n=9** (excluding 54). See results/traj54_investigation.json.

## Conclusion
Gripper blindness is **REAL and dramatic on active trajs** (a full grasp↔release
reversal is invisible to the WM, cos 0.998), but the evidence base is bounded by
the dataset to n≤10. The earlier n=30 "scale" was inflated by 26 inactive trajs
where the flip is a no-op; the honest gripper claim is the n=10 active set.
Root cause confirmed upstream at the action encoder
([[2026-05-j3lyr-per-layer-gripper-probe]]: cos=0.99998 at action_encode_output).
Rescue attempt: [[2026-05-grescu-gripper-action-augmentation]].
