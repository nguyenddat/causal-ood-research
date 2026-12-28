# Study guide — Leakage-safe temporal and cross-house OOD evaluation

**Date:** 2026-12-28  
**Document type:** Supervisor-authored guide. Not a source paper and not evidence of learner mastery.

## Learning objective
Design an evaluation protocol that tests temporal and cross-house OOD generalization without leaking information across overlapping windows, houses, preprocessing, or inferred environment labels. State precisely what the resulting metrics support—and what they cannot establish about causal identification.

## Primary sources (official sources checked 2026-12-28)

1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024:
   - [Official PMLR page](https://proceedings.mlr.press/v235/liu24ae.html)
   - [Official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf)
   - Read §2.1 “Time-Series Forecasting: An Out-of-Distribution Generalization View”; §2.2 “Invariant Learning: Out-of-Distribution Generalization with Environments”; §3 “Challenges”; §4.3 “The Time-Series Environment Inference Module”; §4.4 “The Time-Series Invariant Learning Module”.
   - Skip today: §4.2 derivation details, backbone implementation details, appendix proofs, and full benchmark tables.

2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26:
   - [Official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714)
   - Read “Temporal Causal Generative Process”; “Identifiability of Latent Variables”; and the method subsections on “Latent Causal Graph Discovery” and “Domain Inference”.
   - Skip today: supplementary proof algebra, optimizer settings, and dataset-specific hyperparameter details.

Section names above were checked against the official papers. Do not copy source-paper text into this public repository.

## Concepts to operationalize

### 1. Three different generalization axes
- **Temporal OOD:** train on earlier time blocks, test on a later untouched block. Randomly splitting overlapping windows can leak nearly identical context and target samples across splits.
- **Cross-house OOD:** hold out an entire house. No statistics, feature normalization, appliance threshold tuning, domain clustering, or model selection may use that held-out house unless the method explicitly has a declared unlabeled adaptation protocol.
- **Cross-house + temporal OOD:** hold out both a house and a future period. This is a harder test and should be reported separately rather than conflated with ordinary leave-one-house-out.

### 2. Inferred environments are fitted objects
FOIL's environment inference uses learned representations and temporal adjacency. If environment labels are inferred using all timestamps before splitting, test information has entered training. Fit the environment inference procedure on training data only, then specify how test-time assignment works. If the method requires joint fitting over test labels/targets, it is not a clean inductive evaluation; declare it as transductive and report separately.

### 3. COGS assumptions and observed NILM data
COGS motivates latent recovery through an invertible observation mapping and temporal SCM with lagged causal parents, independent exogenous noises, and sufficiently diverse domain-specific changes. NILM aggregate measurements may be many-to-one: distinct combinations of appliance states can yield the same aggregate power. This makes the invertibility assumption especially important to scrutinize. A good score cannot validate latent semantic identity without independent evidence.

### 4. Metrics and estimands
For each held-out house, report at minimum appliance-level F1 and MAE (or an explicitly justified task-appropriate metric), plus macro-average and worst-house performance. State whether metrics are calculated over all time points or event windows. Report uncertainty across seeds or temporal blocks when feasible. Avoid selecting a threshold on the test house.

## Independent reasoning exercises

1. Draw a timeline with overlapping input windows and prediction horizons. Show a concrete random-split leakage case and propose a purge/embargo gap sufficient to prevent shared raw timestamps between train and test windows.
2. Write pseudocode for leave-one-house-out nested evaluation: outer held-out house; inner validation using only source houses; all scaling, threshold selection, and model selection inside the inner loop.
3. Specify an inductive protocol for FOIL-style inferred environments. Which objects are fit on source data? How is a new time point assigned without using its target?
4. For COGS, explain why an invertible latent observation map is a strong assumption for aggregate NILM. Give two physical appliance configurations that may produce similar aggregate measurements.
5. Create a claim/evidence table separating: (a) lower held-out-house error, (b) stable conditional prediction across tested houses, and (c) identification of physical causal variables.

## CPU exercise (optional, 30–40 minutes)
Create a small synthetic panel with 4 source houses and 1 held-out house. Generate a binary appliance state with temporal persistence, aggregate power, house-specific gain/offset, and one spurious occupancy/calendar feature. Compare:
- random overlapping-window split;
- chronological split with a purge gap;
- leave-one-house-out split.

Use a simple threshold or logistic baseline; no deep learning is needed. Fix seeds. Report per-split and per-house F1/MAE, and explicitly state that this is a leakage diagnostic—not a reproduction of FOIL or COGS. Do not tune on the outer test house.

## Required output
- `journal/2026-12-28.md`: split diagram, leakage threat model, protocol pseudocode, metric table template, claim/evidence table, unresolved assumptions, AI-assistance disclosure.
- Optional `experiments/2026-12-28-split-audit.py` and `experiments/results/2026-12-28-split-audit.md`.

## Acceptance criteria
- Define temporal, cross-house, and combined OOD test settings separately.
- Explain and prevent overlapping-window leakage.
- Keep preprocessing, thresholds, environment inference, and model selection isolated from outer test data.
- Define test-time environment assignment for any inferred-environment method.
- Report per-house and worst-house metrics and distinguish prediction evidence from causal identification.
- Write the protocol independently before AI critique; no mastery increase from this guide alone.
