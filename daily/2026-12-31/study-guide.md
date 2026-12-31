# Study guide — FOIL assumptions and temporal NILM OOD falsification

**Date:** 2026-12-31  
**Authorship:** Supervisor-authored synthesis, not a source paper and not evidence of learner mastery.

## Research question
When does invariant learning across inferred temporal environments support cross-house NILM generalization, and when can hidden core variables or invalid environment partitions make the invariance claim misleading?

## Primary sources (official open-access versions verified 2026-12-31)

1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning* (ICML 2024), [PMLR paper page](https://proceedings.mlr.press/v235/liu24ae.html), [official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf).
   - Read: §2.1–§2.2, §3, §4.3, §4.4 and §5 experimental discussion.
   - Skip: backbone-specific implementation details and appendix proof algebra.
2. Sadeghi, Gopal & Fesanghary, *Causal discovery from nonstationary time series* (open access, 2024 online / 2025 volume), [Springer article](https://link.springer.com/article/10.1007/s41060-024-00679-7).
   - Read: Introduction, CD-NOTS method and lagged-dependency treatment, experimental design/comparison, limitations/conclusion.
   - Skip: exhaustive parameter-by-parameter tables on first pass.

## Theory notes

### Invariance depends on environment construction
An invariant predictor seeks a relationship stable across environments. In time series, environments may be inferred from temporal segments. An inferred partition is a statistical construction; it is not automatically an intervention or a causally meaningful regime.

For NILM, a cluster may encode sensor gain/offset, season, occupancy, appliance mix, or a mixture. If the partition uses target-derived features or held-out target covariates, state that explicitly. A cluster label is not proof of a causal environment.

### Hidden core variables
If appliance state depends on unobserved variables such as user intent or controller state, observed aggregate/context may not sufficiently determine the target. Then a stable conditional predictor over observed inputs may fail to exist even if the physical mechanism is stable. An invariance penalty does not automatically repair missing measurements.

### Temporal nonstationarity is not one shift
- Covariate shift: input distribution changes while the relevant conditional mechanism remains stable.
- Mechanism/concept shift: the target-generating conditional changes.
- Measurement/calibration shift: sensor transformation changes, potentially creating an apparent mechanism shift.
- Sampling/aggregation shift: temporal resolution or window construction changes observed dependencies.

Nonstationary time-series causal discovery depends on assumptions about which mechanisms change, lag structure, hidden confounding and adequacy of observed variables.

### A defensible claim ladder
1. “The model improved worst-house F1 on this split” — predictive result.
2. “The fitted relationship was empirically stable across these defined environments” — observed invariance claim.
3. “The selected variables are causal parents” — identification claim requiring stronger assumptions and evidence.
Never jump from level 1 to level 3.

## Independent reasoning exercises
1. Construct a temporal SCM where appliance state depends on an unobserved occupancy/intent variable. Show why two environments can have different observed P(Y|X) although the physical mechanism is unchanged. State what additional measurement could reduce ambiguity.
2. Propose one inferred-environment partition that captures calibration shift and another that captures a real appliance-mechanism change. Give a measurable diagnostic that could disconfirm each interpretation.
3. Give an example where coarse sampling or overlapping windows make a lagged relationship appear contemporaneous. Explain how a purge gap and time-resolution sensitivity check help, and what they do not prove.
4. Write one result statement justified by improved worst-house F1 and one stronger causal statement that remains unjustified. List missing assumptions/evidence.

## Optional CPU experiment (25–35 minutes)
Create a seeded synthetic panel of 4–6 houses with (a) stable appliance activation mechanism plus house-specific sensor gain/offset; (b) a changed activation mechanism; and (c) latent occupancy affecting activation but omitted from observed features. Compare a threshold/logistic predictor under random windows and chronological purged leave-one-house-out evaluation. Report per-house F1, worst-house F1, calibration error if implemented, and environment-cluster composition. This is a diagnostic toy experiment, not a reproduction of FOIL or CD-NOTS. Do not tune on held-out labels.

## Required output
Write journal/2026-12-31.md with answers to all four exercises, a shift/falsification table, explicit inductive/transductive fit scope, one conservative conclusion, one unresolved causal claim, and AI-assistance disclosure. Keep first-pass answers separate from AI feedback.

Optional: experiments/2026-12-31-foil-assumption-audit.py and experiments/results/2026-12-31-foil-assumption-audit.md.

## Acceptance criteria
- Hidden-variable, calibration and mechanism-shift explanations are not conflated.
- At least two competing environment interpretations have falsification tests.
- Temporal leakage and target-label leakage are explicitly controlled.
- Predictive, invariance and identification claims are separated.
- Learner's independent reasoning is distinguishable from AI-authored critique.
