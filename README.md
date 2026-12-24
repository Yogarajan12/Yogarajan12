# Yogarajan Sivakumar

**AI Researcher | Interpretable & Trustworthy ML | Causal & Decision-Focused ML | Biomedical AI**

[CV (PDF)](research/Yogarajan_Sivakumar_CV.pdf) · [Google Scholar](https://scholar.google.com/citations?user=TwdX-04AAAAJ&hl=en) · [OpenReview](https://openreview.net/profile?id=%7EYogarajan_Sivakumar1) · [LinkedIn](https://www.linkedin.com/in/yogarajan-sivakumar/)

I am applying to **Fall 2027 PhD programs**. My research asks how we can determine what machine learning models actually learn, whether their internal representations and explanations reflect meaningful concepts, and when their predictions can reliably inform decisions under uncertainty.

I am particularly interested in **mechanistic and concept-based interpretability**, **causal inference and decision-focused learning**, and **uncertainty quantification and reliable model evaluation**. I study these questions across clinical records, physiological time series, medical imaging, and large language models, combining controlled experiments and leakage audits with patient-grouped validation, calibration, and evaluation of downstream decisions.

## Research and publications

### [NeuroState: Gradient-Isolated Boundary Learning for Interpretable EEG Transformers](https://github.com/Yogarajan12/neurostate)

**First author · IEEE MLSP 2026 (published)** · Stevens Institute of Technology

Developed an EEG transformer with a dedicated module for learning transitions in brain activity. In 11 controlled interventions, gradient isolation was the only tested approach that prevented the auxiliary module from collapsing to a nearly constant output. Across five seeds, the model achieved **0.924 ± 0.014 AUROC** in cross-subject seizure detection and **0.596 ± 0.018 Cohen's κ** in sleep staging. Controlled analyses distinguish evidence for noncollapsed representations from the open problem of validating physiological transition localization.

[Paper](https://doi.org/10.1109/MLSP68619.2026.11772615) · [Code, results, and reproducibility](https://github.com/Yogarajan12/neurostate)

### When Role Representations Diverge from Persona Enactment: The Assistant Axis in a Reasoning Model

**First author · ANTHROLOGOS Workshop at AAAI 2027 (accepted; camera-ready pending)** · Algoverse AI Research Program

Led a mechanistic interpretability study comparing **DeepSeek-R1-Distill-Llama-8B** and **Llama-3.1-8B-Instruct**. Across 275 prompted roles and 240 question IDs, independently estimated assistant-axis role scores in DeepSeek were strongly correlated (r = 0.977). Yet on 96 matched role–question pairs, human raters found that Llama sustained the requested persona in **93/96** answers, compared with **4/96** for DeepSeek. This separates reproducible internal role representations from observable role enactment.

### Clinical AI and decision support

**Computational modeling lead · Former NUS Research Assistant; continuing research collaboration** · National University of Singapore × Singapore General Hospital

Lead modeling, statistical analysis, and validation for extubation readiness, reintubation risk, and ICU length of stay from longitudinal clinical records. Develop leakage audits, patient-grouped and temporal validation, calibration, and decision-focused evaluation to distinguish physiological signals from clinical workflow effects. A central question is whether predictions capture patients' clinical state or reproduce decisions already made by clinicians.

### [RLHFless: Serverless Computing for Efficient RLHF](https://arxiv.org/abs/2602.22718v1)

**Co-authored arXiv v1 preprint · AIRS Research Fellow** · IntelliSys Lab, Stevens Institute of Technology

Contributed PPO/GRPO pipeline instrumentation, implementation, and performance evaluation using vLLM, FSDP, and Ray. The team's arXiv v1 reports up to **1.35× speedup and 44.8% lower cost** relative to VERL.

## Recognition

**First Place — Intuit Explainable ML Prediction Challenge, NYC Tech Week 2026**

In a two-person team (The Prior Distribution), built a discrete-time survival modeling framework for lending decisions with selective labels, censoring, and informative missingness. Developed counterfactual intervention estimates that account for deterministic feature relationships and audited support for causal predictions. On a semi-synthetic benchmark with known intervention effects, the estimator reduced MAE from **0.130 to 0.018** versus naive feature perturbation.

[Technical writeup (PDF)](research/Intuit_Technical_Writeup.pdf) · [Official challenge and problem context](https://github.com/intuit/intuit-techweek-nyc-hackathon-2026) · [Event](https://partiful.com/e/EstgcJd2gxjOPGIbPHmv)

Algoverse Merit Scholarship · AIRS Fellowship · Stevens Provost Master's Scholarship

## Selected research projects

| Project | Research contribution |
| --- | --- |
| [Fetal ultrasound — selective prediction](https://github.com/Yogarajan12/quality-gated-fetal-ultrasound) | On 12,400 images, selective prediction achieved **99.14% accuracy at 81.52% coverage**. Compared uncertainty signals and identified where augmentation ensembles outperform diffusion reconstruction for detecting classification errors. |
| [Cancer drug response — conformal prediction](https://github.com/Yogarajan12/conformal-drug-response) | Combined molecular graph neural networks and gene expression across 177,310 measurements; compared **90.2% vs. 48.6% empirical coverage** for conformal intervals and MC dropout at a 90% target, and examined reliability across subgroups. |
| [Clinical scheduling — risk-aware optimization](https://github.com/Yogarajan12/clinic-overbooking-optimization) | Evaluated 12 overbooking policies to quantify how risk calibration, cost assumptions, and fairness affect downstream scheduling decisions. |
| [LLM agents — evolutionary game theory](https://github.com/Yogarajan12/llm-evolutionary-game-theory) | Analyzed 950 retained repeated games and 40 scripted probes; identified framing-associated behavioral shifts in Claude and tested how strategy-label ambiguity and payoff assumptions change evolutionary conclusions. |

[Additional research and graduate projects](https://github.com/Yogarajan12?tab=repositories)

## Education

**M.S. Computer Engineering (AI specialization)** · Stevens Institute of Technology · 2026 · 3.81/4.00  
**Graduate Certificate in AI for Engineering** · Stevens Institute of Technology · 4.00/4.00  
**B.Eng. Electrical Engineering (Honours)** · National University of Singapore · 2024

## Methods and tools

**Methods:** Activation probing, concept-based interpretability (TCAV), SHAP/SAGE, controlled ablations, uncertainty quantification, calibration, conformal and selective prediction, survival analysis, causal inference, gradient boosting, leakage audits, and decision-focused evaluation.

**Tools:** Python, PyTorch, scikit-learn, PyTorch Geometric, Hugging Face Transformers, MNE, RDKit, Cleanlab, Streamlit, vLLM, FSDP, and Ray.
