# Study guide — Independent falsification of FOIL/COGS assumptions

**Date:** 2026-12-26  
**Document type:** Supervisor-authored learning guide. This is not a source paper and does not establish learner mastery.

## Learning objective
Move beyond summarizing FOIL and COGS: independently construct falsifiable counterexamples for their assumptions, then define a leakage-safe cross-house NILM test that distinguishes predictive invariance from causal identification.

## Primary sources (official URLs checked 2026-12-26)
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024, [official PMLR PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf).
   - Read: §2 Preliminaries and Problem Definition (including Assumption 2.1); §3 Challenges; §4 Methodology (environment inference and invariant learning); §5 Experiments (data setup, environment construction, ablations); §6 Conclusion.
   - Skip today: appendix proofs and backbone-specific implementation details.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26, [official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714).
   - Read: temporal causal generative-process background; latent-variable identification; causal/non-causal latent graph discovery; prototype-based domain inference; experiments and conclusion.
   - Skip today: supplementary proof algebra and per-dataset hyperparameter minutiae.

The original papers remain external links; do not copy their copyrighted text into this public repository.

## Conceptual checkpoints

### A. FOIL and environment inference
FOIL addresses two obstacles in time-series invariant learning: an input may omit a core variable that affects the target, and explicit environment labels may be unavailable. It uses a surrogate loss and jointly infers temporal environments while learning invariant representations.

Important distinction: an inferred partition is an algorithmic grouping, not automatically a causal environment. A partition may instead encode season, meter calibration, occupancy schedule, missingness or preprocessing artifacts.

### B. COGS and latent causal representation
COGS imposes temporal structural assumptions on latent variables, seeks to separate causal from non-causal latent factors, and uses non-causal factors to infer domains. This creates additional questions: Are the latent variables identifiable under the actual observation process? Are the structural assumptions plausible? Does a latent coordinate correspond to a physical appliance state, or merely a predictive abstraction?

### C. Invariance versus identification
A stable conditional predictor over a finite collection of observed houses does not by itself identify causal parents. Similar houses, weak shifts, data leakage, proxy features and measurement artifacts can all create apparent invariance.

## Independent reasoning exercises

1. Write a minimal SCM with appliance state A, aggregate power Y, nuisance context Z, house E and measurement process M. Draw arrows and label observed versus latent variables.
2. Construct a case where P(Y|X_I,Z) is stable but P(Z|X_I,E) changes, so marginal P(Y|X_I,E) changes. Explain the failure in words before using equations.
3. Construct a false-positive environment partition: the algorithm separates meter gain or season, not a change in the appliance mechanism. State what observable diagnostic would expose this.
4. Construct a COGS identifiability challenge: two different latent SCMs induce the same observed distribution under the available measurements. State what additional assumption or intervention would distinguish them.
5. Define a cross-house evaluation: leave one house out; split chronologically within each house; fit all preprocessing and environment inference on training houses only; report per-house F1/MAE, worst-house performance, calibration and uncertainty. Explicitly prevent windows from the same time segment leaking across splits.

## Optional CPU experiment (30–40 minutes)
Use NumPy and scikit-learn only. Simulate four source houses and one held-out house. Generate appliance state A, stable A-to-power mechanism, and a nuisance variable correlated with A in source houses but reversed or decorrelated in the held-out house. Add a separate meter-gain shift. Compare:
- ERM on source houses;
- group-balanced empirical risk;
- oracle predictor using the simulated causal state;
- a deliberately spurious predictor using nuisance Z.

Use a fixed random seed. Report per-house F1, MAE and worst-house metric. Include a plot or table of the correlations between Z and A by house. This toy test diagnoses shortcut reliance; it is not a reproduction of FOIL or COGS.

## Required outputs
- `journal/2026-12-26.md`: independent answers to exercises 1–5, with a clear AI-assistance disclosure.
- Optional `experiments/2026-12-26-assumption-falsification.py` and `experiments/results/2026-12-26-assumption-falsification.md`.
- Do not edit existing learner notes or results.

## Acceptance criteria
- Correctly distinguish algorithmic environments from causal environments.
- Give one explicit FOIL failure scenario and one COGS identifiability challenge.
- Explain why predictive invariance is insufficient for causal identification.
- Specify a leakage-safe cross-house protocol and meaningful worst-house metrics.
- Answers are written independently before AI review; no mastery increase is assigned from this guide alone.
