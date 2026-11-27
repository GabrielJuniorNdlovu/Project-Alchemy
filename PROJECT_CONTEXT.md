# PROJECT_CONTEXT.md — Authoritative Research & Engineering State

> **Status Note:** On 2026-11-27, the author confirmed that the working direction in `chapter1/`, `chapter2/`, and `chapter3/` supersedes the earlier onboarding prompt and `reference material/GabrielJNdlovu_Chapter1-2.docx` where they conflict, while Chapter 3 is scheduled for a joint rewrite.

## 1. Confirmed Project Identity

- **Project Name:** Project-Alchemy
- **Dissertation Title:** *Selective Command Filtering in an Eight-Channel Motor Imagery Brain–Computer Interface*
- **Institution:** Department of Computer Engineering, Faculty of Computer Engineering Informatics and Communications, University of Zimbabwe (HCE).
- **Author / Sole Pilot Participant ($N = 1$):** Gabriel J. Ndlovu (`R236589V`)

## 2. Confirmed Engineering Scope (`chapter1/`–`chapter3/` Baseline)

- **Acquisition Hardware:** Custom printed circuit board (PCB) built around the Texas Instruments **ADS1299** (8-channel, 24-bit simultaneous sampling at **250 Hz**), interfaced to a **Raspberry Pi 4**.
- **Electrodes & Headset:** Custom 3D-printed EEG cap with replaceable electrode holders, **eight active dry electrodes** on snap-on leads, and **two sintered Ag/AgCl ear-clip electrodes** for reference and bias.
- **Embedded & Control Applications:**
  - Local Raspberry Pi 4 processing, logging, and **diagnostic web dashboard** (displaying 8 live EEG traces, cue, decoder prediction, gate decision + withhold reason, controller state, and executed action).
  - Unified **advance-and-select** controller (`idle` vs. `armed` states; accepted `LEFT` advances highlight, accepted `RIGHT` selects; `NO COMMAND` suppresses new action) driving:
    1. A **scanning computer interface** (on-screen keyboard/menu for short-word typing and control activation).
    2. A **physical robotic arm** executing a predefined reach, grasp, and place routine, protected by an **independent hardware physical stop switch**.
- **Budget Ceiling:** **US$200** for additional hardware expenditure (reusing existing Raspberry Pi 4 and development laptop): US$100 custom ADS1299 PCB, US$35 electrodes/leads/ear-clips, US$20 3D-printed cap/holders/enclosure, US$30 robotic arm + controller, US$15 5 V / 3 A USB power source & wiring.
- **Mandatory Prerequisites:** Documented **institutional ethics authorisation** and a **whole-system electrical-safety assessment** must pass before any human scalp recording.

## 3. Research Problem, Gap, Aim & Objectives

- **Research Problem:** Standard closed-set MI decoders output `LEFT` or `RIGHT` even when EEG evidence is weak, session characteristics drift, electrodes degrade, or the user imagines an unfamiliar task—causing unintended actions if accepted, or unusable availability if over-rejected.
- **Working Research Gap (`chapter2/2.4`):** Reviewed studies do not consistently demonstrate that a single, computationally efficient command-rejection strategy remains effective across unseen motor-imagery classes, changes in recording session, and EEG channel degradation when competing methods accept the same proportion of familiar command attempts. *(Subject to full-text verification of competing literature.)*
- **Current Working Aim (`chapter1/1.4`):** To develop a wearable eight-channel motor-imagery brain–computer interface using a custom EEG acquisition board and a Raspberry Pi 4 for real-time robotic-arm and computer control, and to evaluate whether selective decoding can reduce errors among accepted commands across recording sessions and under simulated channel degradation while limiting acceptance of unfamiliar imagery at comparable levels of command availability.
- **Current Four Specific Objectives (`chapter1/1.5`, subject to alignment during Ch 3 rewrite):**
  1. Record and display eight channels of EEG from the dry-electrode cap using the custom acquisition board.
  2. Classify each cued motor-imagery attempt as left-hand or right-hand imagery and display whether the system accepts or withholds the predicted command.
  3. Compare the proposed gate with baseline rejection at matched familiar-command acceptance rates, measuring errors among accepted commands across sessions and under simulated channel degradation, and false acceptance of unfamiliar imagery.
  4. Use accepted commands to move a physical robotic arm and select an item on a computer through the Raspberry Pi 4, recording the time from decision to action.

## 4. Confirmed Policy Constraints

- **Citation Style:** APA 7th edition author–date.
- **Source Recency:** All referenced material published from **2022 onward**.
- **Scope Boundary:** $N = 1$ single-participant engineering prototype and feasibility evaluation (not population-level clinical generalization). Keep known-class error estimation, unfamiliar-class detection, and rest/idle state handling distinct.

## 5. Working Technical Proposals (Pending Chapter 3 Rewrite)

The following items come from the current `chapter3/` draft and are explicitly open for revision when rewriting Chapter 3 together:
- **Dataset Scope:** Currently $N = 1$ personal 250 Hz recordings only (public benchmark datasets excluded in `3.2.1`). *Open risk:* zero empirical decoding/gating results if custom PCB or ethics approval is delayed.
- **Signal Processing & Decoder:** Causal (forward-only) DC removal, notch, and mu/beta bandpass filtering; Common Spatial Patterns (CSP) + shrinkage Linear Discriminant Analysis (shrinkage LDA).
- **Proposed Reliability Gate:** Three-part gate combining empirical calibration percentiles of LDA margin concern ($r_{\text{conf}} = -|z(\mathbf{f})|$), class-conditional shrinkage Mahalanobis distance ($r_{\text{fam}}$), and max per-channel fault severity ($r_{\text{qual}}$: flatlining, clipping, abnormal noise) via $S_{\text{prop}} = \max(s_{\text{conf}}, s_{\text{fam}}, s_{\text{qual}})$.
- **Comparators & Metrics:** Currently confidence-only baseline + 2 ablations (`conf+fam`, `conf+qual`). *Inconsistency to resolve:* Chapter 2 critiques papers lacking matched random rejection (Haridharan et al., 2026) and conformal baselines (Xing & Nagarajan, 2026), which Chapter 3 currently omits. Evaluates both retrospective matched-acceptance curves and frozen earlier-session deployment thresholds, plus Raspberry Pi 4 replay profiling (latency, CPU, memory) and decision-to-action delay.

## 6. Principal Literature Tracked (`used literature/chapter1-2_references.ris`)

- **Reliability & Selective Gating:** Xing & Nagarajan (2026, *J. Neural Eng.*, conformal gating); Mulder et al. (2026, *J. Neural Eng.*, OOD MI detection); Liu et al. (2026, *arXiv preprint*, TempDens); Haridharan et al. (2026, *Front. AI*, cognitive-load gating & matched random rejection); Suurmeijer et al. (2025, *IEEE MLSP*, MI uncertainty quantification); Banville et al. (2022, *NeuroImage*, corrupted EEG dynamic spatial filtering).
- **Hardware, Montages & Assistive Control:** Gao (2023, *SPIE*, 8-ch ADS1299); Pan et al. (2026, *Biosensors*, dry vs. wet EEG); Arpaia et al. (2025, *Sensors*, wearable artefact review); Song et al. (2022, *Front. Neurorobotics*, 4-ch false-positive reduction); Rao et al. (2026, *IEEE TNSRE*, wearable online detection); Al-Alousi et al. (2026, *IEEE eSmarTA*, 125 Hz OpenBCI assistive control); Ai et al. (2022, *J. Neural Eng.*, robotic arm coding); Sun et al. (2026, *J. Eye Mov. Res.*, robotic arm); Lee et al. (2025, *Nat. Mach. Intell.*, BCI copilots); Ding et al. (2025, *Nat. Commun.*, robotic hand); Magaracha & Sibanda (2025, *Disabil. Rehabil. Assist. Technol.*, Zimbabwe assistive tech).

## 7. Unresolved Technical & Verification Questions

1. **Full-Text Verification:** Full-text PDFs have not yet been downloaded into `used literature/`; several core claims currently rest on Consensus/publisher abstracts only.
2. **Chapter 3 Rewrite Direction:** Finalizing decoder choice(s), gate fusion architecture, baseline comparators (e.g., matched random rejection / conformal gating), and whether to retain a pure $N = 1$ dataset or add a fallback dataset.
3. **Exact 8-Channel 10–20 Montage & Protocol Counts:** Specific scalp electrode positions, epoch window length, and target session/trial counts per split.
4. **Hardware & Electrical-Safety Details:** Galvanic/battery isolation between mains-connected devices (PC, robotic arm PSU) and the ADS1299 scalp front end; verifying active vs. passive dry-electrode wiring compatibility on the custom PCB.
5. **Supervisor Sign-Off:** Confirming APA 7th acceptability against the template's Harvard note.
