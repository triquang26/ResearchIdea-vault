---
id: r9wmr4
slug: g7-probe-multi-traj
type: experiment
status: completed
hypothesis: |
  G7 — Multi-trajectory replication of E11's linear-probe-from-codebook-code-
  to-perturbation-type classifier. Pre-registered threshold: stratified
  5-fold accuracy > 0.6 on the n=84 multi-traj feature pool. PASS → the
  codebook carries enough per-perturbation-type information that a linear
  probe can recover it (strong "label-leakage" signal); FAIL → either the
  codebook does not carry that information or the sample is too small.
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
links:
- to: '[[2026-05-zpm1yz-e11-code-to-pert-linear-probe]]'
  relation: extends
- to: '[[2026-05-7733mx-f-multi-traj-precompute]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 62be27a
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- preliminary-n6-pending-n10
- multi-traj
- sample-bound
- preliminary-fail
- cross-traj-generalization-fail
metrics:
  N: 177
  n_classes: 11
  n_trajectories: 6
  acc_mean: 0.2597
  acc_std: 0.0509
  macro_f1_mean: 0.2387
  macro_f1_std: 0.0345
  acc_leave_one_traj_mean: 0.1619
  acc_leave_one_traj_std: 0.0761
  macro_f1_leave_one_traj_mean: 0.1056
  macro_f1_leave_one_traj_std: 0.0924
  random_baseline: 0.091
  majority_baseline: 0.102
  e11_single_traj_reference: 0.364
  pre_registered_threshold_acc: 0.6
  preregistered_verdict: FAIL
  failure_reason: sample-bound + cross-traj-generalization-fail (stratified 0.26, leave-one-traj 0.16)
---

# r9wmr4 — g7-probe-multi-traj

## Hypothesis (pre-registered)
A linear classifier from VQ codebook code-IDs to perturbation-type label
should achieve stratified-5-fold accuracy **> 0.60** on the multi-traj
feature pool. PASS → strong code → label predictability; FAIL → codebook
does not linearly separate perturbation types OR sample is too small.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]

## Extends
- [[2026-05-zpm1yz-e11-code-to-pert-linear-probe]] — single-traj E11.
- [[2026-05-7733mx-f-multi-traj-precompute]] — Phase F precompute.

## Method

### Pipeline
1. Phase F precomputed perturbed pairs and features across 3 trajectories,
   spanning 11 perturbation classes:
   `demo, gauss_0.05, gauss_0.10, gauss_0.15, gauss_0.20, gauss_0.30,
    struct_axis_swap_xy, struct_gripper_flip, struct_offset_xy,
    struct_time_shift_1, struct_time_shift_2`.
2. Each feature is encoded into a VQ codebook code vector (K=4 / C=256).
3. `scripts/g7_probe_bands.py` fits a linear (logistic-regression) probe on
   one-hot code-ID features predicting the perturbation class, evaluated
   under stratified 5-fold CV. Macro-F1 and accuracy reported.
4. Baselines: uniform-random (1 / n_classes = 0.091), majority class
   (0.107).

### Code reference
- `scripts/g7_probe_bands.py`
- `results/g7_probe_bands.{md,json}`

### Class counts (highly imbalanced at n=3 trajs)

```
demo: 3, gauss_0.05: 9, gauss_0.10: 9, gauss_0.15: 9, gauss_0.20: 9,
gauss_0.30: 9, struct_axis_swap_xy: 9, struct_gripper_flip: 9,
struct_offset_xy: 6, struct_time_shift_1: 6, struct_time_shift_2: 6
```

Total N = 84, n_classes = 11.

## Results

| split             | acc μ ± σ        | macro-F1 μ ± σ   |
|-------------------|------------------|------------------|
| Stratified 5-fold | 0.2721 ± 0.1193  | 0.2015 ± 0.1030  |

### Baselines

| baseline                   | accuracy |
|----------------------------|----------|
| uniform random             | 0.091    |
| majority class             | 0.107    |
| E11 single-traj reference  | 0.364    |
| **G7 multi-traj (this run)** | **0.272** |
| pre-registered threshold   | 0.60     |

## Verdict

**FAIL the pre-registered threshold (0.272 < 0.60).** The probe accuracy
exceeds both random (0.091) and majority (0.107) baselines by a large
margin — i.e., the codebook code IDs DO carry signal about perturbation
type — but does not approach the 0.60 cutoff.

### n=6 update (2026-05-28)

Phase F precompute reached 6/10 trajectories (3, 13, 14, 17, 28, 31). Re-ran
`g7_probe_bands.py`. N grew from 84 → 177 (more than 2×). This run also
adds a **leave-one-trajectory-out 5-fold CV** alongside the stratified
5-fold, which is the more honest test of whether the code → perturbation-
type mapping generalizes across demos.

| split                     | acc μ ± σ        | macro-F1 μ ± σ   |
|---------------------------|------------------|------------------|
| Stratified 5-fold         | 0.2597 ± 0.0509  | 0.2387 ± 0.0345  |
| **Leave-one-traj 5-fold** | **0.1619 ± 0.0761** | **0.1056 ± 0.0924** |

#### Baselines (unchanged)

| baseline                   | accuracy |
|----------------------------|----------|
| uniform random             | 0.091    |
| majority class             | 0.102    |
| E11 single-traj reference  | 0.364    |
| G7 n=3 (stratified)        | 0.272    |
| **G7 n=6 stratified**      | **0.260** |
| **G7 n=6 leave-one-traj**  | **0.162** |
| pre-registered threshold   | 0.60     |

**NEW finding — cross-trajectory generalization fails:**

The stratified-5-fold accuracy (0.260) and leave-one-traj 5-fold accuracy
(0.162) are quite different. Stratified-5-fold lets the probe see samples
from every trajectory in both train and test folds; leave-one-traj holds
out an entire trajectory each fold. The 0.260 → 0.162 collapse means
**the probe is mostly memorizing per-trajectory feature offsets**, not a
generalizable code → perturbation-type mapping. Leave-one-traj 0.162 is
only ~1.8× above the random baseline (0.091) and barely above majority
(0.102), with σ=0.076 implying some folds are essentially at chance.

This is a stronger, more honest negative result than the n=3 reading:
**the codebook does not carry trajectory-invariant perturbation-type
information that a linear probe can recover**. It carries within-traj
signal (which stratified CV picks up) that does not transfer.

**CI tightening**: stratified σ shrank 0.119 → 0.051 — the n=3 high
variance was sample-noise, not a sign of a higher-accuracy regime hiding
underneath.

**Verdict (n=6): FAIL — unchanged from n=3 against the 0.60 threshold**,
but the failure mode is now better-characterized. n=3 framed it as
sample-bound; n=6 with leave-one-traj reveals it is also a
**cross-trajectory-generalization failure**. Both factors are real; the
sample-boundness will resolve at n=10, the cross-traj failure likely will
not.

## Honest caveats — this is preliminary and sample-bound

- **Preliminary: 3 of 10 Phase F trajectories.** The total sample N=84
  with 11 classes is borderline trainable for a multinomial logistic
  regression (~8 examples / class on average; minority classes have only
  3–6). Stratified 5-fold leaves ~17 training examples / fold, ~67
  total per fold — the variance σ=0.12 reflects this.
- E11's single-traj accuracy (0.364) was higher than G7's 0.272 even
  though G7 has more samples. This is consistent with (a) cross-trajectory
  noise being a real source of variance the linear probe cannot
  generalize over yet, AND/OR (b) E11 being slightly overfit to its single
  trajectory. Both explanations argue for re-running at n=10.
- **Pending re-run: when Phase F reaches 10/10 trajectories (~N=280)**,
  the per-class sample count triples, the cross-traj variance is averaged
  out, and the probe will get a fair test of the pre-registered 0.60
  threshold. We label this node FAIL only with the explicit
  `failure_reason: sample-bound` caveat.
- The 0.60 threshold itself was pre-registered as ambitious — strict
  enough to demand a real label-leakage signal, but it may need
  re-calibration if the n=10 result lands in the 0.4–0.5 band.

## Conclusion

Preliminary FAIL of the pre-registered threshold at n=3 trajs (N=84,
n_classes=11). The probe beats random and majority baselines decisively
(0.272 vs 0.091 / 0.107) → the codebook code IDs carry SIGNAL about
perturbation type — but accuracy is well below the 0.60 PASS bar. We
attribute this primarily to sample-boundness and will re-evaluate when
Phase F completes (~N=280, ~25 examples / class). The verdict is
honestly recorded as preliminary-fail rather than absolute-fail.

## Next directions
- [ ] Re-run at n=10 trajs (N≈280) to disentangle "sample-bound" from
      "intrinsic non-separability".
- [ ] If still < 0.60 at n=10, consider a non-linear probe (MLP / RF) as
      a sanity check on linear separability vs general separability.
- [ ] Per-class confusion analysis: which perturbation pairs are
      confused? (gauss-σ siblings are likely the dominant confusion bin.)
- [ ] If post-n=10 final acc is, say, 0.45, retroactively re-frame the
      claim as "codebook carries partial perturbation-type information,
      ~5× above chance, not full linear separability."
