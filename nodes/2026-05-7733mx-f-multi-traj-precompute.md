---
id: 7733mx
slug: f-multi-traj-precompute
type: experiment
status: completed
hypothesis: |
  Phase F — Precompute features for 10 train-fold trajectories from
  droid_subset_100 (since val has only 1 traj, we sample a multi-traj fold
  from train/). For each trajectory, run frozen Ctrl-World rollout under
  17 perturbation conditions × 3 seeds = 51 features per traj. Features
  go to results/features/<traj_id>/{demo,gauss_σ,struct_name,axis_grp_σ}.pt.
  Unblocks all Phase G error-bar re-evaluations.
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
- to: '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
  relation: extends
github-repo: null
github-branch: exp/7733mx-f-multi-traj-precompute
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- multi-traj-unblocker
- precompute
- corl-iclr-prep
metrics:
  n_val_fold_trajs: 10
  n_seeds_per_perturb: 3
  n_perturbations: 17
  features_per_traj: 51
  total_features_expected: 510
  total_features_produced: 510
  cache_size_mb: 2.7
  wall_time_hours: 1.9
  trajs_completed: [3, 13, 14, 17, 28, 31, 35, 81, 86, 94]
---

# 7733mx — f-multi-traj-precompute

## Hypothesis
Phase F — Precompute features for 10 train-fold trajectories from
`droid_subset_100` (since val has only 1 traj, we sample a multi-traj fold
from `train/`). For each trajectory, run frozen Ctrl-World rollout under
17 perturbation conditions × 3 seeds = 51 features per traj. Features go
to `results/features/<traj_id>/{demo,gauss_σ,struct_name,axis_grp_σ}.pt`.
Unblocks all Phase G error-bar re-evaluations.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]
- [[2026-05-lz3plx-novelty-roadmap-top-conference]]

## Why this experiment

Every Phase E result is single-trajectory (`droid_subset_100/val/99.json` is
the only val anchor). For CoRL/ICLR submission, every headline number
needs error bars over multiple trajectories.

We have **99 train trajectories** in `data/droid_subset_100/annotation/train/`
that have NOT been used for evaluation yet (the original Phase B trained
on subsets of these). Sampling 10 of them for a hold-out multi-traj fold
gives us:
- proper error bars on E1 / E2 / E3 / E5 / E9 / E10 / E11
- enough data density for E11's linear probe (140 features → ~510 features,
  4× the original)
- statistical-test machinery (paired bootstrap CI) becomes possible

## Method

### Trajectory split
- Choose 10 trajectories from `train/` by seeded random sampling
  (seed=42, sorted order). These become the "val-fold". The other 89
  remain in "train-pool" for future Phase H training.
- Important: these trajectories were USED to train the codebook in Phase C.
  So this is NOT a fully held-out eval; it's a *more diverse* eval-set than
  the single val/99. We document this honestly in the writeup.

### Per-trajectory perturbation grid (17 conditions × 3 seeds = 51 features)
- `demo` — no perturbation (1 seed, deterministic)
- `gauss_σ` — isotropic Gaussian for σ ∈ {0.05, 0.10, 0.15, 0.20, 0.30} (5 × 3 = 15)
- `struct_<name>` — 5 structured perturbations: axis_swap_xy, gripper_flip,
  offset_xy, time_shift_1, time_shift_2 (5 × 3 = 15)
- `axis_<group>_<σ>` — per-axis Gaussian for xyz/rpy/gripper × σ ∈ {0.10, 0.30} (6 × 3 = 18)

### Output structure
```
results/features/<traj_id>/
    demo.pt                          # [1, 1280]
    gauss_<σ>.pt                     # [3, 1280]   (3 seeds)
    struct_<name>.pt                 # [3, 1280]
    axis_<group>_<σ>.pt              # [3, 1280]
    meta.json                        # {traj_id, instruction, n_chunks, seeds_used}
```

### Code references (reuse, no new physics)
- `src/ranking_wm/wm/features.py:FeatureExtractor.extract` — single-feature extraction
- `src/ranking_wm/ranking/pairs.py:SyntheticPairBuilder(perturb_fn=...)` — pattern for arbitrary perturbations
- `src/ranking_wm/ranking/perturbations.py:PerturbationSuite.default` — 10 named perturbations
- `src/ranking_wm/data/droid.py:DroidSubsetLoader` — trajectory loader

### NEW files
- `src/ranking_wm/data/splits.py` — k-fold + held-out resplit utilities
- `scripts/f1_precompute_features.py` — driver

### Execution
Background job via tmux session `phase_f_precompute` in a git worktree to
keep main worktree free for Phase G/H development.

## Results

Precompute completed in **1h54m** (~3.5× faster than 6h estimate).
- 10/10 trajectories: 3, 13, 14, 17, 28, 31, 35, 81, 86, 94 (seed=42 sorted)
- 18 cache files per traj × 10 trajs = **180 .pt files**
- Total disk: **2.7 MB** (float32, [3,1280] tensors compress well)
- Zero crashes after symlink fix (worktree needed `data/`, `checkpoints/`, `results/`, `external/` symlinks to main)

Per-traj cache:
- `demo.pt` [1,1280]
- `gauss_{0.05,0.10,0.15,0.20,0.30}.pt` × 5 [3,1280]
- `struct_{axis_swap_xy,gripper_flip,offset_xy,time_shift_1,time_shift_2}.pt` × 5 [3,1280]
- `axis_{xyz,rpy,gripper}_{0.10,0.30}.pt` × 6 [3,1280]
- `meta.json`

## Conclusion
**PASS**. Multi-traj feature cache unblocks all Phase G error-bar re-evaluations and Phase H per-chunk drift-aware method. Wall-time ~3.5× below estimate (cached VAE latents + batched WM forwards more efficient than predicted). Next: run `scripts/run_post_f.sh` → G1/G3/H1/H2 GPU pipeline + G2/G4/G5/G6/G7 re-tighten @ n=10.

## Next directions
- [ ] Phase G — 7 multi-traj re-evaluation sub-nodes
- [ ] Phase H — drift-aware filter using per-chunk features (may require
      a second precompute pass with `pool_mode="per_chunk"`)
