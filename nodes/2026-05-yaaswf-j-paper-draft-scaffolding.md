---
id: yaaswf
slug: j-paper-draft-scaffolding
type: experiment
status: active
hypothesis: |
  Phase J — Paper draft scaffolding for CoRL/ICLR submission. Convert the
  vault findings (Phases A→D + E1-E11 + Phase G preliminary) into LaTeX
  paper skeleton + project page HTML. Goal: every claim in the paper draft
  must trace back to a specific vault node with concrete numbers; every
  TODO marker in the draft corresponds to either a not-yet-run experiment
  (Phase H) or an n=10 multi-traj re-eval (after Phase F completes).
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
# Roadmap parent (also direct parent)
- to: '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
  relation: extends
# Section 3 — Setup (multi-traj split + Phase F data source)
- to: '[[2026-05-7733mx-f-multi-traj-precompute]]'
  relation: extends
# Section 3 — E1 reproduction (PSNR/SSIM/LPIPS reference)
- to: '[[2026-05-odd71s-e1-reconstruction-psnr-ssim]]'
  relation: extends
# Section 4 — Action faithfulness probes
- to: '[[2026-05-yhjs7y-e2-action-faithfulness-sigma-sweep]]'
  relation: extends
- to: '[[2026-05-z2iwzd-e5-per-axis-faithfulness-gripper-blind]]'
  relation: extends
- to: '[[2026-05-tg6ht9-g2-sigma-bands-multi-traj]]'
  relation: extends
- to: '[[2026-05-hol0of-g4-per-axis-bands-multi-traj]]'
  relation: extends
# Section 5 — Horizon analysis
- to: '[[2026-05-tj5nrh-e3-long-horizon-rollout-drift]]'
  relation: extends
# Section 6 — Codebook structure & filter recipes
- to: '[[2026-05-r19k1o-counterfactual-listwise-k4]]'
  relation: extends
- to: '[[2026-05-qjsq6f-vq-bottleneck-head]]'
  relation: extends
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: extends
- to: '[[2026-05-f5l0ne-e9-strict-argmax-honest-readhead]]'
  relation: extends
- to: '[[2026-05-675dcb-e10-perturbation-confusion-disentangled-vocab]]'
  relation: extends
- to: '[[2026-05-zpm1yz-e11-code-to-pert-linear-probe]]'
  relation: extends
- to: '[[2026-05-srkbf0-g5-bayes-vs-lda-multi-traj]]'
  relation: extends
- to: '[[2026-05-9l5hwk-g6-vocab-jaccard-multi-traj]]'
  relation: extends
- to: '[[2026-05-r9wmr4-g7-probe-multi-traj]]'
  relation: extends
# Section 8 — Leak audit & methodology
- to: '[[2026-05-2mes9a-fair-baselines-leak-fix]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 95d2a2b
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: null
tags:
- paper-draft
- corl-iclr-prep
- writeup
- wmaudit-direction
- intro-rewrite-pending
metrics:
  paper_sections: 8
  paper_figures: 6
  bibtex_stubs: 8                # updated 2026-05-29: 8 TODO full-cite entries in refs.bib
  vault_findings_cited_old: 11
  vault_findings_cited_new: 18   # adds 2v7zwm 9xxb8p lydvql ypp5nl jvibfx dkwacy muvo2k vk81dx (audit + n=10 + math fixes + negatives)
  todo_markers_old: 8
  todo_markers_remaining: 12     # updated 2026-05-29 after A* review: main text todos (acknowledgments, cross-wm, URL, figures, 4 related-work stubs, 2 method stubs)
  sections_written: 5            # Sec 3 Setup, Sec 4 Faithfulness, Sec 5 Horizon, Sec 6 GDA, Sec 7 Negatives
  sections_stub_only: 3          # Sec 1 Intro, Sec 2 Related Work, Sec 8 Leak Audit (partial)
  cv5_rank_acc: 1.0000           # 5-fold CV rank_acc = 1.000 all folds
  cv5_mean_cos_after: 0.9366     # mean cos_after = 0.9366 ± 0.0058
  cv5_ci_lo: 0.9293
  cv5_ci_hi: 0.9436
  phase_h_strict_top1_drift_aware: 0.100   # FAIL, baseline 0.300
  phase_h_prime_stratified_acc: 0.726       # FAIL: leave-one-traj 0.503 < 0.60
  a_star_review_done: true
  a_star_corl_verdict: "WEAK ACCEPT (6/10 with cuts)"
  a_star_iclr_verdict: "REJECT — single WM, stubs, filter top-1 near chance"
  intro_draft_written: true
  intro_draft_path: notes/INTRO_DRAFT.md
---

# yaaswf — j-paper-draft-scaffolding

## Hypothesis
Convert the vault findings into LaTeX paper skeleton + project page HTML.
Every claim traces back to a vault node; every TODO marker corresponds
to either a not-yet-run experiment or an n=10 multi-traj re-eval.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]
- [[2026-05-lz3plx-novelty-roadmap-top-conference]]

## Section → Source-Node Mapping

The paper draft is a *meta* node — each section builds on specific
upstream experiment nodes. Reviewers/readers can traverse the DAG from
this node to find concrete evidence for every claim.

| Paper section | Source vault nodes | What's cited |
|---|---|---|
| **Sec 1 Intro** | (overarching narrative) | C1–C5 contribution map |
| **Sec 2 Related work** | — | external (Ctrl-World, VQ-VAE, IB, RankNet, MBPO) |
| **Sec 3 Setup** | `7733mx` (Phase F precompute), `odd71s` (E1 reproduction confirms checkpoint quality) | val-fold split methodology, paper-comparable PSNR baseline |
| **Sec 4 Faithfulness** | `yhjs7y` (E2 σ-curve), `z2iwzd` (E5 per-axis xyz-dom/gripper-blind), `tg6ht9` (G2 multi-traj σ bands), `hol0of` (G4 multi-traj per-axis bands) | quantitative σ-curve, gripper-blind cos=0.998, multi-traj CI |
| **Sec 5 Horizon** | `tj5nrh` (E3 chunk-2 barrier + view-asymmetric collapse) + G3 (TBD) | −4.6 dB cliff at chunk_idx=2; wrist 13.5 dB plateau |
| **Sec 6 Codebook & filter** | `r19k1o` (B K-way), `qjsq6f` (C VQ), `p9kjzu` (D codebook-Bayes), `f5l0ne` (E9 strict-argmax), `675dcb` (E10 disentangled vocab), `zpm1yz` (E11 probe), `srkbf0` (G5 LDA-vs-Bayes), `9l5hwk` (G6 multi-traj Jaccard), `r9wmr4` (G7 multi-traj probe) | I(c;y)=0.408 nats, Jaccard 0.030, top-1 1.0/0.2, LDA-vs-Bayes complementarity |
| **Sec 7 Drift-aware** | (Phase H — TBD) | drift-aware filter vs uniform |
| **Sec 8 Leak audit** | `2mes9a` (Phase A leak audit, contradicts `c06bl7`) | 3-layer retraction discipline |

Every `extends` link in this node's frontmatter matches a row in the
table above. To verify in graph view: `/exp-traverse --from=yaaswf
--direction=neighborhood` shows all source nodes reachable in 1 hop.

## Method

Spawned `general-purpose` Agent with `notes/REPORT_VQ_LISTWISE.md` as
source of truth. Agent produced 4 files under `paper/`:

1. **`paper/main.tex`** — LaTeX skeleton (8 sections, abstract, 14 bibtex stubs)
   - Sec 1 Introduction
   - Sec 2 Related work (Ctrl-World, RankNet, VQ-VAE, IB, MBPO)
   - Sec 3 Setup (Ctrl-World, droid_subset_100, val-fold split)
   - Sec 4 Action-faithfulness probes (E2 σ-curve + E5 per-axis)
   - Sec 5 Horizon analysis (E3 chunk-2 + view-asymmetric)
   - Sec 6 Codebook structure & filter recipes (C/D/E9/E10/G5)
   - Sec 7 Drift-aware method (Phase H — placeholder)
   - Sec 8 Leak audit & methodology (Phase A retraction discipline)
2. **`paper/abstract_for_arxiv.md`** — 200-word arxiv abstract.
3. **`paper/figures/README.md`** — 6 figures with source paths + regen instructions.
4. **`paper/page/index.html`** — Tailwind-CDN single-page project page with
   4 interactive demo placeholders (gripper-blind σ slider, chunk-2 horizon
   player, t-SNE vocab scatter, drift-aware 4-candidate breakdown).

### Commit
- outer-repo SHA: `95d2a2b` (branch `exp/fzo2ww-phase-e-paper-reproduction`)
- Commit message: "paper: add LaTeX skeleton + project page demo HTML +
  figures README — CoRL/ICLR draft scaffolding"

### Constraints honored
- No vault nodes other than this one (paper-prep meta work).
- No code in `src/ranking_wm/` modified.
- No compute jobs launched.
- Numbers in draft come directly from `notes/REPORT_VQ_LISTWISE.md` —
  zero fabricated values.

## Results

### TODO markers in draft — UPDATED 2026-05-28 after audit

Resolved (data now available):
- [x] Phase H drift-aware filter results → `jvibfx` documents FAIL; intro reframes as negative
- [x] Final n=10 multi-traj numbers → all G* re-ran @ n=10 + cluster bootstrap via `lydvql`
- [x] G1 multi-traj recon table → `muvo2k` (third PSNR 25.81 [24.5, 27.0])
- [x] G3 multi-traj per-chunk PSNR(t) → `vk81dx` (chunk-2 knee +2.45 dB)

New uncovered (need writing):
- [ ] Intro REWRITE per `notes/INTRO_DRAFT.md` (this commit)
- [ ] Phase H' negative result section (`dkwacy`)
- [ ] Math fix #1 — cos null floor (`9xxb8p`) → Table 1 in §4
- [ ] Math fix #2 — proper Bayes naming (`ypp5nl`) → §6 footnote
- [ ] Math fix #3 — cluster bootstrap (`lydvql`) → §3 methodology
- [ ] "Barrier" → "knee" rename throughout §5
- [ ] WMAdapter interface description → §3
- [ ] `paper/refs.bib` from scratch (25 cite{} keys unresolved)
- [ ] Compute-budget table (J1 — Phase J)
- [ ] Fig 1 pipeline diagram + leaderboard scaffolding
- [ ] Author + arxiv + code links (after de-anon)
- [ ] Real-robot future-work + cross-WM future-work discussion

### Honest framing established in draft
- Codebook-Bayes is presented as **OOD rejector** (strict 0.2, favor-winner
  1.0 reported side-by-side, per E9 + G5).
- Ridge-LDA is **strict-argmax winner** (G5 strict top-1 = 1.0).
- The two methods are **complementary**, not competing.
- Phase A leak audit and retraction discipline is a standalone section
  (Sec 8) — methodological contribution.

## Conclusion
Paper draft scaffolding complete for Sections 3-7. Sections 1, 2, 8 are
partial stubs. A* adversarial review (2026-05-29) verdict: WEAK ACCEPT
for CoRL 2026 workshop with cuts; REJECT for ICLR 2027 main (single WM,
bibliography stubs, filter strict top-1 near random). Path to ICLR main:
second WM (SVD base, 3-5 days) + formalized protocol table (1 day) +
bibliography stubs (4-6h). See node pubroad for full publish roadmap.

## Plots
<!-- N/A — this node is documentation-prep, not an experiment -->

## Limitations
- Skeleton-only; no real writing done yet. Each section currently has
  placeholder paragraphs + TODOs.
- Numbers may change when Phase G is re-run with n=10 (rather than n=3
  preliminary).
- Project page demos are HTML placeholders only — no actual video players
  or t-SNE plot wired up yet.

## Next directions

### P0 — Blocking for any submission
- [ ] Fill 8 bibliography stubs in `paper/refs.bib` (4-6h)
- [ ] Reframe binary rank_acc vs K=4 policy selection in abstract + Sec 6 (1-2 days)

### P1 — CoRL workshop ready
- [ ] Add Algorithm box + 7-probe table (protocol formalization, 1 day)
- [ ] Cut Sec 7 to Phase H only (cut Phase H' and contrastive projector paragraph)
- [ ] Cut full 5-fold CV table to aggregate row only
- [ ] Reduce Related Work to 6 lines
- [ ] Title revision (see node pubroad for 3 options)
- [ ] Generate Fig 1 pipeline diagram

### P2 — ICLR main
- [ ] Second WM: SVD base via WMAdapter ABC (3-5 days, see node ed645b)
- [ ] Per-layer probe of Ctrl-World U-Net (2-3 days)
- [ ] pip install wmfilter-audit functional package (2-3 days)

### Tracking
- [ ] All figures via `paper/figures/regen.sh` (to be written)
- [ ] Wire up 4 interactive demos in `paper/page/index.html`
- [ ] Compile `main.tex` verify all `\cite` resolve
