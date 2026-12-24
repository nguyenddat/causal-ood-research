# Study guide — COGS and causal representation for temporal OOD
Date: 2026-12-24

> Supervisor-authored learning material. This is a reading aid, not original research evidence and not proof of learner mastery. The paper itself is not copied into this repository.

## Learning objective
Critically reconstruct COGS (Causal OOD Generalization for time-Series): its temporal SCM, latent-variable identifiability assumptions, causal/non-causal latent split, inferred domains, training objective, and evidence for OOD performance. Decide which assumptions are plausible or testable for cross-house NILM and which claims remain stronger than the experiments establish.

## Primary source — verified 2026-12-24
Song, Cheng, Xiao & Suo, “COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series,” AAAI-26.
- Official open paper PDF: https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714
- Read the paper sections: Introduction; Related Work (especially Causal Representation Learning); Background — OOD Generalization for Time Series and Temporal Causal Generative Process; Latent Variable Identification Module — Sequential VAE, Prior Network, Identifiability of Latent Variables; Method — Latent Causal Graph Discovery Module, Causally Invariant Prediction, Domain Inference; Experiments — Baselines, Implementation Details, Experimental Settings, Experiment Results, Ablation Study; Conclusion.
- Focus on the theorem statement and its assumptions, not the full supplementary proof on the first pass.
- Skip the long reference list, supplementary implementation details, and derivation algebra unless needed to resolve an assumption.

## Concepts and reasoning

### 1. Observation model versus latent temporal SCM
The paper assumes observations are produced by a potentially nonlinear invertible mixing map, x_t = g(z_t). Latent components evolve through a temporal SCM with lagged parents, independent exogenous noise, and a domain-specific change factor. The model rules out instantaneous causal edges in its stated setup. These are substantive structural assumptions, not neutral preprocessing choices.

For NILM, possible latent factors include appliance operating state, occupant activity, aggregate background load, device characteristics, and meter calibration. Do not automatically equate a neural latent coordinate with a real physical variable: an invertible component-wise transformation ambiguity still matters, and practical learned latents need external validation.

### 2. Identifiability is conditional
COGS relies on sufficiently rich and diverse nonstationary changes across domains. Its theorem uses linear independence conditions involving higher-order/mixed derivatives of conditional log densities across domains, yielding recovery up to an invertible component-wise transformation and permutation under the stated assumptions.

Ask:
- Are there enough distinct environments?
- Do changes affect latent transition mechanisms richly enough?
- Is the observation mixing invertible and stable?
- Are exogenous noises mutually independent?
- Are there instantaneous effects or unobserved common causes that violate the model?

A theorem under these assumptions does not imply identifiability for arbitrary observational time series.

### 3. Causal and non-causal latent variables
The framework divides inferred latent variables into those assumed to have invariant causal influence on target Y and domain-specific variables that may be spuriously associated with Y. A learned causal-probability graph selects candidate target-related latent dimensions. Treat this as a model-dependent estimate; it is not equivalent to intervention-based proof that a selected dimension is a causal parent.

### 4. Domain inference uses the non-causal representation
The domain inference module clusters domain-specific features using prototypes/contrastive learning. This is an interesting dual use: variables excluded from prediction may still help discover environment structure. But inferred clusters may reflect nuisance acquisition factors rather than causal environments. Check whether a cluster is stable, interpretable, and useful on held-out domains.

### 5. Invariant prediction objective
The causal representation feeds a predictor, with an objective that penalizes variation of prediction risk across inferred domains. This connects to IRM/REx-style invariance, but the representation and environment inference are learned jointly/iteratively. Distinguish:
- stable predictive risk on observed environments;
- stable conditional mechanism;
- correctly identified causal parents;
- generalization to a genuinely unseen mechanism.

These are not interchangeable claims.

## Critical appraisal checklist
1. **Environment validity:** Does each domain correspond to a meaningful change in data generation, or merely a cluster?
2. **Latent validity:** How could one verify that learned coordinates correspond to appliance/occupant/device factors?
3. **Causal validity:** What evidence distinguishes direct causes from proxies?
4. **OOD protocol:** Is the test domain held out at the domain level, with no overlapping windows or subjects?
5. **Metrics:** Are per-domain and worst-domain risks reported, alongside averages and uncertainty?
6. **External validity:** The paper's listed benchmarks are human-activity/health time-series datasets. What changes before applying the method to energy disaggregation?
7. **Task gap:** The paper identifies forecasting and anomaly detection as future directions. NILM disaggregation is another distinct structured prediction setting, not an automatic transfer.

## NILM translation exercise
Construct a hypothetical temporal SCM:
- Occupant activity and schedule influence appliance state.
- Appliance state and device characteristics influence appliance power.
- Meter calibration and background load influence observed aggregate power.
- Aggregate measurement is a mixture of appliance contributions plus noise.

Mark which variables are observed, latent, time-varying, domain-specific, and plausible causes of the appliance target. Identify at least one confounder/proxy and one mechanism shift. Explain why household ID itself should not be used as a causal variable without justification.

## Independent exercises
1. Reconstruct COGS as a block diagram in your own words, including which branch is used for prediction and which for domain inference.
2. State the identifiability assumptions precisely enough to explain why a single household or a small set of nearly identical households may be insufficient.
3. Give a counterexample where prototype clustering discovers meter type rather than a causal environment; explain how this could mislead invariant training.
4. Compare COGS with IRM, REx and GroupDRO: what additional structure does COGS model, and what extra assumptions does it introduce?
5. Design a leave-one-house-out NILM evaluation. Specify household splits, time ordering, appliance availability, per-house MAE/RMSE/F1, worst-house risk, calibration checks, and leakage controls.
6. Identify one falsifiable research question for NILM rather than claiming COGS will work unchanged.

## CPU experiment (optional, 20–30 min)
Use NumPy/scikit-learn only. Generate 3–5 environments with:
- a stable latent cause C driving binary appliance state Y;
- a nuisance latent N correlated with Y in some training houses but with changing correlation in a held-out house;
- observed mixtures X = A[C,N]^T with a fixed invertible mixing matrix, then a second run where the mixing matrix changes by house.

Compare ERM using all observed features with an oracle using C, and a simple domain-clustered or group-balanced baseline. Report per-house F1/MAE (or classification error), seed, sample counts, and coefficients. This toy experiment does not implement COGS and must not be described as reproducing the paper.

## Deliverables
- Independent critique: `notes/05-causal-representation/2026-12-24-cogs-critique.md`
- Journal: `journal/2026-12-24.md`
- Optional synthetic code/results: `experiments/2026-12-24-cogs-toy.py` and `experiments/results/2026-12-24-cogs-toy.md`

## Completion criteria
- Correctly reconstruct the temporal SCM and all major COGS modules.
- List at least four identifiability/model assumptions and discuss whether each is plausible for NILM.
- Identify at least three potential failure modes or validity threats.
- Produce a leakage-safe cross-house protocol and one falsifiable NILM research question.
- Mark which arguments are your own and which were AI-assisted. Do not increase mastery score based on this guide or AI-generated text alone.
