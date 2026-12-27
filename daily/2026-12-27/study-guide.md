# Study guide — From FOIL/COGS critique to a falsifiable NILM protocol

**Date:** 2026-12-27  
**Type:** Supervisor-authored study guide; not a source paper and not evidence of learner mastery.

## Learning objective
Turn yesterday's conceptual critique into a testable protocol. Separate (i) predictive robustness, (ii) recovery of a stable predictive mechanism, and (iii) identification of the true latent causal variables. These are distinct claims.

## Primary sources (official URLs verified 2026-12-27)

1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024, [PMLR paper page](https://proceedings.mlr.press/v235/liu24ae.html) and [official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf).
   - Read the paper's problem setup, the discussion of unobserved core variables and missing environment labels, FOIL's environment inference and invariant representation method, experiments/ablations, and conclusion.
   - Skip appendix proofs and backbone-specific implementation details today.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26, [official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714).
   - Read: Introduction; Background → Temporal Causal Generative Process; Latent Variable Identification Module → Identifiability of Latent Variables; Method → Causal Featurizer / graph discovery and Domain Inference; experiments and conclusion.
   - Skip supplementary proof algebra and dataset-specific hyperparameter minutiae.

The named sections above were checked against the official paper text. Do not copy source-paper text into this public repository.

## Core ideas

### 1. Three levels of claim
- **Predictive robustness:** a predictor's error remains acceptable on held-out environments.
- **Mechanism invariance:** a conditional relationship or causal mechanism remains stable under a stated family of environment changes.
- **Causal identification:** the observations plus explicit assumptions uniquely determine a causal object (possibly only up to a defined equivalence such as permutation/component-wise transformation).

A good worst-house score supports the first claim only. It does not by itself establish the second or third.

### 2. FOIL: inferred groups are not automatically causal environments
FOIL tackles time-series invariant learning when inputs may omit core variables and environment labels are unavailable. It jointly infers temporal environments and learns invariant representations. But inferred groups are algorithmic partitions. They may encode calendar period, meter calibration, missingness, occupancy routine, or actual mechanism changes. The researcher must test which explanation is consistent with external diagnostics.

### 3. COGS: identifiability is conditional
COGS assumes a nonlinear invertible observation mixing and a temporal SCM with lagged parents, independent exogenous noise, and no instantaneous causal links. Its latent-identifiability argument relies on sufficiently diverse nonstationary domain effects. If these assumptions fail, or domain variation is too weak/redundant, learned coordinates need not identify physical appliance states. Better OOD prediction is not a proof that latent variables have their intended causal meaning.

### 4. NILM-specific confounding of interpretation
A change in meter gain/offset can shift aggregate and submeter observations without changing appliance dynamics. Occupancy changes can alter appliance prevalence while leaving device-level electrical signatures stable. Appliance replacement or voltage/frequency changes may alter the measurement mechanism itself. Treat these as distinct shift hypotheses rather than one generic “new house” domain.

## Independent reasoning exercises

1. Draw a small SCM with latent appliance state A, aggregate measurement X, meter calibration C, and occupancy O. Show one case where inferred temporal groups separate C but the appliance-state-to-power mechanism is unchanged.
2. Construct a second case where an appliance's physical power signature changes. Explain why this is closer to mechanism shift than calibration shift.
3. For each case, state what FOIL's inferred environments can reveal and what they cannot establish without independent measurements or interventions.
4. Explain the COGS identifiability assumptions in your own words. Name one assumption that may be implausible for NILM and give a measurable diagnostic or sensitivity analysis.
5. Write a claim table with columns: observed result, supported claim, unsupported stronger claim, extra evidence needed.

## CPU-friendly experiment (optional, 30–40 min)
Create a synthetic time series with:
- binary appliance state A_t with persistent ON/OFF transitions;
- observed power X_t = gain_d * A_t + offset_d + noise;
- environment 1 and 2 differing only in gain/offset;
- a separate condition where the appliance amplitude itself changes.

Fit a simple threshold or logistic baseline on environment 1. Evaluate on environment 2 and the mechanism-change condition. Report F1, MAE (if predicting power), and calibration/threshold sensitivity. This is a diagnostic toy experiment, not a causal discovery benchmark. Fix seed, keep temporal ordering, and do not tune on the held-out environment.

## Required output
- `journal/2026-12-27.md`: five independent answers, one claim table, uncertainty log, and a brief AI-assistance disclosure.
- Optional: `experiments/2026-12-27-calibration-vs-mechanism.py` and `experiments/results/2026-12-27-calibration-vs-mechanism.md`.

## Completion criteria
- Distinguish predictive robustness, mechanism invariance, and causal identification without conflating them.
- Provide two explicit shift-generating SCMs (calibration-only vs mechanism change).
- State at least one COGS identifiability assumption and a plausible NILM failure mode.
- Define an evaluation split that avoids temporal and house leakage; report per-house and worst-house metrics if real house data is later used.
- Answers are learner-authored first; AI feedback is recorded separately. No mastery increase is granted merely for completing this guide.
