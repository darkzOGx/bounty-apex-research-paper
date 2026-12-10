# Bounty-Apex: Finetuned Bug Bounty Harness (Research Paper)

**Evidence Provenance, Adversarial Falsification, and Cryptographic Authority in AI-Assisted Bug Bounty Research**

*Haithem Abdelfattah · December 2026 · Longitudinal Systems & Empirical Case Study (July–December 2026)*

---

## Read the Paper

👉 **[Read the Full Research Paper (`PAPER.md`)](./PAPER.md)**

## Overview

A bug bounty researcher working with AI-assisted tooling must answer two asymmetric questions: **Is the observed behavior real?** and **Is the evidence strong enough to ask an external security team to act on it?**

**BOUNTY-APEX** is a finetuned multi-model research harness and evidence workbench developed and iterated across July–December 2026 for authorized security research. Instead of optimizing for raw hypothesis volume or model self-agreement, BOUNTY-APEX uses software invariants to enforce scope/eligibility separation, fresh-context blind falsification, independent judging (`Judge ≠ Hunter/Driver`), SHA-256 hash-bound review invalidation, atomic budget locks, and distinct non-active SQLite dispositions—while keeping final submission authority strictly human (`autoSubmit = false`).

### Highlights from the 2026 Field Record

| Observation | Verified Record | Key Takeaway |
|---|---|---|
| **Authorized Submissions** | **33** operator-reported submissions (Jul–Oct 2026) | Sustained single-operator field usage; unresolved external dispositions are never counted as losses. |
| **Confirmed Resolution** | **Mozilla** resolved report (**\$4,000** gross award, triaged Oct 5) | Preceded Discovery V3 and helped shape V3's impact contract rather than validating V3 retroactively. |
| **Integrity vs. Proof Audit** | Oct 25 V5 packet: **58/58** SHA-256 hashes & **69/69** local assertions — **Held** | Exposed distributed verifier path dependency, premature timing run, and missing actor attribution. |
| **Operational Acceptance Paradox** | **1,204** tests (policy refusal) & **1,533** tests (Windows `os.getppid()` block) | Passing automated test totals cannot certify account policy compatibility or host launchability. |
| **Architectural Simplification** | **96** tools / **16** scout lanes → **4-core** localhost workbench | Retained every evidence invariant while removing signing fragility, tool sprawl, and hardcoded stale models. |

---

## Figures Included in the Paper

All charts and architectural figures are located in [`./figures/`](./figures/):

1. **[Figure 1 · Why Evidence Rigor Outweighs Hypothesis Volume](./figures/fig1-evidence-rigor-funnel.jpg)** — GitHub Security Lab benchmark (`n = 91`) alongside the October 25 V5 packet audit (`58/58` hashes vs. 3 held provenance gaps).
2. **[Figure 2 · 2026 Release Progression & The Operational Acceptance Paradox](./figures/fig2-release-progression-paradox.jpg)** — Non-cumulative test counts across five dated release snapshots (`830` → `1,533`) and field chronology.
3. **[Figure 3 · BOUNTY-APEX Architecture: Isolation, Blind Falsification & Cryptographic Authority](./figures/fig3-system-architecture.jpg)** — End-to-end intake, fresh-context blind wall, independent judging, SQLite WAL ledger, and human submission gate.
4. **[Figure 4 · Architectural Simplification & Campaign Intent Shaping](./figures/fig4-simplification-and-intent-profiles.jpg)** — Private harness pruning (`Oct → Dec 2026`) and how Campaign Intent Profiles (`High/Crit Sniper` vs. `Full Disclosure Sweep`) deterministically rewrite scope, gates, and output shape.
5. **[Figure 5 · 10-Gate Evidence Engine (Jev/Apex) & Proposed Controlled Evaluation](./figures/fig5-ten-gates-and-benchmark.jpg)** — Separating observation, causality, and impact alongside the proposed 3-arm rotated comparative study.

![Figure 3: BOUNTY-APEX Architecture](./figures/fig3-system-architecture.jpg)

---

## Repository Contents

```text
bounty-apex-research-paper/
├── README.md        # Overview, key highlights, and figure index
├── PAPER.md         # Full 8-section research paper with embedded figures & formal metrics
├── CITATION.cff     # Citation metadata (GitHub "Cite this repository")
├── LICENSE          # MIT License
└── figures/         # 5 high-resolution publication charts and architectural diagrams
```

## Responsible & Authorized Use

BOUNTY-APEX is documented and designed strictly for **authorized security research** operating under explicit scope, safe harbor, and program rules. Private target identities, submission contents, and non-public program artifacts are excluded from this public repository.

## Citation

```bibtex
@techreport{abdelfattah2026bountyapex,
  author      = {Haithem Abdelfattah},
  title       = {Bounty-Apex: Finetuned Bug Bounty Harness --- Evidence Provenance, Adversarial Falsification, and Cryptographic Authority in AI-Assisted Bug Bounty Research},
  year        = {2026},
  month       = dec,
  url         = {https://github.com/darkzOGx/bounty-apex-research-paper}
}
```
