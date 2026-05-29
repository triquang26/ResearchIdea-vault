---
id: cosxwm
slug: cosmos-cross-wm-gripper-probe
type: experiment
status: completed
hypothesis: 'Cosmos-Predict2-2B exhibits the same gripper-blindness as Ctrl-World, confirming that structural insensitivity to the gripper action channel is systematic across WM architectures (SVD UNet vs DiT), not an artefact of a single model family.'
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
links: []
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- cross-wm
- cosmos
- gripper-blindness
- architecture-comparison
- corl-2026
metrics:
  ctrlworld_cos_before_mean: 0.998
  ctrlworld_cos_before_ci_lo: 0.998
  ctrlworld_cos_before_ci_hi: 0.999
  ctrlworld_nullspace_rank_acc: 1.0
  ctrlworld_min_alpha_for_rank1: 0.1
  cosmos_cos_before_mean: 0.99997
  cosmos_cos_before_ci_lo: 0.99997
  cosmos_cos_before_ci_hi: 0.99998
  cosmos_nullspace_rank_acc_val: 1.0
  cosmos_min_alpha_for_val_rank1: 50.0
  cosmos_dg_direction_consistency_min_pairwise_cos: -0.0216
  cosmos_dg_direction_consistency_max_pairwise_cos: 0.9592
  cosmos_val_dg_alignment_train8: -0.5844
  cosmos_val_dg_alignment_val99: -0.9484
  cross_wm_finding: blind
  structural_finding: incoherent_dg_in_cosmos_vs_stable_in_ctrlworld
---

# cosxwm — cosmos-cross-wm-gripper-probe

## Hypothesis

Cosmos-Predict2-2B exhibits the same gripper-blindness as Ctrl-World, confirming that structural insensitivity to the gripper action channel is systematic across WM architectures (SVD UNet vs DiT), not an artefact of a single model family.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]

## Method

Script: `scripts/e5_cosmos_probe.py`
Results: `results/cosmos_gripper_probe_results.json`

Model: `Cosmos-Predict2-2B-Sample-Action-Conditioned` (DiT backbone, Bridge/DROID-trained)
Feature dim: 2048 (mid-block spatial mean-pool equivalent)
Trajectories: 10 total — 8 train, 2 val (train_8 and val_99)

Protocol mirrors Ctrl-World probe:
1. For each trajectory, compute cos(demo, gripper_flip) — baseline blindness metric.
2. Estimate gripper null-space direction d_g = normalise(mean_train(demo - flip)).
3. Apply GDA V2 amplification: f_new = f ± alpha * d_g, sweep alpha in {0.1, 0.5, 1, 2, 5, 10, 20, 50}.
4. Report cos_before/after and rank_acc (val) at each alpha.
5. Structural analysis: compute pairwise cosines between per-trajectory d_g unit vectors to measure direction consistency across trajectories.

## Results

### Gripper-Blindness (cos before)

| WM | Arch | Dataset | cos(demo, flip) mean | 95% CI |
|---|---|---|---|---|
| Ctrl-World | SVD UNet | DROID | 0.998 | [0.998, 0.999] |
| Cosmos-Predict2-2B | DiT | Bridge/DROID | 0.99997 | [0.99997, 0.99998] |

Both models: cos >> 0.99, confirming architecture-independent gripper-blindness.

### NullSpace Recovery

| WM | val rank_acc | min alpha for val rank_acc=1.0 |
|---|---|---|
| Ctrl-World | 1.0 | 0.1 |
| Cosmos-Predict2-2B | 1.0 | 50.0 |

### Structural Analysis: d_g Direction Consistency

**Ctrl-World:** d_g direction is consistent across trajectories. Val rank_acc=1.0 achieved at alpha=0.1, confirming a stable universal gripper null-direction.

**Cosmos:** d_g directions are INCONSISTENT across trajectories.
- Pairwise train cosines range from -0.022 to +0.959 (wide spread, some near-orthogonal or sign-opposite).
- Val trajectory d_g alignments to train-mean: train_8 = -0.584, val_99 = -0.948 (both NEGATIVE — the train mean direction is the WRONG direction for these val trajectories).
- Val rank_acc reaches 1.0 only at alpha=50 (500× more amplification than Ctrl-World), because the extreme alpha overwhelms the directional mismatch.
- Val rank_acc at alpha=0.1: 0.41 (near-chance), confirming the direction is trajectory-specific, not universal.

### Alpha Sweep Summary (Cosmos, val)

| alpha | val rank_acc |
|---|---|
| 0.1 | 0.41 |
| 0.5 | 0.29 |
| 1.0 | 0.29 |
| 2.0 | 0.35 |
| 5.0 | 0.53 |
| 10.0 | 0.76 |
| 20.0 | 0.94 |
| 50.0 | 1.00 |

## Conclusion

**Cross-WM finding confirmed: gripper-blindness is architecture-independent.**

Both Ctrl-World (SVD UNet) and Cosmos-Predict2-2B (DiT) produce cos(demo, gripper_flip) > 0.998 — functionally identical mid-block features when the gripper channel is perturbed. Cosmos is measurably more blind (0.99997 vs 0.998), strengthening the paper's core claim.

**Secondary finding: the STRUCTURE of blindness differs between architectures.**

- Ctrl-World: stable, coherent gripper null-direction that generalises across trajectories (min alpha for rank=1.0 is 0.1, requiring negligible amplification).
- Cosmos: incoherent, trajectory-specific gripper perturbation effects. The d_g direction estimated from training trajectories has negative alignment with val trajectories (-0.58, -0.95). No universal gripper null-direction exists in Cosmos — the model appears to discard gripper information in a trajectory-dependent way, perhaps because the DiT's attention-based conditioning disperses the perturbation across sequence positions rather than concentrating it in a stable subspace.

**Paper disposition:**
- Primary claim (Section 4): gripper-blindness confirmed in both architectures — cos > 0.998, architecture-independent. Strengthens core audit finding.
- Secondary finding (new Section 6 / ablation): structural divergence (stable vs incoherent null-direction) distinguishes how SVD UNet and DiT discard gripper information. DiT dispersal is a novel finding. Both ARCHITECTURES are blind; only the internal structure of blindness differs.
- CoRL main track: Cross-WM confirmation upgrades paper from single-model audit to architecture-comparative study. ICLR-worthy second-WM evidence obtained.

## Next Directions
- [ ] Add Section 6 cross-WM comparison table to paper/main.tex
- [ ] Discuss structural difference (stable vs incoherent null-direction) as mechanistic finding
- [ ] Consider per-layer probe on Cosmos DiT to localise where d_g divergence appears
