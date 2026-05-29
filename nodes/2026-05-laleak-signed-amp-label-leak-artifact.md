---
id: laleak
slug: signed-amp-label-leak-artifact
type: experiment
status: completed
hypothesis: |
  The signed-amplification recovery scorer used by iter2a (GDA) and j2ica (ICA)
  — f_demo += alpha*d, f_flip -= alpha*d, then cosine to amplified-demo
  centroid — reaches rank_acc=1.0 because it assigns the +/- sign from the
  GROUND-TRUTH winner label, not because direction d carries gripper signal.
  If so, a RANDOM direction of matched norm should ALSO reach rank_acc~1.0,
  exposing the recovery as a label-leak artifact.
parents: ["[[2026-05-iter2a-gripper-nullspace-amplifier]]"]
links:
  - "contradicts [[2026-05-iter2a-gripper-nullspace-amplifier]]"
  - "contradicts [[2026-05-j2ica-ica-label-free-gda]]"
  - "extends [[2026-05-n30sc-scale-n30-proof]]"
github-repo: null
github-branch: exp/ec1u8c-cpc-temporal-gripper-direction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags: [artifact, methodology, negative-result, label-leak]
metrics:
  gripper_signed_amp_real_dir: 1.0
  gripper_signed_amp_random_dir: 1.0
  gripper_signed_amp_shuffled_pairing: 1.0
  honest_projection_real_acc: 0.53
  honest_projection_random_acc: 0.51
---

# laleak — signed-amp label-leak artifact

## Hypothesis
The signed-amplification "recovery" (iter2a GDA, j2ica ICA) hits rank_acc=1.0
via the winner-label sign, not via the direction's content. A random direction
should also hit 1.0 if it is a leak.

## Method
LOO over the n=30 pool. Signed-amp scorer (alpha=10): demo += alpha*d,
flip -= alpha*d, cosine to mean(amplified-demo). Compared three choices of d:
(1) real d = mean(demo-flip); (2) random Gaussian d matched to ‖d‖; (3) real
diffs but with SHUFFLED demo/flip pairing. Then the leak-free control: rank by
the raw projection f·d applied IDENTICALLY to both candidates (no label sign),
real vs random d.

## Results
Signed-amp (alpha=10), rank_acc — gripper / time_shift_1 / offset_xy:
- real d:            1.00 / 1.00 / 1.00
- **random d:        1.00 / 1.00 / 1.00**  ← direction content irrelevant
- shuffled pairing:  1.00 / 1.00 / 1.00

Leak-free projection (real vs random), rank_acc:
- gripper:      real **0.53**, random 0.51  → no signal
- time_shift_1: real **1.00**, random 0.50  → real signal
- offset_xy:    real **1.00**, random 0.50  → real signal

## Conclusion
**CONFIRMED — the signed-amplification recovery is a label-leak artifact.** A
random direction reaches rank_acc=1.0 on every axis, so the iter2a "GDA recovers
gripper to rank_acc=1.0" headline is an artifact and is **retracted**. The
honest leak-free projection (same transform to both candidates, no winner sign)
shows gripper is truly blind (0.53 ≈ random 0.51), while time/offset/axis carry
real signal. Methodological takeaway: recovery evals that use the winner label
to sign the transform MUST be checked with a random-direction control; this is
the same trap j2ica/ICA fell into. See [[2026-05-mxaxis-multiaxis-honest-audit]].
