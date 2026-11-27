# Thorough critical search for counterexamples to this literature gap: one computa

**Question:** Thorough critical search for counterexamples to this literature gap: one computationally efficient command-rejection method for EEG motor imagery evaluated across unseen MI classes, later sessions, and EEG channel faults separately, with confidence comparator at matched familiar-command acceptance rates and embedded processing costs. Seek partial overlaps not just isolated papers. Check Xing & Nagarajan, Mulder, Liu TempDens, Haridharan, Banville, Bomatter & Gouk, Al-Alousi; identify publication status, actual tasks, denominators, cost and unsupported inferences. Provide original sources for dissertation section.

# Counterexamples to a **Single-Method Command-Rejection Gap** in MI-BCI

The search returned **one paper**, so the requested counterexample sweep across Xing & Nagarajan, Mulder, Liu (TempDens), Haridharan, Banville, Bomatter & Gouk, and Al-Alousi cannot be completed from this corpus. Only Xing & Nagarajan is present; the other named works are not among the supplied papers, so their publication status, tasks, denominators, and costs cannot be verified here.

## What the One Paper Actually Covers

Xing & Nagarajan evaluate **conformal prediction (CP) as a command gate** under cross-session EEG shift, where exchangeability cannot be assumed [[1.1]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/). The study compares threshold-based CP (THR), regularised adaptive prediction sets (RAPS/RAPS-Opt), and Chow's selective prediction [[1.1]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/). Experiments use DeepConvNet on OpenBMI (54 subjects, 2-class) and BCIC IV-2a (9 subjects, 4-class) [[1.2]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/), with five chronological split conditions varying calibration-source match to the target session [[1.3]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/).

Ungated cross-session classifiers produced **wrong-decisive rates of 37.5%** on OpenBMI and 35.5% on BCIC IV-2a [[1.4]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/). Across THR and RAPS, these fell to 9%–16% on OpenBMI and 6%–8% on BCIC IV-2a [[1.5]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/). On OpenBMI, closer calibration-test match made gates more conservative: THR decision rate fell from 0.55 to 0.41 and wrong-decisive rate from 0.16 to 0.11 [[1.6]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/). Chow issued more commands but incurred higher wrong-decisive rates [[1.7]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/), and under risk-weighted utility the preferred policy shifted from Chow to THR [[1.8]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/).

## Partial Overlaps and Gaps Against the Stated Gap

| Gap dimension | Covered by Xing & Nagarajan? | Evidence |
|---|---|---|
| Later sessions | Yes — five chronological splits | [[1.3]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/) |
| Confidence comparator | Partial — Chow vs THR/RAPS, not matched acceptance rates | [[1.7]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/) |
| Unseen MI classes | No — fixed 2- and 4-class sets | [[1.2]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/) |
| EEG channel faults | No — not addressed | [[1.9]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/) |
| Embedded processing cost | No — not reported | [[1.4]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/) |

**Figure 1:** Coverage of the stated literature gap by the single retrieved paper

## Publication Status and Unsupported Inferences

The paper is published in the *Journal of Neural Engineering* (2026) under a Creative Commons Attribution license [[1.10]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/), with a DOI of 10.1088/1741-2552/aead26. It reframes cross-session MI-BCI reliability as an **application-dependent safety-decisiveness trade-off** [[1.9]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/). Two inferences the gap statement requires are not supported: no evaluation isolates **unseen MI classes** or **channel faults**, and no **embedded processing cost** is measured. The Chow comparison is not at matched familiar-command acceptance rates — Chow simply issued more commands at higher wrong-decisive rates [[1.7]](https://consensus.app/papers/xing-nagarajan-from-confidence-to-caution-conformal-gating-for/w:f2996c05-171a-449b-a36d-601d4d25b266/).

## Conclusion

Xing & Nagarajan is a **partial overlap only**: it addresses cross-session gating and a confidence comparator, but not unseen classes, channel faults, matched acceptance rates, or embedded cost. The remaining named works (Mulder, Liu TempDens, Haridharan, Banville, Bomatter & Gouk, Al-Alousi) are absent from this corpus, so no counterexample claims about them can be grounded. For the dissertation section, cite Xing & Nagarajan as the closest partial overlap and source the other works directly.
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
`1.` Xing S, Nagarajan A. From confidence to caution: conformal gating for cross-session motor imagery brain–computer interfaces. *Journal of Neural Engineering.* 2026;23:056057-056057. doi:10.1088/1741-2552/aead26
 
> [1.1] We evaluate whether conformal prediction (CP) can serve as a command gate under cross-session EEG shift, where exchangeability cannot be assumed, and how gating-policy choice should vary with application-specific risk tolerance.Approach.We compare threshold-based CP (THR), regularised adaptive prediction sets (RAPS/RAPS-Opt), and Chow's selective prediction. (Abstract)
 
> [1.2] Experiments use DeepConvNet as the base classifier on OpenBMI (54 subjects, 2-class) and BCI Competition IV Dataset 2a (BCIC IV-2a: 9 subjects, 4-class). (Methods)
 
> [1.3] Five chronological split conditions evaluate calibration sources with increasing match to the target session. (Methods)
 
> [1.4] Performance is assessed using decision rate, wrong-decisive rate, empirical coverage,, and a risk-weighted utility.Main results.Ungated cross-session classifiers produced wrong-decisive rates of 37.5% on OpenBMI and 35.5% on BCIC IV-2a. (Results)
 
> [1.5] Across THR and RAPS, these rates were reduced to 9%-16% on OpenBMI and 6%-8% on BCIC IV-2a (OpenBMI: all, BCIC IV-2a:). (Results)
 
> [1.6] On OpenBMI, increasing calibration-test match made conformal gates more conservative: for THR, decision rate fell from 0.55 to 0.41 and wrong-decisive rate from 0.16 to 0.11 (). (Results)
 
> [1.7] Chow issued more commands but incurred higher wrong-decisive rates. (Results)
 
> [1.8] Under, the preferred policy shifted from Chow atto THR for; a sensitivity analysis re-optimising Chow's threshold directly fordid not alter this qualitative ordering (THR above Chow-for all,-). (Results)
 
> [1.9] Significance.This study reframes cross-session MI-BCI reliability as an application-dependent safety-decisiveness trade-off, providing a framework for selecting calibration sources and uncertainty-aware gating policies according to wrong-command tolerance under session shift. (Abstract)
 
> [1.10] Creative Commons Attribution license. (Abstract)

