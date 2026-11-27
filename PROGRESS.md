# PROGRESS.md — Project-Alchemy Status Tracker

**Last Updated:** 2026-11-27  
**Most Recent Completed Work:** Read-only workspace audit, scope reconciliation with the author, and initialization of persistent project context files (`AGENTS.md`, `PROJECT_CONTEXT.md`, `PROGRESS.md`, `DECISIONS.md`).  
**Recommended Next Action:** Plan and confirm the **Chapter 3 rewrite** direction (methodology, baselines, gate formulation, 8-channel montage, safety isolation, and schedule risk) and begin acquiring full-text PDFs for `used literature/`.

---

## 1. Dissertation Section Status

| Chapter / Part | File | Status | Notes |
|---|---|---|---|
| **Front Matter** | — | Not started | Title page (use confirmed title), Declaration, Approval, Acknowledgements, Abstract (250–350 words), TOC, Lists of Figures/Tables/Abbreviations/Appendices. |
| **1.1** | `chapter1/1.1 Introduction.md` | Needs review / minor edit | Missing `# 1 Introduction` H1 header; align with finalized Chapter 3 direction. |
| **1.2** | `chapter1/1.2 Background and context of the project.md` | Draft pending author review | Verify abstract-only citations (Gao 2023, Xing & Nagarajan 2026, Mulder et al. 2026) against full texts. |
| **1.3** | `chapter1/1.3 Problem statement.md` | Draft pending author review | Align comparators if Chapter 3 adds baselines. |
| **1.4** | `chapter1/1.4 Aim.md` | Needs review | Consistent with `chapter1/`–`chapter3/` baseline; verify after Ch 3 rewrite. |
| **1.5** | `chapter1/1.5 Research objectives.md` | Needs review | 4 objectives & 4 RQs; update Objective 3 if baselines change in Ch 3. |
| **1.6** | `chapter1/1.6 Scope and limitations of the project.md` | Needs review | Check schedule/fallback statement and electrical isolation wording. |
| **1.7** | `chapter1/1.7 Feasibility Study.md` | Needs review | Clarify battery/galvanic isolation in 1.7.1; verify active dry-electrode wiring & actual quotes in 1.7.2. |
| **1.8** | `chapter1/1.8 Significance and motivation for the project.md` | Draft pending author review | Consistent with current baseline; verify after Ch 3 rewrite. |
| **1.9** | `chapter1/1.9 Work plan.md` | Needs review | Nov 2026–May 2027 (16 active weeks); verify realism of Weeks 1–4 PCB + ethics timeline. |
| **1.10** | `chapter1/1.10 Conclusion.md` | Needs review | Update summary if Ch 3 changes methodology/baselines. |
| **2.1** | `chapter2/2.1 Introduction.md` | Draft pending author review | Re-check alignment after Ch 3 rewrite. |
| **2.2** | `chapter2/2.2 Review of relevant literature.md` | Draft pending author review | 8 of 13 sources checked via abstract only; needs full-text verification. |
| **2.3** | `chapter2/2.3 Discussion of similar projects or systems.md` | Draft pending author review | Align baseline discussion with Ch 3 rewrite. |
| **2.4** | `chapter2/2.4 Identification of gaps or areas for improvement.md` | Draft pending author review | `Section 2.4 Consensus search report.md` could not retrieve 6/7 target counterexample papers; full-text verification required. |
| **2.5** | `chapter2/2.5 Conclusion.md` | Draft pending author review | Re-check bridge to Ch 3 after rewrite. |
| **3.1** | `chapter3/3.1 Introduction.md` | **Scheduled for rewrite** | Currently contains duplicated `# 3 Methodology` / `## 3.1 Introduction` block (lines 1–11). |
| **3.2** | `chapter3/3.2 Research methodology or software development process.md` | **Scheduled for rewrite** | Revisit $N = 1$ personal-only risk & missing Chapter 2 baselines. |
| **3.3** | `chapter3/3.3 Methods and techniques.md` | **Scheduled for rewrite** | Specify exact 8-ch montage, trial/session counts, isolation, gate math, and baseline suite. |
| **3.4** | `chapter3/3.4 Tools and technologies.md` | **Scheduled for rewrite** | Confirm active vs. passive dry electrode support and isolation hardware. |
| **3.5** | `chapter3/3.5 Project requirements and design considerations.md` | **Scheduled for rewrite** | Update safety/isolation and verification specifications. |
| **3.6** | `chapter3/3.6 Conclusion.md` | **Scheduled for rewrite** | Update after 3.2–3.5 rewrite. |
| **Ch 4** | — | Not started | Analysis and Design (ML deployment & prototype architecture per UZ template). |
| **Ch 5** | — | Not started | Results (pending hardware build, ethics/safety clearance, data collection & evaluation). |
| **Ch 6** | — | Not started | Discussion. |
| **Ch 7** | — | Not started | Conclusion and Future work. |
| **Appendices** | — | Not started | Appendix A (data collection templates), Appendix B (user manual), Appendix C (source code). |

## 2. Literature & Verification Backlog

- [ ] Download full-text PDFs for all cited papers into `used literature/` (or link via Zotero Desktop).
- [ ] Verify claims and exact metadata (including `Al-Alousi et al., 2026` co-author initials and `Liu et al., 2026` publication status) in `used literature/citation_ledger.md` and `used literature/chapter1-2_references.ris`.
- [ ] Reconcile unused RIS entries (`Altaheri et al., 2023`, `Carrara & Papadopoulo, 2024`, `Nguyen et al., 2025`) vs. actually cited sources.
- [ ] Verify working research gap against full texts of Xing & Nagarajan (2026), Mulder et al. (2026), Liu et al. (2026), Haridharan et al. (2026), and Banville et al. (2022).
- [ ] Confirm Python 3.11+ environment to run `source-checker` and `writting-skills` linters.

## 3. Engineering & Compliance Backlog

- [ ] Finalize 8-channel 10–20 montage and dry-electrode type (active vs. passive) for custom ADS1299 PCB schematic.
- [ ] Define galvanic/battery isolation and input-protection circuit for electrical safety.
- [ ] Submit ethics application and prepare whole-system electrical-safety assessment.
- [ ] Bench-test ADS1299 acquisition + Raspberry Pi 4 250 Hz SPI pipeline.
- [ ] Implement offline decoding/gating pipeline, Pi 4 replay profiler, diagnostic web dashboard, scanning computer UI, and robotic arm controller with independent physical stop.

## 4. Workspace Housekeeping Backlog (Awaiting Explicit Trigger)

- [ ] Decide how to handle unstaged `git` deletions (`D`) of legacy tracked files vs. untracked current directories.
- [ ] Decide whether to register `writting-skills/.agents/skills/` into `.agents/skills/` and fix `.agents/skills/SKILL.md` folder nesting.
- [ ] Confirm APA 7th permission with supervisor vs. UZ template Harvard specification.
