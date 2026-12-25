# Yogarajan Sivakumar

**AI Researcher | Explainable & Interpretable AI | Trustworthy ML | Causal & Decision-Focused ML | Biomedical AI**

[Google Scholar](https://scholar.google.com/citations?user=TwdX-04AAAAJ&hl=en) · [OpenReview](https://openreview.net/profile?id=%7EYogarajan_Sivakumar1) · [LinkedIn](https://www.linkedin.com/in/yogarajan-sivakumar/)

I am applying to **Fall 2027 PhD programs**. My research asks how we can determine what machine learning models actually learn, whether their internal representations and explanations reflect meaningful concepts, and when their predictions can reliably inform decisions under uncertainty. Working with clinicians on intensive care prediction models taught me that high predictive performance is not sufficient: a model can appear accurate because it learns patterns in the clinical decision-making process rather than the patient's underlying physiological condition.

My research interests center on four closely connected directions:

- **Explainable AI (XAI) and interpretable machine learning:** Developing intrinsically interpretable models and evaluating post-hoc explanations, concept-based and mechanistic interpretability, representation learning, and the relationship between learned concepts and observable model behavior. I am particularly interested in testing explanation faithfulness through controlled interventions, counterfactuals, and negative controls rather than relying solely on plausible explanations or visualization.
- **Causal inference and decision-focused machine learning:** Understanding how confounding, selective labels, informative missingness, and clinical workflow affect observational data; distinguishing predictive associations from causal effects; and developing models that support intervention, risk assessment, and decision-making under explicit assumptions and constraints.
- **Trustworthy and robust machine learning:** Studying uncertainty quantification, probabilistic prediction, calibration, conformal prediction, selective prediction, distribution shift, shortcut learning, fairness, and reliable evaluation. I am interested in learning representations that generalize across populations, institutions, and acquisition settings, and in determining when a model should abstain or defer to a domain expert.
- **Biomedical AI and multimodal learning:** Applying these questions to longitudinal electronic health records, physiological time series (particularly EEG and other biosignals), medical imaging, molecular graphs, and gene expression. I aim to develop physiologically grounded representations, data-efficient statistical and generative models, and multimodal biomedical foundation models, and clinically meaningful validation protocols in collaboration with domain experts.

Across these directions, I combine methodological development with explicit tests of what a model has learned, where its assumptions hold, and how uncertainty changes downstream decisions. My work on large language models extends the same questions to internal representations, behavioral evaluation, and scalable post-training.

## Research and publications

### [NeuroState: Gradient-Isolated Boundary Learning for Interpretable EEG Transformers](https://github.com/Yogarajan12/neurostate)

**First author · IEEE MLSP 2026 (published)** · M.S. Research Capstone, Stevens Institute of Technology

**Authors:** **Yogarajan Sivakumar**, [Hong Man](https://www.stevens.edu/profile/hman)

Developed an interpretable, multiresolution EEG transformer to study how neural networks represent changes in brain activity, rather than simply classifying a recording as a particular state. The motivation is that the timing and meaning of physiological transitions matter in applications such as seizure monitoring and sleep analysis. I designed a boundary-learning module that shapes the model's attention and investigated why the auxiliary output could collapse to a nearly constant signal even while classification remained effective.

Across 11 controlled interventions, gradient isolation—temporarily blocking the classification gradient from reaching the boundary module during its formation—was the only tested approach that prevented collapse. Across five seeds, NeuroState achieved **0.924 ± 0.014 AUROC** on cross-subject seizure detection (CHB-MIT) and **0.596 ± 0.018 Cohen's κ** on the evaluated Sleep-EDF sleep-staging subset. I used controlled ablations, shuffled-input controls, concept-based interpretability (TCAV), and spectral analysis to examine the meaning of the learned signals. The work identifies an architectural failure mode that conventional prediction metrics can miss and motivates a distinction between learning a noncollapsed representation and validating whether it marks a real physiological transition.

[Paper (accepted manuscript PDF)](https://github.com/Yogarajan12/neurostate/blob/main/paper/NeuroState_MLSP2026_accepted.pdf) · [IEEE Xplore](https://doi.org/10.1109/MLSP68619.2026.11772615) · [Code, results, and reproducibility](https://github.com/Yogarajan12/neurostate)

### Explainable and trustworthy clinical AI, causal machine learning, and decision support

**Computational modeling lead · Former NUS Research Assistant; continuing research collaboration** · National University of Singapore × Singapore General Hospital | Duke-NUS Medical School

**Advisors:** [Prahlad Vadakkepat](https://cde.nus.edu.sg/ece/staff/prahlad-vadakkepat/), [Tsong Huey Sophia Chew](https://www.duke-nus.edu.sg/directory/detail/chew-tsong-huey-sophia)

Lead computational research on extubation readiness, reintubation risk, and ICU length of stay using longitudinal, multimodal electronic health records (EHRs), including vital signs, ventilator measurements, laboratory results, and medications. My central research question concerns the **explainability, interpretability, and trustworthiness of clinical machine learning**: do prediction models learn about patients' underlying physiological condition or reproduce decisions clinicians have already made? A highly accurate model may provide little independent information at the bedside if it learns the care processes that also generate its training labels.

**Principal methodological contributions (ongoing research; manuscript in preparation):**

- **Decision-Echo Decomposition (DED).** Developed a statistical auditing framework to quantify outcome information available through clinicians' actions beyond the patient's recorded clinical state, accounting for practice context. DED combines a cross-fitted, patient-cluster-robust conditional-independence test, an **Echo Fraction** based on out-of-fold log-loss reductions, and a patient-day-level measure of how including care-process information shifts predicted log-odds. Evaluated the method using synthetic experiments with known ground truth and sensitivity analyses across adjustment sets. As a data-centric complement to conventional explainable AI (XAI) and feature attribution methods, DED investigates where predictive information originates in the data-generating process, without assuming that charted measurements fully capture physiology or claiming to identify causal effects.
- **Temporal leakage, trustworthy evaluation, and clinical problem formulation.** Identified how clinical documentation timestamps can expose information from after a decision, inflating apparent predictive performance. Reformulated extubation prediction to distinguish reintubation risk among patients already selected for extubation from daily readiness for successful extubation. Developed patient-grouped out-of-fold multimodal modeling, temporal validation, probability calibration, and comparisons with bedside criteria to address selective labels and evaluate predictions at the intended decision time.
- **Model interpretability, explanation faithfulness, and decision reliability.** Audited the faithfulness and clinical relevance of model explanations by comparing grouped SHAP and SAGE, feature-block ablations, and model reliance measures with DED to investigate how correlated clinical variables can carry information about prior clinician decisions even after explicit process features are removed. Developed and evaluated a decision-stability certificate under perturbations to data freshness, clinician-action inputs, and near-optimal model fits, distinguishing prediction stability from clinical decision reliability—two complementary dimensions of model trustworthiness.
- **Causal inference and time-to-event modeling.** Conducted target trial emulation using cross-fitted augmented inverse-probability weighting and negative-control analysis, alongside competing-risks modeling for ICU length of stay. The work examines assumptions and potential confounding when using observational clinical data to study interventions and patient outcomes.

The broader contribution is a methodology for evaluating **whether clinical models provide independent, actionable information beyond what clinicians already know or have acted upon**, rather than relying on predictive performance alone. I aim to extend this research to other clinician-dependent outcomes and multimodal biomedical models, integrating explainable and interpretable AI, causal reasoning, uncertainty quantification, and clinically meaningful validation to develop trustworthy biomedical models in collaboration with domain experts.

### When Role Representations Diverge from Persona Enactment: The Assistant Axis in a Reasoning Model

**First author · ANTHROLOGOS Workshop at AAAI 2027 (accepted; camera-ready pending)** · Team Lead, Algoverse AI Research Program · **Algoverse Merit Scholarship**

**Authors:** **Yogarajan Sivakumar**, Parth Agarwal, [Thomas Jiralerspong](https://thomas.jiralerspong.com/), [Konstantinos Krampis](https://www.gc.cuny.edu/people/konstantinos-krampis)

Led a mechanistic interpretability study building on Anthropic's [*The Assistant Axis: Situating and Stabilizing the Character of Large Language Models*](https://www.anthropic.com/research/assistant-axis). Our work investigates whether a reproducible direction in an LLM's internal activations actually measures the behavior attributed to it, extending the original investigation to reasoning models and testing the relationship between internal role representations and observable persona enactment. We compared **DeepSeek-R1-Distill-Llama-8B** and **Llama-3.1-8B-Instruct**, examining the assistant axis, a direction that contrasts the default assistant with other prompted roles. In DeepSeek, I reconstructed role representations across 275 roles and 240 question IDs and tested their robustness across independent question sets, using activation analysis, PCA, geometric negative controls, and response-length adjustment.

Independently estimated role scores in DeepSeek were strongly correlated (**r = 0.977**), but in a model-masked human evaluation of 96 matched role–question pairs, Llama sustained the requested persona in **93/96** answers compared with **4/96** for DeepSeek. Adjusting for response length also reduced the DeepSeek correlation to 0.878. Together, these findings show why reproducibility of an internal representation is not sufficient evidence that it captures the intended behavioral concept. The research informs the design of more valid interpretability probes and behavioral evaluation protocols for foundation models.

### [RLHFless: Serverless Computing for Efficient RLHF](https://arxiv.org/abs/2602.22718v1)

**Co-authored arXiv v1 preprint · Research Fellow · AI Research in Summer Fellowship** · IntelliSys Lab, Stevens Institute of Technology

**Authors (arXiv v1):** [Rui Wei](https://me.waynetech.site/), [Hanfei Yu](https://hanfeiyu.github.io/), [Shubham Jain](https://www.linkedin.com/in/shubham-jain-jiit/), **Yogarajan Sivakumar**, [Devesh Tiwari](https://www.khoury.northeastern.edu/people/devesh-tiwari/), [Jian Li](https://iacs.stonybrook.edu/people/_affiliates/Jian-Li), [Seung-Jong Park](https://campdir.apps.mst.edu/cgi-bin/cgiwrap/campdir/directory.pl?id=spxzb&mode=detail), [Hao Wang](https://www.stevens.edu/profile/hwang9)

Contributed to a research collaboration on making reinforcement learning from human feedback (RLHF) more computationally efficient. LLM post-training alternates between generating responses and updating model parameters; workloads vary as response lengths change, leaving expensive compute resources idle under conventional static resource allocation. I contributed PPO/GRPO pipeline instrumentation, implementation, experiments, and performance analysis using vLLM, FSDP, and Ray.

The team's serverless framework investigates elastic resource allocation and reducing redundant computation during synchronous RLHF. Across the reported physical testbed and large-scale simulated-cluster experiments, the arXiv v1 preprint reports up to **1.35× speedup and 44.8% lower cost** relative to VERL. The work connects my interests in LLM alignment and evaluation with the practical infrastructure required to run scalable and reproducible post-training experiments.

## Competitions

**First Place — Intuit AI/ML Hackathon: Explainable ML Prediction Challenge, New York City Tech Week 2026**

In a two-person team (with [Huilin Tai](https://haleyyytai.github.io/)), built a discrete-time survival modeling framework for lending decisions where repayment outcomes were available only for previously approved, matured loans. I focused on the statistical problems introduced by selective labels, censoring, confounding, and informative missingness, and on connecting model predictions to an explicit profit-based decision policy rather than optimizing classification accuracy alone. We evaluated inverse-propensity weighting as an overlap diagnostic, calibrated predicted risk, and constructed counterfactual intervention estimates that account for deterministic relationships between features.

On a semi-synthetic benchmark with known intervention effects, the estimator reduced MAE from **0.130 to 0.018** versus naive feature perturbation. This project illustrates how causal reasoning, survival analysis, explainability, and decision-focused evaluation can address real problems created by the process through which data are collected.

[Technical writeup (PDF)](research/Intuit_Technical_Writeup.pdf) · [Official challenge and problem context](https://github.com/intuit/intuit-techweek-nyc-hackathon-2026) · [Event](https://partiful.com/e/EstgcJd2gxjOPGIbPHmv)

## Selected research projects

| Project | Research contribution |
| --- | --- |
| [Fetal ultrasound — selective prediction](https://github.com/Yogarajan12/quality-gated-fetal-ultrasound) | Investigated how a medical image classifier can identify difficult cases and defer them to a human expert rather than force a prediction. Combined an ImageNet-pretrained ResNet-18 with a diffusion reconstruction-variance score and a validation-calibrated deferral gate on 12,400 images. Accepted-case accuracy reached **99.14% at 81.52% coverage** (vs. 95.50% without deferral). Compared softmax confidence, MC dropout, augmentation ensembles, and an out-of-domain diffusion prior: augmentation ensembles achieved error-detection AUROC of 0.905 versus 0.475 for diffusion. This helps identify which uncertainty signals are useful for selective prediction and why generative-model uncertainty must be validated in the target clinical domain. |
| [Cancer drug response — conformal prediction](https://github.com/Yogarajan12/conformal-drug-response) | Studied uncertainty-aware drug sensitivity prediction for precision oncology, fusing molecular graph convolutional networks with cell-line gene expression across 177,310 GDSC1 measurements. The point predictor obtained Pearson r = 0.909 on the reported random drug–cell-line-pair split. Compared residual-based conformal intervals, MC dropout, and deep ensembles; at a 90% nominal target, conformal intervals achieved **90.2% empirical coverage** versus 48.6% for MC dropout. Examined interval width and uneven coverage across prediction ranges, connecting model uncertainty to the reliability of prioritizing drug–cell-line experiments. |
| [Clinical scheduling — risk-aware optimization](https://github.com/Yogarajan12/clinic-overbooking-optimization) | Studied whether individual no-show predictions can inform clinic scheduling while balancing clinician utilization, patient waiting time, and overflow risk. Built an ensemble risk model with chronological validation, compared probability calibration methods, and used SHAP and logistic coefficients to examine risk factors. Developed a Poisson-binomial cost formulation with service-level constraints and compared **12 scheduling policies across 719 held-out sessions** in simulation. Cost sensitivity, calibration audits, and subgroup fairness analyses reveal how the quality of predicted probabilities and the assumptions of the decision model affect operational trade-offs. |
| [LLM agents — evolutionary game theory](https://github.com/Yogarajan12/llm-evolutionary-game-theory) | Investigated whether cooperative behavior observed in individual LLM interactions translates into stable population-level strategies. Evaluated GPT-4o and Claude Sonnet in 1,000 iterated Prisoner's Dilemma games (950 retained) and 40 scripted probes; compared action trajectories with canonical strategies and simulated replicator dynamics. Under opponent- and date-matched comparisons, Claude's cooperation was 5.90 percentage points higher in cybersecurity than business framing. Tie-aware strategy assignment and payoff sensitivity analysis distinguish robust behavioral patterns from conclusions that depend on how strategies and unobserved payoffs are modeled. The repository includes a reproducible offline replay of the archived experiments. |

[Additional research and graduate projects](https://github.com/Yogarajan12?tab=repositories)

## Additional experience

- **Machine Learning & Data Analytics Intern, Test, Technology and Innovation Team, Infineon Technologies (Singapore) · Jun–Dec 2022:** Led the development of a model-agnostic data-quality pipeline using Cleanlab and confident learning to identify potentially mislabeled semiconductor product-test records. Combined ensemble predictions and feature-importance analysis to investigate label noise, improving reported classification accuracy by 4% over the baseline while reducing false positives. Separately, researched and co-developed a Gaussian mixture model-based time-series anomaly detection framework for identifying abnormal manufacturing-tool behavior, comparing PCA, UMAP, and ZIFA for dimensionality reduction and evaluating the approach against industrial benchmarks. This work motivated my interest in data-centric machine learning and model reliability.
- **B.Eng. Design Capstone, National University of Singapore · Team Lead, 2023–2024:** Led the project *Design of a Data-Efficient Cross-Corpus Speech Emotion Recognition System Based on Deep Learning*. The team investigated discriminative and generative domain adaptation and domain generalization for emotion recognition under dataset shift. My primary technical contribution was a generative domain generalization framework pairing a variational autoencoder (VAE) for synthetic Mel-spectrogram generation with a long short-term memory (LSTM) classifier. Designed CNN, Transformer, and RNN baselines and evaluated cross-corpus generalization across RAVDESS, TESS, SAVEE, and IEMOCAP, including held-out target datasets. In one reported RAVDESS-to-TESS comparison, the VAE–LSTM framework achieved 27.9% test accuracy versus 15.7% for the CNN baseline, illustrating the potential of generative augmentation under substantial domain shift.
- **Undergraduate Researcher, National University of Singapore (UROP):** Investigated portable GPU computation and parallel reductions using C++, SYCL, and OpenCL.

## Education

**M.S. Computer Engineering (AI specialization)** · Stevens Institute of Technology · 2026 · 3.81/4.00 · **Stevens Provost Master's Scholarship**  
**Graduate Certificate in AI for Engineering** · Stevens Institute of Technology · 4.00/4.00  
**B.Eng. Electrical Engineering (Honours)** · National University of Singapore · 2024

## Methods and tools

The following methods and tools reflect my research, graduate projects, undergraduate research, and industry experience.

### Research methods

- **Explainable and interpretable AI:** SHAP (local/global, grouped, and interventional attribution), SAGE, LIME, Integrated Gradients, TCAV (concept activation vectors), feature importance, coefficient analysis, gradient-based saliency, attention analysis, activation probing, representation geometry, PCA, UMAP, controlled ablations, and negative controls.
- **Causal and statistical machine learning:** Causal assumptions and counterfactual estimation, confounding and selection-bias audits, propensity-score estimation, inverse-propensity weighting, cross-fitted augmented inverse-probability weighting, conditional-independence and permutation tests, explainable boosting models, discrete-time survival modeling, censoring, informative missingness, and Bayesian classification.
- **Uncertainty, robustness, and evaluation:** Split-conformal prediction, residual-based prediction intervals, MC dropout, deep ensembles, augmentation ensembles, selective prediction and deferral, empirical marginal and subgroup coverage, calibration (isotonic regression and Platt scaling), Brier score, risk-coverage analysis, expected calibration error, ROC/precision-recall analysis, bootstrap confidence intervals, sensitivity analysis, patient-grouped and temporal validation, leakage audits, domain generalization, and subgroup fairness evaluation.
- **Deep learning and representation learning:** Transformers and attention, CNNs (including ResNet and 3D CNNs), MLPs, LSTMs and attention-enhanced recurrent networks, graph convolutional networks, spatio-temporal graph convolutional networks, hidden Markov models, transfer learning, diffusion models (DDPM/DDIM), variational autoencoders, multimodal feature fusion, and molecular graph featurization.
- **Biomedical and clinical machine learning:** Longitudinal EHR analysis, physiological time-series modeling, EEG preprocessing and spectral features, sleep staging, seizure detection, ICU risk prediction, ultrasound classification, drug sensitivity modeling, gene-expression analysis, gait biomechanics, and speech/audio feature extraction.
- **Classical ML and data quality:** Logistic regression, random forests, support vector machines, gradient boosting (XGBoost, LightGBM, CatBoost), model stacking, out-of-fold predictions, hyperparameter search, anomaly detection, noisy-label identification, and imbalanced classification.
- **Decision analysis and AI agents:** Expected-cost optimization, Poisson-binomial distributions, Monte Carlo simulation, dynamic programming, constrained optimization, service-level constraints, policy comparison, fairness and cost sensitivity, evolutionary game theory, replicator dynamics, repeated-game experiments, LLM behavioral evaluation, human annotation protocols, reinforcement learning from human feedback, PPO, and GRPO.

### Software and computing

- **Programming and research workflows:** Python, C/C++, NumPy, pandas, SciPy, Matplotlib, Seaborn, Jupyter, JupyterLab, Google Colab, Git/GitHub, Linux, Streamlit, Gradio, joblib, PyYAML, tqdm, pytest, and GitHub Actions.
- **Statistical and classical machine learning:** scikit-learn, Statsmodels, XGBoost, LightGBM, CatBoost, imbalanced-learn, hmmlearn, umap-learn, missingno, and Cleanlab.
- **Deep learning and generative modeling:** PyTorch, PyTorch Geometric, Torchvision, TensorFlow/Keras, TensorFlow Lite, Hugging Face Transformers, Diffusers, and Hugging Face Accelerate.
- **Explainability and interpretability:** SHAP, Captum, InterpretML, pytorch-grad-cam (Grad-CAM), transformers-interpret, and BertViz.
- **Clinical, causal, molecular, and physiological signal analysis:** lifelines, EconML, MNE-Python, ruptures, RDKit, Therapeutics Data Commons (PyTDC), HDF5, and h5py.
- **Medical imaging, computer vision, and NLP:** OpenCV, scikit-image, Pillow (PIL), NLTK, spaCy, nlpaug, and WordCloud.
- **LLM systems, accelerated and embedded computing:** vLLM, FSDP, Ray, VERL, Hugging Face model tooling, OpenAI and Anthropic Python SDKs, CUDA, SYCL, OpenCL, Intel oneAPI DPC++ Library (oneDPL), GPU profiling and parallel programming, psutil, memory-profiler, and Raspberry Pi.
