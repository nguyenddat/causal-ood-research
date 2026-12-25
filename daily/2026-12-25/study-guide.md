# Study guide — FOIL, COGS and causal OOD for time series
**Date:** 2026-12-25  
**Type:** Supervisor-authored synthesis guide; not a source paper and not evidence of learner mastery.

## Learning objective
Compare FOIL's invariant forecasting with inferred temporal environments and COGS' latent causal representation learning. Identify which assumptions are testable in cross-house NILM. Distinguish stable predictive risk from identified causal mechanisms.

## Primary sources (verified 2026-12-25)
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML/PMLR 235 (2024), [official PMLR PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf).
   - Read: Abstract; §1 Introduction; §2 Preliminaries and Problem Definition (especially §§2.1–2.2 and Assumption 2.1); §3 Challenges; §4 Methodology (especially §§4.1–4.4); §5 Experiments (setup and main results); §6 Conclusion.
   - Skip first pass: appendix proofs, backbone-specific implementation details and reference list.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26, [official open PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714).
   - Read: Background on temporal causal generative process; Latent Variable Identification Module; Method sections on latent causal graph discovery, causally invariant prediction and domain inference; Experiments and Conclusion.
   - Skip first pass: supplementary proof algebra and dataset-specific hyperparameter minutiae.

## Core ideas

### 1. FOIL's problem formulation
FOIL studies forecasting where historical and future distributions differ. Its invariant-learning baseline assumes a subset of input features is sufficient for the target and has an invariant conditional distribution across environments: P^e(Y|X_I)=P^{e'}(Y|X_I).
In time series, an unobserved core variable Z may affect the target and vary with environment. Even if the mechanism P(Y|X_I,Z) is stable, marginalizing over environment-dependent P^e(Z|X_I) can make P^e(Y|X_I) change. This explains why naive ICP/IRM-style assumptions can fail.

### 2. FOIL's response
FOIL does not observe Z directly. It decomposes the target conceptually into a sufficiently predictable component and an uncertain component, then uses an instance-residual-normalization surrogate loss. It alternates between a time-series environment inference module (multiple heads plus temporal adjacency regularization) and an invariant learning module. At test time the invariant learning module predicts.
Critique: inferred environments are not automatically causal environments. The surrogate depends on target-decomposition assumptions.

### 3. How COGS differs
COGS emphasizes latent causal representation: a temporal latent SCM, identifiability conditions, a causal/non-causal latent split, and domain inference using non-causal latent dimensions. This offers a richer causal model but introduces stronger latent-variable assumptions. A recovered latent coordinate is not automatically a physically validated appliance cause.

### 4. Prediction invariance is not causal identification
Similar risks across observed environments can arise because environments are too similar, splits leak houses/windows, a proxy remains predictive, or inferred domains capture acquisition artifacts. Report average and worst-house risk, per-house metrics, uncertainty, calibration, and strict leave-one-house-out splits. Invariance over finite observed houses is evidence, not proof, of a causal mechanism.

## NILM translation exercise
Construct a temporal SCM with occupant activity/schedule, appliance state, appliance power, background load, meter gain/offset and aggregate power. Mark observed and latent nodes. Propose one nuisance-association shift, one appliance-state-to-power mechanism shift, and one unobserved-context shift. For each, assess whether FOIL's target-sufficiency idea or COGS' latent identifiability assumptions plausibly hold, and name an observable diagnostic that could falsify the claim.

## Independent reasoning tasks
1. Explain why changing P^e(Z|X_I) can break invariance of P^e(Y|X_I), even when P(Y|X_I,Z) is stable.
2. Compare FOIL and COGS: target task, latent assumptions, environment handling, invariant objective, test-time path, strongest claim and failure modes.
3. Give a counterexample where FOIL's inferred temporal environments separate seasonal/meter artifacts rather than causal regimes.
4. Give a counterexample where COGS' latent variables are non-identifiable or physically uninterpretable in a small cross-house sample.
5. Propose one narrow research question testable with aggregate and appliance channels, without assuming either method transfers unchanged.

## CPU experiment (optional, 25–35 min)
Use NumPy/scikit-learn. Simulate 4 source houses and 1 held-out house. Generate a stable appliance-state mechanism plus a nuisance feature correlated with state in source houses but decorrelated/reversed in the held-out house. Add a second condition with a house-specific meter affine transform. Compare ERM, group-balanced training and an oracle using the stable latent cause. Fix the seed, avoid overlapping windows, and report per-house F1 and worst-house score. This is a diagnostic toy, not a reproduction of FOIL or COGS.

## Outputs
- notes/05-causal-representation/2026-12-25-foil-cogs-synthesis.md
- journal/2026-12-25.md
- Optional: experiments/2026-12-25-cross-house-shift.py and experiments/results/2026-12-25-cross-house-shift.md

## Acceptance criteria
Explain the unobserved-core-variable problem and FOIL's response; distinguish inferred temporal environments from causal environments; contrast FOIL and COGS without conflating invariant prediction with causal identification; give two falsifiable NILM failure scenarios and a leakage-safe protocol; mark personal reasoning separately from AI assistance. No mastery increase until learner-authored synthesis is reviewed.
