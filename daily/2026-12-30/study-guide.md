# Study guide — Independent causal-claim audit for NILM OOD

**Date:** 2026-12-30  
**Type:** Supervisor-authored guide. This is not a source paper and is not evidence of learner mastery.

## Objective
Produce an independently reasoned audit that distinguishes (i) predictive robustness, (ii) empirical invariance across observed environments, and (iii) identification of physical causal variables/mechanisms. Use aggregate NILM as the running example. Do not repeat basic mathematics.

## Primary sources (official, open-access paper pages/PDFs checked 2026-12-30)

1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning* (ICML 2024).
   - [PMLR paper page](https://proceedings.mlr.press/v235/liu24ae.html)
   - [Official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf)
   - Read: §2.1 (time-series forecasting as OOD generalization), §2.2 (invariant learning and environments), §3 (challenges), §4.3 (time-series environment inference module), §4.4 (time-series invariant learning module).
   - Skip: backbone-specific engineering details and appendix proofs for this session.

2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series* (AAAI-26).
   - [Official AAAI paper PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714)
   - Read: “Temporal Causal Generative Process”, “Identifiability of Latent Variables”, “Latent Causal Graph Discovery”, and “Domain Inference”.
   - Skip: supplementary proof algebra and dataset-specific hyperparameter tables.

Do not copy the papers into this public repository.

## Core concepts

### Three claims that must not be conflated
- **Predictive robustness:** a specified metric remains acceptable on a specified held-out distribution. This is a property of a predictor, metric, split and sample.
- **Empirical invariance:** a relationship or predictor appears stable across the environments that were observed or inferred. This depends on environment construction, coverage and statistical power.
- **Causal identification:** the available assumptions and data uniquely determine a causal quantity or latent causal structure (up to an explicitly stated equivalence). Good OOD performance alone does not establish this.

For NILM, a model may predict appliance ON/OFF robustly while using a house-specific calibration artifact, occupancy proxy, or correlated appliance pattern. Conversely, a physical causal variable may be unobserved in aggregate power. State exactly what is observed and what is latent.

### Environment inference is not automatically causal environment discovery
An inferred cluster can represent sensor calibration, season, occupancy, appliance mix, or a mixture. Calling it an “environment” does not prove that it corresponds to an intervention or a distinct causal mechanism. Document the inference features, fit scope, clustering rule, stability checks and whether held-out covariates are used.

### Inductive versus transductive evaluation
- **Inductive:** fit transformations, representation, environment prototypes and model-selection choices using source training data only; assign a new house using a frozen rule without its labels.
- **Transductive:** use unlabeled target-house covariates during adaptation or environment inference. This can be legitimate, but it is a different protocol and must be reported separately.
Never use target labels for either claim.

## Independent reasoning exercises
1. Construct two SCMs that yield similar aggregate-power prediction performance: one in which a feature is causally upstream of appliance state, and another in which it is a house-specific proxy. Explain why F1 cannot distinguish them.
2. Give one example where a cross-house environment cluster reflects calibration shift but appliance activation mechanisms remain stable; give another where the appliance mechanism changes. State what observation could falsify each explanation.
3. For an inductive held-out-house test, list every object that must be fitted on source houses only (scaling, thresholds, feature selection, environment prototypes, hyperparameters). Which frozen mapping is applied to the target house?
4. Write one defensible conclusion and one overclaim from a hypothetical result where worst-house F1 improves but no intervention or latent-variable ground truth is available.

## Optional CPU experiment (25–35 min)
Generate synthetic source/target houses with (a) stable appliance-state mechanism plus house-specific gain/offset and (b) a changed activation mechanism. Compare a simple threshold/logistic baseline under random-window, chronological-purged and leave-one-house-out splits. Use fixed seeds and report per-house F1/MAE and worst-house metric. This is a protocol diagnostic, not a reproduction of FOIL or COGS.

## Required output
Write learner-authored answers and an evidence table to `journal/2026-12-30.md`. Clearly mark any AI critique separately. Do not edit prior journals or claim mastery based on this guide.

## Acceptance criteria
- Three claims are explicitly separated and each has an operational definition.
- At least two competing NILM SCM explanations are provided.
- Inductive/transductive fit scope is explicit, including target-house environment assignment.
- One falsifiable prediction and one limitation are stated for each explanation.
- No claim of causal identification is made from predictive metrics alone.
- AI-assisted text is labeled; independent answers precede AI critique.
