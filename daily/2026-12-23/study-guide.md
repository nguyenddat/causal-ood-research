# Study guide — Comparing invariant learning objectives for cross-house OOD
Date: 2026-12-23

> Tài liệu tự biên soạn của supervisor; không phải bằng chứng mastery của người học. Không sao chép văn bản nguồn.

## Learning objective
Phân biệt mục tiêu và giả định của ICP, IRM, V-REx/MM-REx và GroupDRO; giải thích vì sao robust risk hoặc invariant predictor không tự động xác định causal parents; thiết kế phép so sánh công bằng cho cross-house NILM.

## Primary readings (URLs and scope checked 2026-12-23)
1. Peters, Bühlmann & Meinshausen (2016), [Causal inference by using invariant prediction](https://arxiv.org/abs/1501.01332).
   - Đọc: Sections 1.1–1.2 (multi-environment setup and contribution), Section 2 (assumed invariance), Section 3 (methods), Sections 5–6 (relaxations, limitations/discussion).
   - Bỏ qua proof details và application-specific details ở lượt đầu.
2. Arjovsky et al. (2019), [Invariant Risk Minimization](https://arxiv.org/abs/1907.02893), author-hosted PDF: https://leon.bottou.org/publications/pdf/tr-irm-2019.pdf.
   - Đọc: Section 1 Introduction, Section 2 Problem Setup, Section 3 Invariant Risk Minimization, phần experiments/discussion để nhận diện empirical caveats.
   - Bỏ qua derivations dài ở appendix trong buổi này.
3. Krueger et al. (2021), [Out-of-Distribution Generalization via Risk Extrapolation](https://proceedings.mlr.press/v139/krueger21a.html).
   - Đọc: Abstract, Section 1 Introduction, phần method mô tả MM-REx/V-REx, và discussion.
   - Bỏ qua proofs trong supplementary.
4. Sagawa et al. (2020), [Distributionally Robust Neural Networks for Group Shifts](https://arxiv.org/abs/1911.08731).
   - Đọc: Abstract, Sections 1–2, Section 7 comparison with ERM, Sections 8–15 về overparameterization, regularization và early stopping.
   - Bỏ qua dataset-specific implementation details ở Sections 4–6 nếu thiếu thời gian.

## Theory in brief

### ICP — causal identification under invariance assumptions
ICP searches subsets S for which the conditional distribution of Y given X_S is compatible across environments. Under assumptions (including a suitable set of interventions/environments, a correctly specified test/model, and a stable target mechanism), the true causal parents are among invariant sets with controlled error properties. Invariance is a testable implication; causal interpretation depends on the assumptions. Several sets can remain invariant, so uniqueness is not automatic.

### IRM — shared optimal classifier on a representation
IRM seeks a representation where the same classifier is optimal across training environments. Its penalty-based practical objective is a surrogate for a constrained problem. It does not directly estimate a causal graph or parents. Finite samples, optimization, limited environment diversity, and objective surrogates can yield non-causal invariant solutions.

### REx — reduce or extrapolate variation in environment risks
V-REx penalizes variance of training risks; MM-REx considers affine extrapolations of risks. The premise is that observed training-domain variation informs plausible test shifts. If the test environment changes in a direction not represented by training environments, risk equality may not protect performance. Risk parity is not causal identification.

### GroupDRO — worst-group predictive risk
GroupDRO minimizes the maximum risk over predefined training groups. It is valuable when group labels are known and worst-group performance matters. It does not require a causal SCM and does not identify causal parents. Overparameterized models can overfit every training group; regularization/early stopping matter.

## Cross-house NILM mapping
- Environment/group: household (also consider season, meter protocol, device model as separate factors).
- Target: appliance ON/OFF state or appliance power.
- Inputs: aggregate waveform/features, voltage/current features, context and other channels.
- Metrics: per-house MAE/RMSE/F1, worst-house risk, average risk, calibration and performance on held-out houses.
- Leakage warning: do not randomly split windows from the same house across train/test when claiming cross-house OOD.

A fair comparison must hold data splits, feature set, model capacity, tuning budget, and evaluation metrics fixed. Report environment-level risks, not only pooled metrics. State whether house is a meaningful environment or merely a label correlated with acquisition protocol.

## Independent reasoning exercises
1. In one paragraph each, state what ICP, IRM, REx and GroupDRO optimize/estimate. Explicitly identify which method aims at causal parent identification and which aim at robust prediction.
2. Construct a counterexample where GroupDRO improves worst-house risk but selects no uniquely causal feature set.
3. Construct a case where all training-house risks are similar yet a new house fails because its meter calibration or appliance mechanism changes.
4. Explain why a low IRM penalty is not proof that the learned representation is causally sufficient.
5. Propose a cross-house evaluation table: train houses, validation environments, held-out houses, per-house risk, average risk, worst-house risk, and uncertainty.

## CPU experiment (optional)
Generate synthetic environments with NumPy and scikit-learn (seed 23): causal feature C drives Y; proxy Z is correlated with Y in training houses but its coefficient changes in the held-out house. Compare ERM on (C,Z), C-only oracle, and a simple group-balanced/worst-group linear objective if practical. Then add a target-mechanism shift. Report per-environment MSE and coefficients. This is an illustration of objective behavior, not proof of causality or a substitute for REFIT experiments.

## Deliverables
- Learner-authored critique: `notes/04-invariant-learning/2026-12-23-method-comparison.md`.
- Journal: `journal/2026-12-23.md`, including independent answers, confidence, unresolved assumptions, and explicit AI-assistance attribution.
- Optional code/results: `experiments/2026-12-23-invariant-objectives.py` and `experiments/results/2026-12-23-invariant-objectives.md`.

## Completion criteria
- Correctly distinguish four objectives and their target claims.
- Explain at least two failure modes per method, with source-grounded reasoning.
- Give one concrete cross-house NILM counterexample to equating robustness with causality.
- Specify a fair held-out-house protocol and metrics.
- Learner's own written reasoning is required; this guide itself earns no mastery points.
