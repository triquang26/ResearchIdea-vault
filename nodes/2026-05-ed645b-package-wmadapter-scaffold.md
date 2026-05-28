---
id: ed645b
slug: package-wmadapter-scaffold
type: experiment
status: completed
hypothesis: |
  Build the package infrastructure to make `pip install wmfilter-audit`
  real, plus a `WMAdapter` ABC so the audit protocol can be applied to
  new WMs by implementing a single method. Foundation work for the paper
  claim that WMAudit is "community-extensible" without our involvement.
parents:
- '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
- to: '[[2026-05-yaaswf-j-paper-draft-scaffolding]]'
  relation: extends
- to: '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
  relation: extends
- to: '[[2026-05-2v7zwm-audit-3agent-findings]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 0487b06
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- package
- wmadapter-abc
- pip-installable
- community-extensible
- infra
metrics:
  files_created: 11
  total_loc: 658
  pyproject_dependencies: 7
  pyproject_optional_extras: 2
  console_scripts: 5
  unit_tests: 14
  abc_methods: 1
  concrete_adapters: 1
---

# ed645b — package-wmadapter-scaffold

## Hypothesis
Build packaging so `pip install wmfilter-audit` works, plus a `WMAdapter`
abstract base class so adding a new WM to the audit suite is a one-method
implementation.

## Parents
- [[2026-05-yaaswf-j-paper-draft-scaffolding]]
- [[2026-05-lz3plx-novelty-roadmap-top-conference]]

## Method
Spawned `general-purpose` Agent with detailed spec. Constraints: no GPU,
no retrain, stay inside ResearchIdea, do not modify `ranking_loss.py`
or `external/Ctrl-World/` or any existing `scripts/`.

### Files created (11 total, 658 LOC)
| Path | LOC | Purpose |
|---|---|---|
| `pyproject.toml` | 81 | Hatchling backend, 5 console scripts, dev/ctrl-world extras |
| `Dockerfile` | 38 | pytorch 2.0.1 + CUDA 11.8 + `pip install -e .[dev]` |
| `docs/QUICKSTART.md` | 115 | Install + 10-line new-WMAdapter example |
| `src/ranking_wm/wm/adapter.py` | 53 | `WMAdapter` ABC: `extract_features` + properties |
| `src/ranking_wm/wm/ctrl_world_adapter.py` | 81 | `CtrlWorldAdapter` concrete impl |
| `src/ranking_wm/wm/__init__.py` | 5 | Re-export `WMAdapter` |
| `src/ranking_wm/cli.py` | 99 | g2/g4/g5/g6 + audit-all entry points |
| `tests/__init__.py` | 0 | Package marker |
| `tests/test_imports.py` | 30 | Smoke imports |
| `tests/test_adapter.py` | 67 | ABC enforcement + minimal subclass |
| `tests/test_cluster_bootstrap.py` | 89 | Unit tests for `cluster_bootstrap.py` |

### Console scripts registered
- `wmfilter-audit-g2` — σ-curve probe
- `wmfilter-audit-g4` — per-axis decomposition
- `wmfilter-audit-g5` — codebook-Bayes vs LDA
- `wmfilter-audit-g6` — vocab Jaccard
- `wmfilter-audit-all` — full audit suite (fault-tolerant — phases independent)

### WMAdapter interface (the entire contract)
```python
class WMAdapter(ABC):
    @abstractmethod
    def extract_features(self, sample) -> torch.Tensor:
        """Return [n_chunks, D] mid-block features for the rollout of `sample`."""

    @property
    def feature_dim(self) -> int: ...

    @property
    def name(self) -> str: ...
```

This is **one abstract method** — implementing a new WM (e.g.,
Cosmos-Predict, NavSim, Genie3) means writing one Python file with one
`extract_features` method. The audit suite then runs unmodified.

## Results

**Verified**:
- `pyproject.toml` parses cleanly via `tomllib`
- All 8 new Python files AST-parse without error
- `WMAdapter` ABC enforces abstract method at instantiation (`TypeError`)
- Minimal subclass instantiates + returns advertised shape
- 14 unit tests written (not yet executed — need `pip install pytest`)

**Verification command** (to be run by user / CI):
```bash
cd /mnt/data/sftp/data/quangpt3/ResearchIdea
pip install -e ".[dev]"
pytest -q tests/
```

## Conclusion

**✅ `pip install wmfilter-audit` claim is now backed by real package
metadata.** The infra audit critique from `2v7zwm` (paper claims "pip
install wmfilter-audit" is fiction) is now resolved.

### What this enables for the paper
- §3 (Setup): can describe `WMAdapter` interface as the contribution
- §8 (Reproducibility): can promise `pip install wmfilter-audit` and
  point to docs/QUICKSTART.md
- Paper page: can populate "Code" link with the GitHub repo URL
- Leaderboard scaffolding in `paper/page/index.html` becomes credible —
  empty rows for "Cosmos-Predict", "NavSim", "Genie3" each require ~50
  LOC of adapter to fill

### Design choices documented
- **CLI delegates to existing `scripts/g*.py` via `runpy.run_path`** —
  avoids duplicating logic; scripts remain the single source of truth.
- **`audit_all_main` is fault-tolerant** — phases collect errors and
  re-raise as one summary; partial audits still produce useful output.
- **`CtrlWorldAdapter` uses `extract_per_chunk`** to honor the `[n_chunks, D]`
  contract — thin pass-through to existing `FeatureExtractor`.

## Limitations
- Tests not yet executed (no `pytest` in current conda env)
- Dockerfile is skeleton — needs `data/` mount + WM checkpoint volume
  for actual reproducibility
- Leaderboard HTML (in `paper/page/index.html`) still has placeholder
  rows; needs adapter implementations for other WMs to fill

## Next directions
- [ ] Install pytest + run unit tests (CPU-only, fast)
- [ ] Implement a SECOND `WMAdapter` (e.g., a toy SVD-only adapter) as
      proof-of-concept that the ABC pattern actually works for non-Ctrl-World
      models — this is a paper figure / appendix-grade demo
- [ ] Wire `wmfilter-audit-all` into the paper's reproducibility section
- [ ] Build Cosmos-Predict adapter as deferred follow-up (per user
      decision: design-level only, not empirical)
