# Yogarajan Sivakumar

**AI/ML Researcher · Interpretable and Trustworthy Machine Learning · Biomedical AI**

[Google Scholar](https://scholar.google.com/citations?user=TwdX-04AAAAJ&hl=en) · [OpenReview](https://openreview.net/profile?id=%7EYogarajan_Sivakumar1) · [LinkedIn](https://www.linkedin.com/in/yogarajan-sivakumar/)

I study what machine learning models actually learn, whether their explanations and internal representations reflect their behavior, and whether their predictions provide useful information for decisions under uncertainty. My work spans clinical records, physiological signals, medical imaging and large language models. I am pursuing PhD opportunities for 2027.

## Research and publications

### [NeuroState: Gradient-Isolated Boundary Learning for Interpretable EEG Transformers](https://github.com/Yogarajan12/neurostate)

**First author · IEEE MLSP 2026 (published)** · Stevens Institute of Technology

Developed an EEG transformer with a module intended to identify transitions in brain activity. Across 11 controlled interventions, gradient isolation was the only tested approach that prevented the module from collapsing to a nearly constant output. Cross-subject seizure detection reached an AUROC of 0.924 ± 0.014 across five seeds; evidence for physiological transition localization remains limited.

[Paper](https://doi.org/10.1109/MLSP68619.2026.11772615) · [Code, results and reproducibility](https://github.com/Yogarajan12/neurostate)

### When Role Representations Diverge from Persona Enactment: The Assistant Axis in a Reasoning Model

**First author · ANTHROLOGOS Workshop at AAAI 2027 (accepted; camera-ready pending)** · Algoverse AI Research Program

Led a three-person mechanistic interpretability study comparing internal role representations against human-rated model behavior. The study finds that models can encode reproducible role representations without consistently behaving like the requested role. This motivates distinct tests of internal representations, observable behavior and causal mechanisms.

*Public paper and code links pending.*

### Clinical AI and decision support

**Ongoing research collaboration · National University of Singapore × Singapore General Hospital**

Study extubation readiness, reintubation risk and ICU length of stay using longitudinal clinical records, with leakage audits, patient-grouped and temporal validation, calibration and decision-focused evaluation. A central question is whether predictions capture patients' clinical state or reproduce decisions already made by clinicians.

*Manuscript in preparation; confidential data and unpublished results are not shared here.*

### [RLHFless: Serverless Computing for Efficient RLHF](https://arxiv.org/abs/2602.22718v1)

**AIRS Fellow · IntelliSys Lab, Stevens Institute of Technology**

Contributed to instrumentation and experimental evaluation of PPO and GRPO pipelines using vLLM, FSDP and Ray. The co-authored arXiv v1 reports up to 1.35× speedup and 44.8% cost reduction relative to VERL. I am acknowledged, rather than a co-author, in the substantially revised ACM SoCC 2026 version.

## Selected projects

| Project | Research focus and findings |
| --- | --- |
| [Fetal ultrasound: selective prediction](https://github.com/Yogarajan12/quality-gated-fetal-ultrasound) | On 12,400 images, deferral yielded 99.14% accuracy at 81.52% coverage; diffusion-based uncertainty performed near chance at error detection. |
| [Cancer drug response: conformal prediction](https://github.com/Yogarajan12/conformal-drug-response) | Molecular graphs and gene expression; approximately 90% empirical coverage at a 90% target, versus 48.6% for MC dropout. Calibration-set reuse limits the formal coverage claim. |
| [Healthcare AI: statistical ML vs. deep learning](https://github.com/Yogarajan12/healthcare-ml-vs-dl) | Compared models across tabular records, retinal images and patient reviews. A follow-up audit exposed leakage; corrected pipelines are available, with real-data reruns pending. |
| [Clinical scheduling: risk-aware optimization](https://github.com/Yogarajan12/clinic-overbooking-optimization) | Compared 12 overbooking policies and examined how miscalibration, cost assumptions and fairness affect downstream decisions. |
| [Gait biomechanics: interpretable classification](https://github.com/Yogarajan12/gait-bracing-classification) | On 300 gait cycles from 10 subjects, simpler models performed strongly under leave-one-subject-out testing while a graph model overfit. |
| [LLM agents: evolutionary game theory](https://github.com/Yogarajan12/llm-evolutionary-game-theory) | Analyzed 950 repeated Prisoner's Dilemma games and 40 scripted probes. Strategy labels were ambiguous in most trajectories; robustness checks identified a framing-related shift in Claude's behavior but showed that the simulated evolutionary outcome depends on labeling and unobserved payoffs. |

## Recognition

**First Place — Intuit Explainable ML Prediction Challenge, NYC Tech Week 2026.** Built a survival-modeling framework for lending under selective labels and causal counterfactual evaluation. The intervention estimator reduced MAE from 0.130 to 0.018 on a semi-synthetic benchmark with known effects.

Algoverse Merit Scholarship · AIRS Fellowship · Stevens Provost Master's Scholarship

## Education and methods

**M.S. Computer Engineering (AI), Stevens Institute of Technology** · 2026 · 3.81/4.00  
**Graduate Certificate in AI for Engineering** · 4.00/4.00  
**B.Eng. Electrical Engineering (Honors), National University of Singapore** · 2024

**Methods:** Interpretable model design, activation probing, controlled ablations, conformal prediction, calibration, selective prediction, survival analysis, causal inference, leakage audits and rigorous validation.

**Tools:** Python, PyTorch, scikit-learn, PyTorch Geometric, Hugging Face Transformers, MNE, RDKit, vLLM, FSDP and Ray.
