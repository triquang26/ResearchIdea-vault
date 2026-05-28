---
id: pubroad
slug: publish-roadmap
type: planning
status: active
hypothesis: |
  WMAudit paper achieves CoRL 2026 workshop acceptance (4-page version) and
  ICLR 2027 main track submission (8-page version). The gripper-blindness
  finding + parameter-free GripperDirectionAmplifier + honest negative results
  form a sufficient contribution stack for a workshop. ICLR main requires at
  minimum one additional world model and a formalized protocol table/algorithm.
metrics:
  corl_workshop_target: 2026
  iclr_main_target: 2027
  current_accept_probability_corl_workshop: "WEAK ACCEPT (cuts needed)"
  current_accept_probability_iclr_main: "REJECT — single WM, stubs, filter top-1 near chance"
  accept_probability_iclr_with_second_wm: "BORDERLINE ACCEPT (~35%)"
  accept_probability_iclr_with_second_wm_plus_sim: "ACCEPT (~45%)"
parents:
- '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
- to: '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
  relation: extends
- to: '[[2026-05-iter2a-gripper-nullspace-amplifier]]'
  relation: extends
- to: '[[2026-05-jvibfx-h-drift-aware-filter-negative-result]]'
  relation: extends
- to: '[[2026-05-dkwacy-h-prime-type-aware-vq-result]]'
  relation: extends
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags:
- publish-roadmap
- corl-2026
- iclr-2027
- wmaudit-direction
- a-star-review
---

# pubroad — publish-roadmap

## Hypothesis

WMAudit paper achieves CoRL 2026 workshop acceptance and ICLR 2027 main track
submission. Hero finding (gripper-blindness, 5-fold CV rank_acc=1.000) is
confirmed. Two target conferences have different readiness requirements.

## A* Adversarial Review Summary (2026-05-29)

### CoRL 2026 Workshop — WEAK ACCEPT (6/10) with cuts

The 4-page version fits if the following are cut:
- Phase H' (type-aware VQ) — cut entirely
- Full 5-fold CV table — keep aggregate row only
- Per-axis table at sigma=0.10 — keep sigma=0.30 only
- Null-distribution table as standalone — merge as footer row in per-axis table
- Leak audit section reduced to 3 sentences in Related Work / Limitations
- Contrastive reprojector paragraph (negative sub-result inside negative sub-result)
- Related Work reduced to 6 lines (WM-as-filter + VQ-VAE only)
- GripperToken comparison row from Table 4 (leave only baseline + GDA)

Risk: If the target workshop rewards methods papers, REJECT. If it rewards
empirical findings + honest evaluation methodology, WEAK ACCEPT.

### ICLR 2027 Main Track — Current state REJECT

**Most impactful single experiment**: Second world model (+20pp accept probability)
Expected effect: SVD base (no action channel) → does NOT show gripper-blindness →
sharpens the finding to "action-conditioned WMs trained on imbalanced gripper data
develop this pathology; generic video models do not."

Effort: 3-5 days. WMAdapter ABC already scaffolded in codebase.
Accept probability: 15% (current) → 35% (with second WM) → 45% (with second WM + sim eval)

## Next Directions (ranked by impact / effort ratio)

### P0 — Blocking for any submission

1. **Bibliography: fill 8 TODO stubs** in paper/refs.bib
   - ctrlworld2025, dreamer4, navsim2024, genie3, listwise-llm, vq-vae2, pi05, mbpo
   - Effort: 4-6 hours. Zero incremental acceptance impact beyond enabling submission.

2. **Reframe binary rank_acc vs K=4 policy selection honestly**
   - rank_acc = 1.000 is binary gripper-flip discrimination, NOT K=4 policy selection
   - Phase H strict top-1 = 0.300 (uniform) → 0.100 (drift-aware), near random
   - Effort: 1-2 days of abstract + Section 6 reframing. Prevents reviewer objection.

### P1 — High impact, CoRL+ICLR

3. **Formalize WMAudit protocol as Algorithm box + 7-probe table**
   - One table: probe name | axis | input | output | PASS criterion
   - One algorithm box: practitioner can apply to new WM without reading paper twice
   - Effort: 1 day (writing task, no new experiments)
   - Impact: converts "we ran some probes" to "we propose a protocol"

4. **Title revision**
   - Workshop: "Gripper-Blind: A Frozen Video World Model Cannot See What It Cannot Rank"
   - ICLR: "WMAudit: A Probe Protocol for Offline VLA-Filter Qualification of Frozen Video World Models"
   - Both: "When Frozen World Models Are Blind: Auditing Action-Conditioned Video Models as Offline VLA Filters"

5. **Abstract revision to proposed ICLR 200-word version**
   (see notes/PUBLISH_ROADMAP.md for full text)

### P2 — ICLR main track

6. **Second world model (SVD base or kineflow LoRA)**
   - WMAdapter ABC already scaffolded (gitlog: ed645b)
   - ~5 GB download, ~3-5 days integration + probes
   - Pre-expected result: SVD base does NOT show gripper-blindness (strengthens claim)

7. **Per-layer probe of Ctrl-World U-Net**
   - Mechanistic: where inside the U-Net does gripper information die?
   - action_encode Linear(7,1024) near-zero gripper column is the root cause hypothesis
   - gradient-based attribution or per-layer cosine-faithfulness sweep on 3-4 layers
   - Effort: 2-3 days. Second-most impactful after second WM.

8. **pip install wmfilter-audit functional package**
   - pyproject.toml + entrypoints + PyPI publish + minimal docs
   - Code exists (WMAdapter ABC + tests in gitlog ed645b)
   - Effort: 2-3 days
   - Impact: converts claimed contribution into demonstrated one

### P3 — ICLR accept with sim eval

9. **Simulation evaluation (LIBERO or SimplerEnv)**
   - Demonstrate gripper-blind filter selects wrong rollout in simulation
   - 2-3 LIBERO tasks, filter makes decision, observe if correct
   - Effort: 5-7 days (cross-project surface area risk)
   - Impact: +10pp accept probability beyond second WM alone

### P4 — Writing polish (pre-submission)

10. **Horizon finding: label chunk-2 knee as exploratory, wrist plateau as confirmed**
    - chunk-2 PSNR drop 2.45 dB FAILS pre-registered 3dB threshold
    - wrist-view plateau is confirmed (not pre-registered, label as post-hoc)
    - Effort: 0.5 days

11. **Figure 1: pipeline diagram**
    - Currently placeholder. Critical for 4-page workshop version.

## Confirmed Findings (do not change)

All numbers below are final, cross-validated, do not need re-running:

| Finding | Value | Source |
|---|---|---|
| Gripper-blindness cos(demo, gripper_flip) | 0.9984 [0.9982, 0.9986] | node 9xxb8p |
| xyz-flip cos (same sigma=0.30) | 0.9014 [0.891, 0.911] | node hol0of |
| Cross-traj null floor | 0.378 | node 9xxb8p |
| GDA 5-fold CV mean_cos_after | 0.9366 ± 0.0058, CI [0.929, 0.944] | gripper_nullspace_cv5 |
| GDA 5-fold CV rank_acc | 1.0000 all folds | gripper_nullspace_cv5 |
| Phase H drift-aware top-1 | 0.100 at alpha=1.0 (FAIL, baseline 0.300) | node jvibfx |
| Phase H' VQ stratified acc | 0.726 (but leave-one-traj 0.503, FAIL) | node dkwacy |
| chunk-2 third-view PSNR drop | 2.45 dB, CI [1.39, 3.50] — FAIL on 3dB threshold | node vk81dx |
| Wrist-view plateau from chunk 4 | 16.45 dB | node vk81dx |
| View gap at chunk 6 | +6.5 dB (third vs wrist) | node vk81dx |
| G2c sigma-curve | cluster-bootstrap CIs 1.5-1.65x wider than iid | node tg6ht9 |

## Conclusion

The paper has a publishable core: gripper-blindness (cos=0.998), parameter-free
recovery (GDA rank_acc=1.000/5-fold), honest negative results (Phase H/H' both FAIL).
The workshop version is ready with cuts. The ICLR main version requires at minimum
a second WM and a formalized protocol table. See notes/PUBLISH_ROADMAP.md for
timeline and the proposed ICLR abstract.

## Limitations

- All experiments on single WM (Ctrl-World checkpoint-10000.pt, DROID dataset)
- No simulation or real-robot deployment evaluation
- Filter strict top-1 = 0.300 uniform (near random for K=4), 0.100 drift-aware (FAIL)
- The binary rank_acc=1.000 result (gripper-flip discrimination) is NOT equivalent
  to solving the K=4 policy selection task
