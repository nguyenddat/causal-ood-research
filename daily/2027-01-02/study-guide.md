# Study guide — Temporal causality, nonstationarity and NILM

**Date:** 2027-01-02  
**Authorship:** Supervisor-authored synthesis for independent study. This guide is not source text and is not evidence of learner mastery.

## Research question
When a time-series causal discovery method finds lagged dependencies and nonstationarity, what can it legitimately claim about causal mechanisms in Smart Home/NILM?

## Primary sources (open access; URLs checked 2027-01-02)

### 1. FOIL — Liu et al. (ICML 2024)
Official PMLR page: https://proceedings.mlr.press/v235/liu24ae.html  
Official PDF: https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf

Read: Abstract, Introduction, method description, experiments and discussion. Focus on the unobserved-core-variable problem, absent environment labels, surrogate loss, and alternating/joint environment inference with invariant learning. Skip supplementary implementation detail and full hyperparameter tables.

### 2. CD-NOTS — Sadeghi, Gopal & Fesanghary
Open-access article: https://link.springer.com/article/10.1007/s41060-024-00679-7  
Published online 16 November 2024; journal volume 19 (2025).

Read: Sections 1, 2, 2.1, 2.2 (2.2.1 and 2.2.2), 2.3, and Section 4 discussion/conclusion. Skip detailed financial case-study narratives and hyperparameter minutiae.

## Theory in Vietnamese

### A. Nonstationarity is a property of distributions, not a causal explanation
A variable may be nonstationary because its marginal distribution changes, because its conditional mechanism changes, because an upstream parent changes, or because measurement changes. These explanations are not equivalent.

For a time series variable V, CD-NOTS defines nonstationarity through time dependence of its conditional mechanism, informally:
`P(V_t | PA(V_t))` changes with time.  
A detected association with a time index U_t is evidence of temporal variation under the model and test assumptions; it does not automatically reveal which physical process caused that variation.

### B. What the time-indexed node assumes
CD-NOTS introduces U_t to represent smooth time-varying confounding and uses lagged variables in conditional-independence tests. Its key assumptions include:
1. Nonstationarity: at least some conditional distributions vary over time.
2. Pseudo-causal sufficiency: potential confounders can be represented as smooth functions of time.
3. Causal faithfulness: observed conditional independences reflect the relevant graph structure.
4. Randomness: samples support the assumed null distributions of CI tests.
5. Causal consistency: causal relations repeat consistently through time/lags.

The pseudo-sufficiency assumption is restrictive. A confounder that changes abruptly, varies independently of calendar time, or has a stable but unobserved effect may not be captured by a smooth time node. The paper also explicitly notes that the randomness assumption does not strictly hold for time series, so nominal p-value thresholds may not control false positives as expected.

### C. Lagged dependence is not enough
If aggregate power at t-1 predicts appliance ON at t, possible explanations include:
- genuine appliance transition dynamics;
- occupancy or user intent causing both aggregate power and the appliance transition;
- a controller schedule causing both;
- measurement/sampling artifacts or overlapping windows;
- an omitted appliance whose power is included in the aggregate.

Temporal order helps orient some edges, but it does not remove hidden confounding or selection bias. A lagged predictive edge is not automatically an identified intervention effect.

### D. FOIL and CD-NOTS answer different questions
FOIL targets OOD forecasting through inferred environments and invariant learning, while explicitly addressing unobserved core variables and missing environment labels. CD-NOTS targets causal dependency discovery in nonstationary time series through a time-indexed node, lag-aware CI tests and edge orientation.

Neither method's predictive performance alone proves that inferred environments are interventions, that every recovered edge is causally identified, or that an appliance-level mechanism is recoverable from aggregate-only power.

## NILM-specific assumption audit

Use the simplified measurement equation:
`P_{agg}(t)=\sum_k P_k(t)+P_{background}(t)+\epsilon_t`.

For each assumption, ask:
- Can it be checked from aggregate data?
- Does it require appliance submetering, occupancy, weather, controller logs or calibration metadata?
- Could two different SCMs explain the same observed series?

Important distinction: a time index is not a measured occupancy variable. It can proxy smooth temporal changes only under the method's assumptions.

## Independent reasoning exercises

1. **Assumption table:** For each of the five CD-NOTS assumptions, write its operational meaning, a possible diagnostic, and one NILM-specific failure mode. Label assumptions as statistically testable, algorithmic, or domain-dependent where appropriate.
2. **Competing SCMs:** Explain the same observed lagged association using (A) occupancy as a common cause and (B) a genuine appliance transition mechanism. Draw both DAGs and state one additional sensor or intervention that could distinguish them.
3. **CI-test critique:** Explain why autocorrelation and dependent samples complicate nominal p-values. Propose a block/permutation or residual-diagnostic check, while stating what it does not prove.
4. **FOIL vs CD-NOTS:** Compare target, environment representation, assumptions, and output claim. Do not conflate invariant prediction with causal graph identification.
5. **Claim discipline:** Write one defensible statement from an observational NILM analysis and one stronger causal statement that would require additional evidence.

## Optional CPU experiment (synthetic only)
Generate two short series with a shared latent occupancy process: occupancy drives aggregate background load and independently changes the probability of appliance activation. Compare (i) a naive lagged association test and (ii) a model conditioned on the observed occupancy proxy. Add a second scenario with sensor gain drift. Use a fixed seed, chronological split, and no overlapping train/test windows. Report whether the discovered edge changes across scenarios. This is a diagnostic demonstration, not a validation of CD-NOTS or a causal proof.

## Required output
Write `journal/2027-01-02.md` with the five exercises, assumption/evidence table, two competing SCMs, FOIL/CD-NOTS comparison, conservative conclusion, and AI-assistance disclosure. Keep the unaided first pass separate from AI feedback.

## Completion criteria
- Five assumptions accurately explained, including pseudo-sufficiency and consistency.
- One lagged-edge counterexample and two competing SCM explanations.
- Explicit discussion of time-series CI-test dependence.
- Correct distinction between temporal association, invariant prediction and causal identification.
- Reproducible synthetic experiment only if attempted; record seed, generator, split, metrics and command.
- No change to PROGRESS.md until a learner-authored answer is reviewed.
