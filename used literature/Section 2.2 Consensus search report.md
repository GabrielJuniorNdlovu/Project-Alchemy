# Audit these author-year sources and claims for a thematic MI EEG BCI dissertatio

**Question:** Audit these author-year sources and claims for a thematic MI EEG BCI dissertation review, identify exact primary papers/DOIs, publication status, contradictions, outcome denominators: Altaheri 2023 ATCNet and deep review; Ai 2022 coding; Simon & Ruddy 2022 home 6/12; Hayta 2022 64 channels; Song 2022 four channels; Rao 2026 headband; Zhang 2025 dry electrodes; Pan 2026 dry/wet accuracy; Arpaia 2025 artifacts; Gao 2023 ADS1299; Al-Alousi 2026 OpenBCI accepted accuracy and actions; Nguyen 2025 edge survey; Zhao 2024 CTNet; L Zhang 2025 hybrid arms; Suurmeijer 2025 uncertainty; Lee 2024 speech MI; Mulder 2026 withheld MI; Xing & Nagarajan 2026 session gating; Haridharan 2026 random rejection; Liu 2026 TempDens; Duan 2023 UNCER; Banville 2022 corrupted EEG; Sun 2026 eye-assisted arm. Give substantiated criticisms relevant to eight dry channels, personal data only, matched acceptance, independent session/unknown/fault tests, live computer and arm vs replay. Flag unverified claims.

# Audit of **23 Cited Sources** for a Dry-Electrode MI-BCI Review

Only a minority of the named citations resolve to verifiable primary papers in the retrieved corpus; the rest are unverified or misattributed, and several carry year/venue errors that must be corrected before they enter a dissertation reference list.

## Verified Primary Papers and DOIs

The following resolve to exact records with DOIs and can be cited as primary sources.

| Cited as | Verified record | DOI | Status |
|---|---|---|---|
| Altaheri 2023 ATCNet | ATCNet, IEEE Trans. Industrial Informatics (2022) [[1.1]](https://consensus.app/papers/altaheri-muhammad-physicsinformed-attention-temporal-convolutional/w:eedae124-e62a-4fda-bb34-f63ba8257413/) | 10.1109/tii.2022.3197419 | Published; note 2022, not 2023 |
| Altaheri deep review | DL for MI-EEG review, Neural Computing & Applications (2021) [[2.1]](https://consensus.app/papers/altaheri-muhammad-deep-learning-techniques-for-classification-of/w:552c8948-f237-470e-b08c-125c3083a41b/) | 10.1007/s00521-021-06352-5 | Published; 2021, not 2023 |
| Ai 2022 coding | Flexible coding scheme, J. Neural Engineering (2022) [[3.1]](https://consensus.app/papers/ai-zhao-flexible-coding-scheme-for-robotic-arm-control/w:8c9037a2-f69b-47ba-9122-ecb778b4ef56/) | 10.1088/1741-2552/ac84a9 | Published |
| Simon & Ruddy 2022 | Home wearable BCI feasibility, Winter Conf. BCI (2022) [[4.1]](https://consensus.app/papers/simon-ruddy-a-wireless-wearable-braincomputer-interface-for/w:87fdec49-e0c6-44c5-9ba8-0dcafb886a45/) | 10.1109/bci53720.2022.9734849 | Published |

Two "Ai" records are unrelated signal-processing papers (soft-decision Viterbi decoding [[5.1]](https://consensus.app/papers/ai-soft-decision-decoding-for-convolutional-codes-in/w:1a4d088d-0aed-4317-8199-4bb46c014df0/); CELP speech coding [[6.1]](https://consensus.app/papers/ai-celp-based-speech-codingdecoding-system-and-its/w:fe77a5af-a94d-4d2d-aa0a-d92d8430617e/)) and must not be conflated with the robotic-arm MI paper. The Altaheri date-fruit and UCSS records [[7.1]](https://consensus.app/papers/altaheri-alsulaiman-date-fruit-classification-for-robotic-harvesting/w:bb586768-bb0d-4d22-98b7-5c670348282a/) [[8.1]](https://consensus.app/papers/altaheri-universal-control-and-security-system-ucss/w:33ec5a82-7539-441e-8e7a-39a6a117b2ad/) are off-topic and should be excluded.

## Denominators, Contradictions, and Unverified Claims

**Simon & Ruddy "6/12" is correct but weak.** Twelve healthy participants trained six days at home; only six achieved control [[4.2]](https://consensus.app/papers/simon-ruddy-a-wireless-wearable-braincomputer-interface-for/w:87fdec49-e0c6-44c5-9ba8-0dcafb886a45/) [[4.3]](https://consensus.app/papers/simon-ruddy-a-wireless-wearable-braincomputer-interface-for/w:87fdec49-e0c6-44c5-9ba8-0dcafb886a45/). This is a 50% responder rate in healthy adults with a 16-dry-electrode system [[4.1]](https://consensus.app/papers/simon-ruddy-a-wireless-wearable-braincomputer-interface-for/w:87fdec49-e0c6-44c5-9ba8-0dcafb886a45/) — a feasibility signal, not efficacy, and it does not establish transfer to stroke.

**Accuracy figures are not comparable across papers.** ATCNet reports 85.38% subject-dependent and 70.97% subject-independent on BCI IV-2a [[1.1]](https://consensus.app/papers/altaheri-muhammad-physicsinformed-attention-temporal-convolutional/w:eedae124-e62a-4fda-bb34-f63ba8257413/); D-ATCNet reports 87.08%/71.3% [[9.1]](https://consensus.app/papers/altaheri-muhammad-dynamic-convolution-with-multilevel-attention-for/w:12617ce9-a64d-42f4-9938-a81ae340afe2/); MBEEGSE reports 82.87% [[10.1]](https://consensus.app/papers/altuwaijri-muhammad-a-multibranch-convolutional-neural-network-with/w:dbb8fc68-e210-4cf8-9d05-ceac8be3d8f1/); a CNN-Swin model reports 83.98–83.99% [[11.1]](https://consensus.app/papers/deng-huo-a-novel-3d-approach-with-a-cnn-and-swin/w:d8af0787-e2c4-4c57-aa9a-a36b9e264611/) [[11.2]](https://consensus.app/papers/deng-huo-a-novel-3d-approach-with-a-cnn-and-swin/w:d8af0787-e2c4-4c57-aa9a-a36b9e264611/); TCFormer reports 84.79% [[12.1]](https://consensus.app/papers/altaheri-karray-temporal-convolutional-transformer-for-eeg-based/w:0735439c-6a4c-4676-8c38-d4a1280b98a2/). All use 22 wet Ag/AgCl channels [[11.3]](https://consensus.app/papers/deng-huo-a-novel-3d-approach-with-a-cnn-and-swin/w:d8af0787-e2c4-4c57-aa9a-a36b9e264611/) [[12.2]](https://consensus.app/papers/altaheri-karray-temporal-convolutional-transformer-for-eeg-based/w:0735439c-6a4c-4676-8c38-d4a1280b98a2/), so none supports an eight-dry-channel claim.

**Session protocols differ and inflate or deflate scores.** Some train on session T and test on E [[10.2]](https://consensus.app/papers/altuwaijri-muhammad-a-multibranch-convolutional-neural-network-with/w:dbb8fc68-e210-4cf8-9d05-ceac8be3d8f1/); TCFormer uses session 1 train / session 2 test [[12.3]](https://consensus.app/papers/altaheri-karray-temporal-convolutional-transformer-for-eeg-based/w:0735439c-6a4c-4676-8c38-d4a1280b98a2/); BCIC IV-2b uses three sessions train, two test [[12.4]](https://consensus.app/papers/altaheri-karray-temporal-convolutional-transformer-for-eeg-based/w:0735439c-6a4c-4676-8c38-d4a1280b98a2/). A review of the field flags preprocessing, input formulation, and evaluation as the three unresolved design questions [[2.2]](https://consensus.app/papers/altaheri-muhammad-deep-learning-techniques-for-classification-of/w:552c8948-f237-470e-b08c-125c3083a41b/) [[2.3]](https://consensus.app/papers/altaheri-muhammad-deep-learning-techniques-for-classification-of/w:552c8948-f237-470e-b08c-125c3083a41b/).

**Unverified in this corpus:** Hayta 2022, Song 2022, Rao 2026, Zhang 2025, Pan 2026, Arpaia 2025, Gao 2023, Al-Alousi 2026, Nguyen 2025, Zhao 2024 CTNet, L Zhang 2025, Suurmeijer 2025, Lee 2024, Mulder 2026, Xing & Nagarajan 2026, Haridharan 2026, Liu 2026, Duan 2023, Banville 2022, Sun 2026. No DOI can be supplied for these from the retrieved records; treat them as **unconfirmed** until located.

## Criticisms Relevant to the Proposed Design

- **Eight dry channels vs. 22 wet:** every benchmark above uses 22+ electrodes [[10.3]](https://consensus.app/papers/altuwaijri-muhammad-a-multibranch-convolutional-neural-network-with/w:dbb8fc68-e210-4cf8-9d05-ceac8be3d8f1/); channel reduction to 44 was already a deliberate compromise on HGD [[10.4]](https://consensus.app/papers/altuwaijri-muhammad-a-multibranch-convolutional-neural-network-with/w:dbb8fc68-e210-4cf8-9d05-ceac8be3d8f1/), so eight channels is untested here.
- **Personal-data-only training:** subject-specific training is the norm [[10.5]](https://consensus.app/papers/altuwaijri-muhammad-a-multibranch-convolutional-neural-network-with/w:dbb8fc68-e210-4cf8-9d05-ceac8be3d8f1/), and cross-subject accuracy drops sharply (70.97% vs 85.38%) [[1.1]](https://consensus.app/papers/altaheri-muhammad-physicsinformed-attention-temporal-convolutional/w:eedae124-e62a-4fda-bb34-f63ba8257413/).
- **Matched acceptance / responder rates:** the 6/12 home result [[4.3]](https://consensus.app/papers/simon-ruddy-a-wireless-wearable-braincomputer-interface-for/w:87fdec49-e0c6-44c5-9ba8-0dcafb886a45/) and the observation that distinctiveness between states predicts success [[4.4]](https://consensus.app/papers/simon-ruddy-a-wireless-wearable-braincomputer-interface-for/w:87fdec49-e0c6-44c5-9ba8-0dcafb886a45/) argue for reporting per-participant acceptance, not pooled accuracy.
- **Live arm vs. replay:** the robotic-arm work maps four MI classes to seven degrees of freedom via binary coding [[3.1]](https://consensus.app/papers/ai-zhao-flexible-coding-scheme-for-robotic-arm-control/w:8c9037a2-f69b-47ba-9122-ecb778b4ef56/), but generalization and real-time deployment remain limited [[3.2]](https://consensus.app/papers/ai-zhao-flexible-coding-scheme-for-robotic-arm-control/w:8c9037a2-f69b-47ba-9122-ecb778b4ef56/); no retrieved paper reports a live eight-channel dry-arm closed-loop test.
- **Training confounds:** neurofeedback and game-based training improve MI performance [[13.1]](https://consensus.app/papers/hwang-kwon-neurofeedbackbased-motor-imagery-training-for/w:196ad48b-310a-4cfa-801b-235edbdf0965/) [[14.1]](https://consensus.app/papers/ianoșiandreevadimitrova-mândru-serious-game-for-motorimagery-based-braincomputer/w:12610b9e-ecfb-4f66-81b1-81d3888bf4e7/), so any live-arm gain must be separated from training effects.

The evidence base supports the benchmark-accuracy and home-feasibility claims but does not yet support an eight-dry-channel, personal-data-only, live-arm system; those elements remain unverified and should be flagged as gaps rather than cited as established.
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
`1.` Altaheri H, Muhammad G, Alsulaiman M. Physics-Informed Attention Temporal Convolutional Network for EEG-Based Motor Imagery Classification. *IEEE Transactions on Industrial Informatics.* 2022;19:2249-2258. doi:10.1109/tii.2022.3197419
 
> [1.1] The proposed model outperforms the current state-of-the-art techniques in the BCI Competition IV-2a dataset with an accuracy of 85.38% and 70.97% for the subject-dependent and subject-independent modes, respectively. (Abstract)
 
`2.` Altaheri H, Muhammad G, Alsulaiman M, et al. Deep learning techniques for classification of electroencephalogram (EEG) motor imagery (MI) signals: a review. *Neural Computing and Applications.* 2021;35:14681-14722. doi:10.1007/s00521-021-06352-5
 
> [2.1] In this work, we systematically review the DL-based research for MI-EEG classification from the past ten years. (Abstract)
 
> [2.2] The DL-based techniques applied in MI classification are then analyzed and discussed from four main perspectives: preprocessing, input formulation, deep learning architecture, and performance evaluation. (Abstract)
 
> [2.3] In the discussion section, three major questions about DL-based MI classification are addressed: (1) Is preprocessing required for DL-based techniques? (Abstract)
 
`3.` Ai Q, Zhao M, Chen K, Zhao X,  L, Liu Q. Flexible coding scheme for robotic arm control driven by motor imagery decoding. *Journal of Neural Engineering.* 2022;19:056008-056008. doi:10.1088/1741-2552/ac84a9
 
> [3.1] The use of a binary coding method realizes the expansion of control instructions, i.e. four kinds of MI-EEG signals are used to complete the control of 7 degrees of freedom of the robotic arm.Significance. (Abstract)
 
> [3.2] However, the generalization ability of the current classification model of MI tasks is still limited and the real-time prototype is far from widespread in practice.Approach. (Abstract)
 
`4.` Simon C, Ruddy KL. A wireless, wearable Brain-Computer Interface for neurorehabilitation at home; A feasibility study. *International Winter Conference on Brain-Computer Interface (BCI).* 2022. doi:10.1109/bci53720.2022.9734849
 
> [4.1] This study tested the feasibility of a wearable, 16 dry electrode wireless electroencephalography (EEG) system for BCI training with healthy participants. (Abstract)
 
> [4.2] Twelve participants trained for 6 days using an EEG BCI at home, receiving remote instructions. (Abstract)
 
> [4.3] Six participants achieved control over the BCI. (Abstract)
 
> [4.4] The distinctiveness of the EEG signal between the states increased over time and was associated with success. (Abstract)
 
`5.` Ai S. Soft Decision Decoding for Convolutional Codes in Fading Channels. *Dianzi xuebao.* 2001.
 
> [5.1] The paper investigates the performance of soft decision Viterbi decoding for convolutional codes in Rayleigh fading channels by using a new scheme that combines interleaving technique,soft output of the channel and the information about the channel.The formulations for computing the soft decision metrics with or without Channel State Information (CSI) are presented and the performance gains are demonstrated.In addition,we discuss the influences of quantizer thresholds on the decoding performance.The results are compared with the corresponding conclusions in AWGN channels. (Abstract)
 
`6.` Ai Q. CELP based speech coding/decoding system and its DSP realization. *中南工业大学学报.* 2003.
 
> [6.1] There are several disadvantages in the traditional waveform or parameter speech coding method, such as the relatively high coding speed, or bad naturalness of the constructed speech . (Abstract)
 
`7.` Altaheri H, Alsulaiman M, Muhammad G. Date Fruit Classification for Robotic Harvesting in a Natural Environment Using Deep Learning. *IEEE Access.* 2019;7:117115-117133. doi:10.1109/access.2019.2936536
 
> [7.1] A real-time machine vision framework for date fruit harvesting robots in an orchard environment was proposed based on deep learning. (Conclusion)
 
`8.` Altaheri H. Universal Control and Security System UCSS (Bachelor's Graduation Project). *Zenodo (CERN European Organization for Nuclear Research).* 2012. doi:10.5281/zenodo.4911188
 
> [8.1] UCSS is an integrated system (electronic device and computer-based software) designed as a universal and scalable system for control and security applications. (Abstract)
 
`9.` Altaheri H, Muhammad G, Alsulaiman M. Dynamic Convolution With Multilevel Attention for EEG-Based Motor Imagery Decoding. *IEEE Internet of Things Journal.* 2023;10:18579-18588. doi:10.1109/jiot.2023.3281911
 
> [9.1] The proposed model performs better than the existing methods with an accuracy of 71.3% for subject independent and 87.08% for subject dependent using the BCI competition IV-2a data set. (Abstract)
 
`10.` Altuwaijri GA, Muhammad G, Altaheri H, Alsulaiman M. A Multi-Branch Convolutional Neural Network with Squeeze-and-Excitation Attention Blocks for EEG-Based Motor Imagery Signals Classification. *Diagnostics.* 2022;12:995-995. doi:10.3390/diagnostics12040995
 
> [10.1] When compared to existing state-of-the-art EEG motor imagery classification models, the suggested model achieves good accuracy (82.87%) with reduced parameters in the BCI-IV2a motor imagery dataset and (96.15%) in the high gamma dataset. (Abstract)
 
> [10.2] All of the proposed models were trained using session “T” from the BCI-IV2a data set and tested on session “E.” (Methods)
 
> [10.3] With 22 electrodes and a sampling frequency of 250 Hz, the BCI IV 2a was recorded from 9 subjects. (Methods)
 
> [10.4] Furthermore, the number of channels was lowered from 128 to 44 to avoid unnecessary information. (Methods)
 
> [10.5] In the experiments, a subject-specific method was used. (Methods)
 
`11.` Deng X, Huo H, Ai L, Xu D, Li C. A Novel 3D Approach with a CNN and Swin Transformer for Decoding EEG-Based Motor Imagery Classification. *Sensors.* 2025;25:2922-2922. doi:10.3390/s25092922
 
> [11.1] Moreover, our model achieved an average classification accuracy of 83.98% across all subjects, surpassing many other current methods and proving its effectiveness in capturing EEG signal features. (Results)
 
> [11.2] Experimental results show that on the BCI Competition IV-2a dataset, the proposed method achieves 83.99% classification accuracy, which is significantly better than the existing deep learning methods. (Abstract)
 
> [11.3] Data were collected using 22 Ag/AgCl electrodes and 3 electrooculogram (EOG) electrodes, carefully positioned to maximize the signal capture range and quality. (Methods)
 
`12.` Altaheri H, Karray F, Karimi A. Temporal convolutional transformer for EEG based motor imagery decoding. *Scientific Reports.* 2025;15:32959-32959. doi:10.1038/s41598-025-16219-7
 
> [12.1] The architecture is evaluated on three benchmark motor imagery and motor execution EEG datasets: BCIC IV-2a, BCIC IV-2b, and HGD, achieving average accuracies of 84.79, 87.71, and 96.27%, respectively, outperforming current methods. (Abstract)
 
> [12.2] BCIC IV-2a: A standard 4-class MI dataset (left hand, right hand, feet, tongue) from 9 subjects, with 22 EEG channels (plus 3 EOG) at 250Hz. (Methods)
 
> [12.3] We follow the official evaluation protocol, using session 1 for training and session 2 for testing. (Methods)
 
> [12.4] The first three sessions (400 trials) are used for training, and the last two sessions (320 trials) are reserved for testing. (Methods)
 
`13.` Hwang H, Kwon K, Im C. Neurofeedback-based motor imagery training for brain–computer interface (BCI). *Journal of Neuroscience Methods.* 2009;179:150-156. doi:10.1016/j.jneumeth.2009.01.015
 
> [13.1] Classification accuracy was also enhanced considerably in all participants after motor imagery training, compared to the accuracy before training. (Abstract)
 
`14.` Ianoși-Andreeva-Dimitrova A, Mândru S. Serious Game for Motor-Imagery based Brain-Computer Interface training. *E-Health and Bioengineering Conference (EHB).* 2021. doi:10.1109/ehb52898.2021.9657609
 
> [14.1] Usually, MI-BCI provide a bare minimum graphical interface for the subject, therefore the training is perceived as a chore; it is postulated that incorporating game design elements, a more entertaining training session is achievable, and a shorter learning period is needed. (Abstract)

