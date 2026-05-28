---
id: 2v7zwm
slug: audit-3agent-findings
type: experiment
status: completed
hypothesis: |
  Three-agent parallel audit (math rigor / empirical evidence / infra
  completeness) of the WMAudit paper draft to determine A*-conference
  readiness. Surface ALL reviewer-bait issues before submission.
  Decisions: pursue Đường B (full paper A*, ~3-5 weeks); fix math gaps
  in priority order; Phase H FAIL → try Phase H' type-aware VQ.
parents:
- '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
- to: '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
  relation: contradicts
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: contradicts
- to: '[[2026-05-z2iwzd-e5-per-axis-faithfulness-gripper-blind]]'
  relation: contradicts
- to: '[[2026-05-hol0of-g4-per-axis-bands-multi-traj]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- audit
- math-rigor
- empirical-evidence
- infra-completeness
- retraction-cascade
- duongb-full-paper
metrics:
  agents_dispatched: 3
  math_status: GAPS
  empirical_status: MODERATE_LEANING_WEAK
  infra_status: PARTIAL
  critical_issues: 4
  fixable_with_existing_data: 3
  needs_new_experiments: 1
---

# 2v7zwm — audit-3agent-findings

## Hypothesis
Honest pre-submission audit. Identify reviewer-bait issues across math,
empirical evidence, and infrastructure. Choose paper direction based on
findings.

## Parents
- [[2026-05-yaaswf-j-paper-draft-scaffolding]]
- [[2026-05-lz3plx-novelty-roadmap-top-conference]]

## Method
Spawned 3 general-purpose Agents in parallel:
1. **Math rigor agent** — read REPORT_VQ_LISTWISE.md, paper/main.tex, ranking_loss.py, vq_head.py, codebook_analysis.py, recon_metrics.py, perturbations.py + all bootstrap-related code
2. **Empirical evidence agent** — read results/*.md, all 31 vault nodes, /tmp/run_post_f.log, paper/main.tex TODO markers
3. **Infra completeness agent** — read .experiments/nodes/* (31), paper/main.tex, paper/figures/, paper/page/index.html, scripts/, git state

## Results

### Math Rigor Agent (Status: GAPS)

**Top 3 mathematical issues:**

1. **C1 cos(W,L)=0.998 missing null distribution** (`scripts/g4_per_axis_bands.py:54`, `g2_sigma_bands.py:50`)
   - Computed on raw pooled 1280-dim mid_block feature, no centering, no whitening
   - In high-dim diffusion latents, bulk component dominates → cos ≈ 0.99 for unrelated pairs is GENERIC, not a property of gripper channel
   - Without `cos(demo_traj_i, demo_traj_j)` null baseline, C1 reduces to "gripper noise moves the feature less than xyz noise" — much weaker claim

2. **Plackett-Luce loss in `ranking_loss.py:153-179` is degenerate**
   - Line 162: pools per-sample scores via `head(f).mean()` BEFORE listwise log-softmax
   - Wrong reduction: should be per-sample PL likelihood across K candidates within a list
   - Kendall-τ at lines 173-176 actually computes concordance fraction (not τ ∈ [-1, 1])

3. **"Codebook-Bayes" is NOT a Bayes rule** (`codebook_analysis.py:184-185`)
   - Formula `p_w_given_c = (n_w + α) / (n_w + n_l + 2α)` assumes balanced prior P(W)=P(L)=0.5
   - But actual counts: 25 W vs 75 L per list (unbalanced)
   - Proper posterior: `log P(W|c)/P(L|c) = log P(c|W)/P(c|L) + log P(W)/P(L)`
   - Top reviewer will flag misuse of "Bayes" term

**Other statistically dubious claims:**
- σ ∝ √σ small-σ regime: claimed in REPORT_VQ_LISTWISE.md but no log-log fit, no slope CI
- Bootstrap CIs in G2/G3/G4 unpaired and pool seeds×trajectories i.i.d. → violates clustering structure, anticonservative
- G5 "Δ = −1.000 CI [-1.00, -1.00]" with n=3 is degenerate point mass
- MI(c;y)=0.408 nats: plug-in entropy on N=140, K=256 → Miller-Madow bias ≈ 0.9 nats > reported MI (likely all bias)
- "Pre-registered" claim: no commit predating H2 run with the threshold in it

**Publishable as-is**: leak audit diagnosis (correct), VQ-EMA update (textbook), RankNet pairwise (correct), Chunk-2 horizon empirical observation, Ridge-LDA closed-form (correctly implemented).

### Empirical Evidence Agent (Status: MODERATE leaning WEAK)

**Per-contribution:**
- **C1 Gripper-blindness (G4)**: STRONG. n=30 (10 trajs × 3 seeds), bootstrap n=1000, gripper cos CI [0.9982, 0.9988] at σ=0.3. xyz Δ=25.3 vs gripper Δ=3.1 = ~8× separation. (BUT: needs null baseline per math audit)
- **C2 Audit protocol**: MODERATE. G2 σ-curve shows E2 single-traj OUT of multi-traj CI at 4/5 σ values → single-traj numbers in paper are biased high
- **C3 Phase H drift-aware filter**: **FAILED.** `results/h_drift_aware_eval.md`: Δ strict_top1 = −0.2, CI [−0.6, +0.2]. Pre-reg required Δ ≥ +0.05 with CI excludes 0. drift-aware LOSES to uniform across all α ∈ {0.5, 1.0, 2.0}.
- **C4 Codebook structure**: MODERATE. G6 mean Jaccard 0.072 ± 0.051 — passes <0.10 but std nearly matches mean. G7 (`results/g7_probe_bands.md`): stratified 0.239, leave-one-traj 0.136, pre-reg >0.6 → FAILS by 2.5-4×. **Codebook structure does NOT generalize cross-trajectory.**

**Top 3 evidence gaps:**
1. Phase H is the paper's METHOD contribution and it FAILED pre-reg (`paper/main.tex:393` still says TBD)
2. Cross-trajectory generalization is broken (G7 acc 0.136 leave-one-traj)
3. Codebook-Bayes strict top-1 = 0.1 on multi-traj (lost to LDA 0.7), but paper Table 4 + abstract leads with single-traj favor-winner 1.0 — misleading

**G3a chunk-2 cliff UNDER-shoots threshold**: pre-reg ≥3 dB, measured +2.45 dB. Paper says "barrier" but it's a "knee" multi-traj.

### Infra Completeness Agent (Status: PARTIAL)

**Top 3 infra gaps:**
1. **No package metadata**: `find -name pyproject.toml` empty. Plan's claim of `pip install wmfilter-audit` is FICTION. No environment.yml, no Dockerfile, no tests/.
2. **Paper is scaffold not draft**: `paper/main.tex` has **25 \todo{} markers** + **0 resolved bib entries** + no `.bib` file. Reference list is hand-written `\bibitem` stubs. Will NOT compile cleanly.
3. **No WMAdapter abstraction**: `src/ranking_wm/wm/` is Ctrl-World-specific. `grep "class WM" src/ranking_wm/wm/`returns nothing. Cross-WM applicability claim is design-level only.

**Vault DAG issues:**
- 11 completed nodes have `github-commit: null` (audit trail broken for ~1/3 of DAG)
- `fzo2ww` parent stays status=active when all children completed (stale)
- Phase G nodes share one branch `exp/fzo2ww-phase-e-paper-reproduction` instead of unique `exp/<id>-<slug>` branches
- `tmzcnn` has duplicate `tags:` key — malformed YAML
- `extended-by` relation used (only `extends/contradicts/replicates` per skill spec)

## Conclusion
**Status: NOT publishable as-is at A*-tier**.

The audit work itself is publishable: gripper-blind diagnostic (with null fix), leak-fix methodology, horizon asymmetry are clean, honest, multi-traj-verified findings.

**The proposed METHOD contribution (drift-aware Phase H) is a documented negative result.** The paper as currently drafted oversells the codebook-Bayes filter using its single-traj favor-winner number; the multi-traj strict number (0.1) is the truth and must lead.

**User decision (Đường B, full paper A*, ~3-5 weeks)**:
1. Fix math gaps in priority order:
   - (a) null distribution for cos(W,L) — CRITICAL, cheap
   - (b) rename "codebook-Bayes" → "smoothed log-frequency-ratio scorer" OR add explicit prior — CRITICAL
   - (c) cluster bootstrap for G2/G3/G4 — moderate
   - (d) Miller-Madow MI + Kendall-τ fix — minor
2. Phase H reported as honest negative result
3. Try Phase H' (type-aware VQ head retrain — NOT WM retrain) as backup method
4. Build real `pyproject.toml` + `WMAdapter` ABC + tests
5. Resolve 25 TODOs in `paper/main.tex` + create `paper/refs.bib`
6. Update vault: backfill 11 missing `github-commit`, flip `fzo2ww` to completed, fix Phase G branches

## Next directions
- [x] **math-null-cos-baseline (Task #34)** — DONE, see [[2026-05-9xxb8p-g4b-null-cos-baseline]]. C1 SURVIVES rigor: gripper cos 0.998 [0.998, 0.999] vs null floor 0.378 [0.343, 0.415]; gap = +0.620
- [ ] math-rename-codebook-bayes (Task #35)
- [ ] math-cluster-bootstrap (Task #37)
- [ ] phase-h-prime-type-aware-vq (Task #36)
- [ ] package-pyproject-wmadapter (Task #39)
- [ ] paper-rewrite-bib-todos (Task #40)
