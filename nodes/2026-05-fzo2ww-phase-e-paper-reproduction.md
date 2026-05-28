---
id: fzo2ww
slug: phase-e-paper-reproduction
type: experiment
status: completed
hypothesis: |
  Phase E parent — rigorous reproduction of Ctrl-World paper (arXiv:2510.10125) claims using only the public checkpoint-10000.pt and droid_subset_100/val. Three sub-experiments: E1 video reconstruction PSNR/SSIM, E2 action-faithfulness quantitative sweep, E3 long-horizon rollout coherence. Out-of-scope: WM-as-filter Table 3 (no policy / no robot).
parents: ["[[2026-05-t17bx1-ranking-wm-ctrlworld]]"]
links: []
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- parent-completed
- phase-e-full
- 11-children-all-completed
metrics:
  children_completed: 11
  children_passed: 4
  children_failed: 5
  children_partial: 2
  n10_multi_traj_unblocked: true
---

# fzo2ww — phase-e-paper-reproduction

## Hypothesis
Phase E parent — rigorous reproduction of Ctrl-World paper (arXiv:2510.10125) claims using only the public checkpoint-10000.pt and droid_subset_100/val. Three sub-experiments: E1 video reconstruction PSNR/SSIM, E2 action-faithfulness quantitative sweep, E3 long-horizon rollout coherence. Out-of-scope: WM-as-filter Table 3 (no policy / no robot).

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
<điền khi /exp-record>

## Results
<điền khi /exp-record>

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
<điền khi /exp-record>

## Next directions

### Phase E Gripper-Fix Results (2026-05-29)

GripperToken (node 1c81c9) and GripperAdapter (node lu924n) evaluated. Key numbers:

| method | cos_after | rank_acc | verdict |
|---|---|---|---|
| GripperToken (oracle) | 0.8534 | 1.0 | PASS strong |
| GripperAdapter (honest) | 0.9456 | 0.0 | PASS loose only |
| NullSpace v2 alpha=10 (non-param) | 0.9338 | 1.0 | PASS strong |

Quantified blindspot cost: 0.092 (GripperAdapter - GripperToken gap).

- [ ] **Expand GripperAdapter to 8+ val trajs** — rank_acc expected to flip positive with sufficient pairs
- [ ] **Multi-seed (3 seeds) for GripperToken + GripperAdapter** — bootstrap CIs for paper
- [ ] **Ablation: GripperAdapter without gripper side-channel** — isolates architecture from side-channel
- [ ] **Paper Figure 3**: GripperToken vs GripperAdapter vs NullSpace v2 vs raw WM (cos + rank_acc panel)
- [ ] **Paper narrative**: 4-point cost story (C1 blindspot → C2 oracle UB → C3 honest fix → C4 gap cost)
- [ ] **kineflow LoRA gripper probe** — second WM to strengthen generalization claim (per A* reviewer concern)
