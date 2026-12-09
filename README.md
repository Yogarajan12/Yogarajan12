# Yogarajan Sivakumar

**AI/ML Researcher | Explainable, Interpretable & Trustworthy AI for Biomedicine**

[Google Scholar](https://scholar.google.com/citations?user=TwdX-04AAAAJ&hl=en) · [OpenReview](https://openreview.net/profile?id=%7EYogarajan_Sivakumar1) · [LinkedIn](https://www.linkedin.com/in/yogarajan-sivakumar/)

I am an AI/ML researcher interested in developing machine learning systems whose predictions, explanations, and uncertainty estimates can be trusted in biomedical and other high-stakes applications. My work spans longitudinal electronic health records, physiological time series, medical imaging, pharmacogenomics, and large language models.

My research is motivated by three connected questions:

- **What has a model actually learned?**
- **Do its explanations faithfully reflect its behavior?**
- **Does the information it provides improve decisions under uncertainty?**

I approach these questions through interpretable model design, representation analysis, causal reasoning, uncertainty quantification, and rigorous experimental validation.

I am pursuing research opportunities for 2027 in interpretable and trustworthy machine learning, particularly at the intersection of AI and biomedicine.

## Research

### Clinical AI and decision support — National University of Singapore × Singapore General Hospital

*Ongoing research collaboration · Advisors: Prahlad Vadakkepat and Sophia Chew*

I work with ICU clinicians on machine learning for extubation readiness, reintubation risk, and ICU length of stay using longitudinal electronic health records and ventilator measurements.

The research investigates not only whether clinical outcomes can be predicted, but also whether predictions provide information beyond the care team's existing decisions. It combines patient-grouped and temporal validation, leakage audits, calibration, decision-curve analysis, conditional-independence testing, and causal inference. The goal is clinical AI that offers a meaningful second opinion rather than simply reproducing existing clinical practice.

*Manuscript in preparation; patient-level data, manuscript, and unpublished results are not publicly shared here.*

### [NeuroState — Gradient-Isolated Boundary Learning for Interpretable EEG Transformers](https://github.com/Yogarajan12/neurostate)

*First-author peer-reviewed paper · IEEE MLSP 2026 · Advisor: Hong Man*

Developed a multi-resolution EEG transformer whose learned changepoint module conditions attention. Across 11 controlled interventions, a three-phase gradient-isolation curriculum was the only tested approach that prevented auxiliary boundary-head collapse. The model achieved cross-subject seizure detection AUROC of 0.924 ± 0.014 on CHB-MIT over five seeds.

**Takeaway:** Successful classification training does not guarantee meaningful internal explanations. Independent controls are needed to establish what an interpretability mechanism actually learns; evidence for physiological transition localization remains limited.

[IEEE Xplore](https://ieeexplore.ieee.org/document/11772615) · [Code](https://github.com/Yogarajan12/neurostate)

### Mechanistic interpretability and reliable language-model monitoring — Algoverse AI Research Program

*Team lead · Merit scholarship · 2026*

Led a three-person research team investigating the behavioral meaning and practical decision value of activation-based measurements in language models. The work connects representation geometry, activation probing, behavioral evaluation, and the distinction between predictive associations and causal mechanisms.

This complements my biomedical research: internal measurements should be evaluated against the behavior they are intended to explain and the decisions they are intended to improve.

*Two first-author workshop manuscripts submitted; titles, detailed results, and identifying repository links are withheld during anonymous review.*

### [RLHFless — Serverless Computing for Efficient RLHF](https://arxiv.org/abs/2602.22718v1)

*AI Research in Summer (AIRS) Fellow · IntelliSys Lab, Stevens Institute of Technology · Advisor: Hao Wang*

Contributed to experimental instrumentation of PPO and GRPO training pipelines using vLLM, FSDP, and Ray. The authored preprint reports up to 1.35× speedup and 44.8% cost reduction relative to VERL, illustrating how adaptive resource allocation can improve the efficiency of synchronous LLM alignment training.

[Authored preprint — arXiv:2602.22718v1](https://arxiv.org/abs/2602.22718v1). A substantially revised version was accepted at ACM SoCC 2026; I am acknowledged, rather than a co-author, in that version.

## Selected research projects

### Biomedical machine learning and uncertainty

| Project | Research contribution and takeaway |
| --- | --- |
| [Uncertainty-aware fetal ultrasound classification](https://github.com/Yogarajan12/quality-gated-fetal-ultrasound) | Combined CNN confidence and diffusion reconstruction uncertainty on 12,400 images with patient-level splits. Selective prediction achieved 99.14% accuracy at 81.52% coverage, but diffusion uncertainty alone performed near chance at error detection. Sophisticated uncertainty signals require domain-specific validation. |
| [Conformal prediction for cancer drug response](https://github.com/Yogarajan12/conformal-drug-response) | Combined molecular graphs and gene expression using a GNN on 177,310 GDSC1 measurements. Split conformal intervals achieved approximately 90% empirical coverage at a 90% target, versus 48.6% for MC dropout. Reliable uncertainty is a separate requirement from accurate point predictions. |
| [Interpretable gait analysis under bracing conditions](https://github.com/Yogarajan12/gait-bracing-classification) | Compared random forests, HMMs, attention LSTMs, and spatiotemporal graph networks on 300 gait cycles, using state sequences and saliency to examine biomechanical patterns. Architectural complexity did not necessarily improve generalization in this data-limited setting. |
| Interpretable and deep models for clinical prediction | Led a three-person comparative study spanning heart disease risk, retinal imaging, and drug-review sentiment using SHAP, Grad-CAM, and token attributions. Simpler and hybrid models can offer competitive performance with different trade-offs in transparency and computational cost. |

### Decision-making and behavioral evaluation

| Project | Research contribution and takeaway |
| --- | --- |
| [Clinical scheduling under uncertainty](https://github.com/Yogarajan12/clinic-overbooking-optimization) | Combined gradient boosting, Poisson-binomial modeling, and constrained optimization to compare 12 clinic overbooking policies. The analysis exposed how probability miscalibration and cost assumptions can distort downstream decisions, motivating evaluation of reliability, operational costs, and fairness together. |
| Behavioral evaluation of LLM agents | Studied 950 iterated Prisoner's Dilemma games using evolutionary game theory and scripted behavioral interventions. Passive observations can conceal different strategies, making controlled interventions valuable for behavioral evaluation and multi-agent safety. |

## Competitions

**First Place — Explainable ML Prediction Challenge, Intuit AI/ML Hackathon, New York City Tech Week (2026)**

Developed a survival-analysis-based lending framework for small-business loan decisions under selective labels. The approach combined uncertainty calibration, expected-value decision-making, and causal counterfactual estimation. On the labeled validation region, the policy achieved $2.62M in profit versus $0.56M for approving all applicants; semi-synthetic tests showed an 86% reduction in counterfactual estimation error compared with naive perturbation.

The challenge reinforced a central theme of my research: predictive accuracy alone is not a sufficient measure of decision quality.

Other recognition: Provost Master's Scholarship (Stevens), Algoverse Merit Scholarship, and AI Research in Summer Fellowship (Stevens).

## Research methods

- **Interpretability:** interpretable-by-design architectures, activation probing, representation analysis, SHAP, SAGE, Integrated Gradients, Grad-CAM, concept-based analysis, and controlled ablations.
- **Reliability and uncertainty:** conformal prediction, selective prediction, calibration, ensemble methods, out-of-distribution evaluation, and model monitoring.
- **Statistics and causal inference:** survival analysis, conditional-independence testing, inverse-propensity weighting, counterfactual estimation, double machine learning, target trial emulation, and bootstrap inference.
- **Experimental design:** patient-grouped and nested cross-validation, temporal validation, leakage audits, null controls, synthetic ground-truth experiments, and decision-curve analysis.
- **Computational tools:** Python, PyTorch, PyTorch Geometric, scikit-learn, Hugging Face Transformers, MNE, RDKit, vLLM, FSDP, Ray, Git, and Docker.

## Education and background

**Stevens Institute of Technology** — M.S. in Computer Engineering, AI Specialization (2026), GPA 3.81/4.00; Graduate Certificate in AI for Engineering, GPA 4.00/4.00.

**National University of Singapore** — B.Eng. in Electrical Engineering (Honors), 2024.

I worked as a Machine Learning and Data Analytics Intern at Infineon Technologies, back in 2022, developing label-quality audits and anomaly detection for semiconductor product test data.
