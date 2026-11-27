# DECISIONS.md — Research & Engineering Decision Log

Append new entries chronologically (`DEC-001`, `DEC-002`, ...) whenever a technical, methodological, or structural decision is made or superseded.

---

### DEC-001 — Confirmed Dissertation Title
- **Date:** 2026-11-27
- **Status:** Confirmed
- **Decision:** Set the official working dissertation title to: *Selective Command Filtering in an Eight-Channel Motor Imagery Brain–Computer Interface*.
- **Context:** No title existed inside the `chapter1/`–`chapter3/` Markdown files, while the onboarding prompt and `reference material/GabrielJNdlovu_Chapter1-2.docx` carried two different titles.
- **Affected Files:** `PROJECT_CONTEXT.md`, future Title Page and Front Matter, `chapter1/`–`chapter3/` consistency checks.

### DEC-002 — Authoritative Baseline Direction (`chapter1/`–`chapter3/`)
- **Date:** 2026-11-27
- **Status:** Confirmed (with Chapter 3 open for revision)
- **Decision:** Adopt the direction established in `chapter1/`, `chapter2/`, and `chapter3/` (custom 8-channel ADS1299 PCB, dry-electrode cap, Raspberry Pi 4, 250 Hz $N = 1$ personal EEG, live robotic-arm and scanning computer control) as the active project baseline, superseding the onboarding prompt's PiEEG-8 / wet Ag/AgCl / Stage A public-dataset plan.
- **Alternatives Considered:** (a) Two-stage PiEEG-8 + wet Ag/AgCl + BCI Competition IV-2a / OpenBMI benchmarking from the recovery prompt; (b) `GabrielJNdlovu_Chapter1-2.docx` intermediate draft (PiEEG-8 + dry electrodes + BCI IV-2a).
- **Trade-offs & Risks Flagged:** Custom ADS1299 PCB design, electrical-safety certification, and $N = 1$ personal-EEG-only evaluation create a single-point schedule/failure risk if hardware or ethics clearance slips, and require careful galvanic isolation design. Chapter 3 will be jointly rewritten next to refine the methodology, baselines, and risk mitigations.
- **Affected Files:** `chapter1/*`, `chapter2/*`, `chapter3/*`, `PROJECT_CONTEXT.md`.

### DEC-003 — Citation Format: APA 7th Edition
- **Date:** 2026-11-27
- **Status:** Confirmed by Author *(supervisor confirmation against template recommended)*
- **Decision:** Use **APA 7th edition** author–date citations across all dissertation chapters and Zotero exports.
- **Alternatives Considered:** Harvard Referencing Style as written in `reference material/DCE Project template.docx`.
- **Trade-offs:** Matches existing `chapter1/`–`chapter3/` drafts and RIS tracking, but diverges from the UZ template's Harvard note; requires supervisor/departmental confirmation prior to final submission.
- **Affected Files:** All dissertation chapters, `used literature/citation_ledger.md`, Zotero bibliography.

### DEC-004 — Strict Post-2022 Literature Policy
- **Date:** 2026-11-27
- **Status:** Confirmed
- **Decision:** All referenced academic sources must be published from **2022 onward**; do not introduce pre-2022 foundational citations.
- **Alternatives Considered:** Allowing pre-2022 foundational citations (e.g., original CSP or dataset papers) as flagged exceptions.
- **Trade-offs:** Keeps literature current, but requires citing recent (2022+) peer-reviewed papers or surveys when defining classical methods (such as CSP, shrinkage LDA, and Mahalanobis distance) in Chapter 3.
- **Affected Files:** `chapter2/*`, `chapter3/*`, `used literature/*`.

### DEC-005 — Institutional Template Precedence & Persistent Context Architecture
- **Date:** 2026-11-27
- **Status:** Confirmed
- **Decision:** Enforce `reference material/DCE Project template.docx` over `reference material/main_ref.pdf` for all structural requirements, and maintain four root-level context files (`AGENTS.md`, `PROJECT_CONTEXT.md`, `PROGRESS.md`, `DECISIONS.md`) to prevent context loss across sessions.
- **Affected Files:** `AGENTS.md`, `PROJECT_CONTEXT.md`, `PROGRESS.md`, `DECISIONS.md`.

### DEC-006 — Dual-Representation Rule for Microsoft Word Copy-Paste Output
- **Date:** 2026-11-27
- **Status:** Confirmed
- **Decision:** Keep workspace files (`chapter1/`–`chapter7/*.md`) in valid Markdown + LaTeX, while always presenting dissertation text in chat as clean, rendered, Microsoft Word copy-paste-ready prose (no exposed raw Markdown/LaTeX/backticks, Unicode math notation + separate Word Equation Editor notation where needed, exact technical identifiers, strict word-for-word preservation during formatting-only conversions, and Times New Roman 12-pt / native Word equations when generating `.docx` files).
- **Affected Files:** `AGENTS.md` (Section 7), all future chat presentations of dissertation sections.
