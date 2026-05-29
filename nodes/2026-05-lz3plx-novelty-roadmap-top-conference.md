---
id: lz3plx
slug: novelty-roadmap-top-conference
type: idea
status: active
hypothesis: |
  Compose Phase D (codebook-Bayes) + E2 (action-faithfulness curve) + E3
  (chunk-2 barrier + view-asymmetric collapse) into a coherent
  top-conference submission: "Auditing & probing frozen video world models
  for offline policy selection." Identify the experiments needed to scale
  these single-traj findings into a full benchmark table, so the paper can
  claim more than the Ctrl-World paper without retraining the WM.
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: extends
- to: '[[2026-05-yhjs7y-e2-action-faithfulness-sigma-sweep]]'
  relation: extends
- to: '[[2026-05-tj5nrh-e3-long-horizon-rollout-drift]]'
  relation: extends
github-repo: null
github-branch: null
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: null
tags:
- roadmap
- novelty
- top-conference
- wmaudit-committed
- duongb-full-paper
metrics:
  direction_committed: WMAudit-protocol-paper
  decision_date: '2026-05-28'
  scope_decision: full-paper-A-tier
  empirical_wm_count: 2
  cross_wm_via: direct-cosmos-probe
  cosmos_added: true
  cosmos_node: cosxwm
  external_wm_download: vetoed
  method_attempts_failed: 3
  method_attempts_total: 3
  audit_protocol_probes: 7
  audit_protocol_axes: 5
  weight_surgery_applicable: false
  weight_surgery_note: gripper input col norms CV=1.89% — all equal; input suppression hypothesis refuted
  v5_fail_documented: true
  v5a_fail_documented: true
---

# lz3plx — novelty-roadmap-top-conference

## Hypothesis
Compose Phase D + E2 + E3 into a coherent top-conference submission about
auditing & probing frozen video world models for offline policy selection.
Identify the experiments needed to scale these single-traj findings into a
full table so the paper claims more than Ctrl-World without retraining.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Story arc for the paper

> **Title (draft)**: "Probing frozen video world models: action
> faithfulness, horizon barriers, and a parameter-free filter for
> offline policy selection"

**Section 1 (intro)**: Frozen video WMs (Ctrl-World, NavSim, etc.) are
increasingly used as offline filters/selectors for VLA policies. But it
is unclear which feature-space probes are needed to predict where these
WMs will fail when used as black-box filters.

**Section 2 (contribution 1 — quantitative faithfulness)**: We probe
action-conditioning sensitivity in feature space → E2 σ-curve. Concrete,
falsifiable test that replaces qualitative panels in Ctrl-World §3.2.

**Section 3 (contribution 2 — horizon analysis)**: We show that Ctrl-World
rollouts exhibit a **two-regime structure**: high fidelity for the first
2 chunks, then linear decay (third-view) or abrupt collapse (wrist-view).
The chunk-2 boundary is the autoregressive seam. → E3 finding.

**Section 4 (contribution 3 — view asymmetry)**: Same E3 data, but framed
as a fairness problem: any downstream WM-filter that operates on aggregate
PSNR will be misled by wrist-view dominance. We propose
per-view-confidence-weighted scoring as a fix.

**Section 5 (contribution 4 — codebook-Bayes filter)**: We show a
parameter-free WM-as-filter — train a VQ codebook ONCE on
demo+perturbation features, then at deploy time look up P(W|c) on each
candidate. No deploy-time gradient, no per-task tuning.
→ Phase D, top-1 = 1.0 on offline analog.

**Section 6 (contribution 5 — leak audit)**: Methodological — we forensic
the published Ctrl-World benchmark setup and show how a centroid-leak
artifact can produce a "head-matches-baseline" headline result.
Provide retraction discipline as a contribution.

## Experiments needed to scale to a paper table

### Already done (Phase A-E, single-traj)
- [x] Phase A: leak audit (2mes9a)
- [x] Phase B: K=4 listwise framework (r19k1o)
- [x] Phase C: VQ bottleneck (qjsq6f)
- [x] Phase D: codebook-Bayes scorer (p9kjzu)
- [x] E1: PSNR/SSIM/LPIPS reproduction (odd71s)
- [x] E2: σ-faithfulness curve (yhjs7y)
- [x] E3: chunk-2 barrier + view collapse (tj5nrh)

### TODO for paper-quality numbers (most important first)

| ID | Experiment | Why | Cost | Status |
|---|---|---|---|---|
| E4 | **K-scaling sweep** for codebook-Bayes (K ∈ {2, 4, 8, 16, 32}) | Tests graceful degradation; one line in main table per K | ~30min | ready, runs on cached features |
| E5 | **Per-axis σ-faithfulness** (xyz / rpy / gripper separately) | Refines E2; shows which channels the WM is sensitive to | ~45min | needs PerturbationSuite extension |
| E6 | **Drift-aware codebook-Bayes** — weight by per-chunk PSNR | Combines E3 + Phase D into a new method that beats uniform-weight | ~1h | needs scorer extension |
| E7 | **VAE-floor ablation** — decode VAE-roundtripped GT (no WM) on wrist | Disambiguates: is the 13.5 dB wrist plateau a VAE floor or a WM failure? Critical for E3's novelty | ~15min | cheap |
| E8 | **K-fold across val trajectories** | Error bars on EVERY headline number. Currently n=1 traj is the biggest weakness | ~6h | needs raw DROID for >1 val traj OR precompute split |
| E9 | **K=8 strict-argmax variant** of Phase D | Honest reading of codebook-Bayes — current 1.0 exploits a tie convention | ~30min | trivial code change |
| E10 | **Action-noise vs structured perturbation orthogonality** — confusion matrix between perturbation types on codebook activations | Tests whether the codebook learned a UNIVERSAL failure vocab or just memorized Gaussian noise | ~45min | needs analysis script |
| E11 | **Cross-checkpoint reproduction** — kineflow LoRA on same val | Tests how much of E1's wrist gap is checkpoint vs data | ~30min | need kineflow ckpt |
| E12 | **Compute-budget table** — params trained, GPU-hours, val accuracy, vs paper's policy filter | Establishes our recipe as 100× cheaper | trivial | aggregate numbers we already have |

### Stretch (post-paper or future work)
- [ ] **Live policy rollout** — run pi-0.5 in sim or robot, filter with codebook-Bayes, measure real success uplift. Out of scope (no policy ckpt, no robot).
- [x] **Other frozen WMs** — Cosmos-Predict2-2B added (cosxwm node). cos_before=0.99997, incoherent d_g. Architecture-comparative study now possible. NavSim / Dreamer4 / Genie3 remain stretch.

### Method attempts summary (updated 2026-05-29)

| Method | Status | Root cause of failure |
|---|---|---|
| Phase H (drift-aware codebook-Bayes) | FAIL | softmax suppresses late-chunk discriminative signal |
| Phase H' (type-aware VQ retrain) | FAIL | type supervision doesn't generalize cross-traj |
| V5 GripperCmdProjector | FAIL | same-sign positive scalar (cmd_demo, cmd_flip both positive) |
| V5a GripperCmdProjector (centered) | FAIL | trajectory-heterogeneous d_g; label-free correction is structurally hard |

Note: V5a result (`results/gripper_v5a_cv_results.json`) documents that label-free correction requires resolving per-trajectory d_g direction — this is a provability argument that strengthens the paper's audit framing.

### Weight surgery — NOT applicable (2026-05-29)

Weight inspection of `action_encoder.action_encode.0.weight` shows column norms [16.17, 16.28, 16.34, 16.79, 16.99, 16.49, 16.20], CV=1.89%. The gripper input column is NOT suppressed — weight surgery approach is ruled out. The blindness is from learned internal representation, not input gating.

## Conference fit

- **CVPR / ECCV / ICCV**: feasible if framed as "video model audit". Need
  cross-checkpoint comparison (E11) + multi-traj error bars (E8).
- **NeurIPS / ICLR**: feasible if framed as "offline WM-as-filter for VLA".
  Need policy rollout numbers (stretch) — but Phase D + E3-novelty alone
  could fit workshop track.
- **CoRL**: best fit. Robotics-specific, qualitative+quantitative novelty
  story matches their audience. Need at least E5 + E8 + E9 + E12 to be
  competitive.

## Critical-path order (recommended)

1. **E7 (VAE-floor) — RIGHT NOW** (cheap, validates E3's novelty)
2. **E4 (K-scaling) — next** (one cached run, big visible table)
3. **E9 (strict-argmax) — next** (honest reading of Phase D)
4. **E10 (perturbation-confusion) — next** (richens Phase D)
5. **E5 (per-axis σ) — next** (richens E2)
6. **E6 (drift-aware filter) — next** (composition + new method)
7. **E11 (cross-checkpoint) — needs kineflow weights**
8. **E8 (k-fold) — needs raw DROID** — blocker for paper-quality bars
9. **E12 (compute budget table) — final write-up phase**

## Risks / open questions

1. **n=1 val traj** is THE blocker. Most numbers above need >1 traj before
   they can be claimed publishable. Either precompute on more DROID
   trajectories or accept "single anchor" framing in the paper.
2. **Codebook-Bayes tie exploit**: even after E9, the result may be 0.5−0.7
   not 1.0. That's still a win vs LDA 0.5, but the headline gets weaker.
3. **kineflow LoRA**: if E11 shows kineflow recovers the wrist-view gap,
   our "wrist collapse" novelty gets reframed as a base-checkpoint
   artifact, not a fundamental WM property.

## Decision points for the user

- Run E7 first to validate E3's novelty? (Recommended)
- Run E4 (K-scaling) to build the headline table? (High leverage)
- Skip directly to E8 (k-fold)? Needs raw DROID access first.

## Next directions
- [ ] Spawn E4-E7 as separate vault nodes when started
- [ ] Once E7 validates E3, write up draft outline for Section 3 of paper
- [ ] Decide conference target → drives what's needed in E8 / E11 / E12
