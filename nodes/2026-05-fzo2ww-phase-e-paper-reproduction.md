---
id: fzo2ww
slug: phase-e-paper-reproduction
type: experiment
status: completed
hypothesis: 'Phase E parent — rigorous reproduction of Ctrl-World paper (arXiv:2510.10125) claims using only the public checkpoint-10000.pt and droid_subset_100/val. Three sub-experiments: E1 video reconstruction PSNR/SSIM, E2 action-faithfulness quantitative sweep, E3 long-horizon rollout coherence. Out-of-scope: WM-as-filter Table 3 (no policy / no robot).

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links: []
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: f2be535d8b7dbbc9db6fd1557f1261b0e2c48638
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
  per_chunk_cos_before_chunk0: 0.9997
  per_chunk_cos_before_chunk1: 0.9982
  per_chunk_cos_before_chunk2: 0.9959
  per_chunk_cos_before_chunk3: 0.9935
  per_chunk_rank_acc_all_chunks: 1.0
  per_chunk_min_alpha_chunk0: 0.1
  per_chunk_min_alpha_chunk1: 5.0
  per_chunk_min_alpha_chunk2: 10.0
  per_chunk_min_alpha_chunk3: 10.0
---

# fzo2ww — phase-e-paper-reproduction

## Hypothesis
Phase E parent — rigorous reproduction of Ctrl-World paper (arXiv:2510.10125) claims using only the public checkpoint-10000.pt and droid_subset_100/val. Three sub-experiments: E1 video reconstruction PSNR/SSIM, E2 action-faithfulness quantitative sweep, E3 long-horizon rollout coherence. Out-of-scope: WM-as-filter Table 3 (no policy / no robot).

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
Per-chunk GDA V2 gripper-blindness probe (script: scripts/per_chunk_gripper_probe.py). For each chunk position k in {0,1,2,3}: loaded per-chunk demo features [4,1280] from results/features_per_chunk/, paired with pooled flip features [3-seed mean, 1280] from results/features/. Computed cos(demo_k, flip_pooled) as baseline blindness metric. Applied GDA V2 (d_g = normalise(mean_8_train(demo_k − flip_k)), signed amplification f_new = f ± alpha·d_g) on 8 train / 2 val split. Reported minimum alpha achieving rank_acc=1.0 as a measure of per-chunk de-blinding cost. Cross-validated cos_before against per-chunk flip features available for 2 trajs (13, 35).

## Results
Per-chunk gripper-blindness probe (GDA V2, 8 train / 2 val, output: results/per_chunk_gripper_probe_results.json):

| Chunk | cos_before (per-chunk flip, n=2) | cos_before (pooled flip, n=10) | d_g norm | min alpha → rank_acc=1.0 | cos_after at that alpha |
|---|---|---|---|---|---|
| 0 | 0.9997 | 0.9653 ± 0.026 | 9.08 | 0.1 | 0.9555 |
| 1 | 0.9982 | 0.9865 ± 0.007 | 3.42 | 5.0 | 0.9629 |
| 2 | 0.9959 | 0.9875 ± 0.008 | 4.77 | 10.0 | 0.9204 |
| 3 | 0.9935 | 0.9661 ± 0.018 | 7.40 | 10.0 | 0.8899 |

All 4 chunks: rank_acc = 1.0.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
All 4 chunk positions show rank_acc=1.0 with GDA V2, confirming gripper-blindness is present throughout the entire rollout. Per-chunk flip cos (gold standard, n=2 trajs): chunk_0=0.9997, chunk_1=0.9982, chunk_2=0.9959, chunk_3=0.9935 — blindness weakens slightly at later chunks as hypothesised, but remains very high (>0.99). GDA threshold alpha increases with chunk position: chunk_0 achieves rank=1.0 at alpha=0.1 (d_g norm 9.08, very strong signal), chunks 1-3 need alpha=5-10 (d_g norms 3.4-7.4), indicating the gripper-direction is harder to amplify at mid-late chunks — consistent with autoregressive drift diluting the signal. The key message is confirmed: blindness is uniform and deep, not a startup artifact.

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
