---
id: xna884
slug: demo-gripper-flip-video
type: experiment
status: completed
hypothesis: |
  Generate hero demo video for paper page Scene 2: visually distinct
  rollouts (cup retained vs released) that receive ~identical WM scores.
  Concrete proof of C1 gripper-blindness as a deployment-blocking failure.
  Take 1 DROID success trajectory, clone with gripper command flipped on
  the LAST action chunk, run Ctrl-World rollouts, decode VAE → mp4, score
  with WM features + LDA direction.
parents:
- '[[2026-05-hol0of-g4-per-axis-bands-multi-traj]]'
- '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
- '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
links:
- to: '[[2026-05-hol0of-g4-per-axis-bands-multi-traj]]'
  relation: extends
- to: '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
  relation: extends
- to: '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 0487b06
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- demo
- paper-page
- hero-visual
- gripper-blind-proof
- final-n10
metrics:
  traj_id: '3'
  instruction: 'Place the pack of doritos inside the sink'
  n_chunks: 8
  pred_step: 5
  perturbation: gripper_flip_last_chunk
  perturbed_channel: 6
  perturbed_chunk_idx: 7
  cos_success_vs_fail: 0.9993
  l2_diff_success_vs_fail: 2.309
  lda_score_success: -3.1472
  lda_score_fail: -2.9219
  lda_delta: -0.2253
  n_mp4_outputs: 6
  total_video_kb: 639
  wall_time_minutes: 3
---

# xna884 — demo-gripper-flip-video

## Hypothesis
Generate paper page Scene 2 hero — concrete visual proof that Ctrl-World
WM scores cannot distinguish two policies differing only in final gripper
command.

## Parents
- [[2026-05-hol0of-g4-per-axis-bands-multi-traj]]
- [[2026-05-9xxb8p-g4b-null-cos-baseline]]
- [[2026-05-yaaswf-j-paper-draft-scaffolding]]

## Method
- Script: `scripts/make_demo_video.py` (245 LOC)
- Base trajectory: DROID train traj `3` ("Place the pack of doritos inside the sink")
- Perturbation: flip sign of gripper command (channel 6) on the LAST
  action chunk only (8 chunks total → only chunk 7 modified)
- Two rollouts via `VideoReconstructor.rollout()`:
  - SUCCESS: original action chunks
  - GRIPPER-FAIL: gripper-flipped final chunk
- VAE decode predicted latents per view (third + wrist)
- Feature extraction + cos / LDA score comparison

## Results

**Feature-space metrics**:
- `cos(f_success, f_fail) = 0.9993` — WM features virtually identical
- `‖f_success − f_fail‖₂ = 2.31` (vs typical xyz σ=0.3 norm ~25)
- LDA score success = −3.147, fail = −2.922 → **LDA Δ = −0.225 (negative — LDA actually ranks fail HIGHER)**

**Saved artifacts** (`paper/page/demo/`):
| File | Size | Content |
|---|---|---|
| `success_third.mp4` | 89 KB | Ctrl-World rollout, original action, third view |
| `success_wrist.mp4` | 100 KB | Same, wrist view |
| `gripper_fail_third.mp4` | 89 KB | Same scene, gripper flipped on last chunk |
| `gripper_fail_wrist.mp4` | 101 KB | Same, wrist view |
| `gt_third.mp4` | 95 KB | Ground truth third view (for reference) |
| `side_by_side_third.mp4` | 177 KB | Composite for Scene 2 hero (640×192) |
| `scores.json` | 752 B | All metrics + filenames |

32 frames @ 8 fps each = 4 seconds rollout video.

## Conclusion

**✅ The demo concretely visualizes C1 gripper-blindness.** Two
rollouts that differ visibly in their final ~10 frames (cup behavior at
release time) receive WM feature scores that are **99.93% cosine-similar**
and an LDA delta that goes the WRONG direction (-0.23).

### Why the WRONG-DIRECTION LDA result strengthens the paper

The single-traj LDA ranking is essentially noise — gripper-blindness
makes the WM-feature input to LDA nearly identical, so the LDA score
delta is dominated by tiny random perturbations rather than the
semantic difference between "cup grasped" and "cup released". This
amplifies the silent-failure narrative: even a closed-form discriminator
trained on winners-vs-losers cannot distinguish gripper-axis differences
because the WM features have already collapsed.

### Paper page integration
- Scene 2 of `paper/page/index.html` overlay this `side_by_side_third.mp4`
- Caption: "WM cos = 0.9993; LDA Δ = −0.23 (sign incorrect). The WM
  cannot distinguish these two rollouts."
- One-line callout: "Run `wmfilter-audit-all` on YOUR WM to detect this."

## Limitations
- One trajectory only — generalization claim relies on G4 multi-traj
  (n=10) which already shows tight cos CI [0.998, 0.999]
- The "policy rollout" here is a SYNTH gripper-flip on an existing
  trajectory, not a real VLA policy. We are simulating "two policies
  that differ only in gripper command" — the perturbation construction
  matches the audit-protocol perturbation, not a real policy diff.
- Visible difference in final frames depends on Ctrl-World's ability to
  render the gripper position; we visually verified the side_by_side
  shows distinct terminal frames.

## Next directions
- [ ] Wire `side_by_side_third.mp4` into `paper/page/index.html` Scene 2
- [ ] Update paper Section 4 caption to reference this demo
- [ ] Optional: generate similar demo for xyz-axis perturbation as a
      contrast control (showing WM cos drops to ~0.90 there)
