# Study guide — Independent stress test of NILM temporal OOD protocol

**Date:** 2026-12-29  
**Document type:** Supervisor-authored study guide; not a source paper and not evidence of learner mastery.

## Learning objective
Independently stress-test the leakage-safe protocol proposed on 2026-12-28. The goal is not to reread papers broadly, but to identify hidden assumptions, specify inductive versus transductive evaluation, and decide which claims are justified by the proposed measurements.

## Primary sources (official URLs verified 2026-12-29)

1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024.
   - [Official PMLR paper](https://proceedings.mlr.press/v235/liu24ae.html)
   - [Official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf)
   - Read §2.1 “Time-Series Forecasting: An Out-of-Distribution Generalization View”, §2.2 “Invariant Learning: Out-of-Distribution Generalization with Environments”, §3 “Challenges”, §4.3 “The Time-Series Environment Inference Module”, and §4.4 “The Time-Series Invariant Learning Module”.
   - Skip backbone-specific implementation details and appendix proofs for this session.

2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26.
   - [Official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714)
   - Read the sections “Temporal Causal Generative Process”, “Identifiability of Latent Variables”, “Latent Causal Graph Discovery”, and “Domain Inference”.
   - Skip supplementary proof algebra and dataset-specific hyperparameter tables.

Do not copy source-paper text into this public repository. The papers remain external references.

## Theory: what the protocol can and cannot establish

### 1. Three distinct OOD questions
- **Temporal OOD:** Does a model trained on earlier periods generalize to a later period of the same source population?
- **Cross-house OOD:** Does a model trained on some houses generalize to an entirely held-out house?
- **Combined OOD:** Does it generalize to a later period in a held-out house? Report this separately; it is not interchangeable with either axis alone.

### 2. Leakage is broader than target leakage
Overlapping input windows, target windows, normalization statistics, appliance thresholds, hyperparameter selection, early stopping, and environment discovery can all transmit information from an outer test set. The split must be defined on raw timestamps / house identities before window construction. For a lookback length L and forecast horizon H, document the exact interval convention and purge all shared raw observations; do not assert a universal gap without defining whether windows include endpoints and whether targets are multi-step.

### 3. Environment inference has a deployment contract
If an environment model is fitted using all timestamps including the held-out future period, the evaluation is transductive. This may be a legitimate separate setting, but it must not be presented as inductive generalization. For an inductive claim, fit representation, clustering, centroids, normalization and assignment rules using source/training data only; assign new samples using a frozen rule and never use test targets.

### 4. Predictive robustness is not causal identification
Lower error on a held-out house supports a predictive generalization claim under the tested split. Similar conditional prediction across tested environments may support empirical invariance. Neither alone identifies physical causal variables. COGS-style latent identification depends on structural and observation assumptions; aggregate NILM can be many-to-one, so different appliance configurations may yield similar aggregate power. State this mismatch as a limitation rather than assuming invertibility.

## Independent reasoning exercises

Write answers before consulting AI:
1. Draw a timeline with lookback L=60 samples and horizon H=10. State the exact raw-index sets used by one train window and one test window. Derive a purge rule for your chosen endpoint convention.
2. Give one example where random overlapping-window splitting inflates performance even if labels are never copied directly.
3. Describe a fully inductive environment-assignment rule for a new held-out house. List every fitted object and where it is fitted.
4. Construct two distinct appliance-state configurations that can produce similar aggregate power. Explain why this challenges a one-to-one observation mapping.
5. Create a claim/evidence table for (a) better worst-house F1, (b) empirical invariance of a predictor, and (c) identification of physical causal variables. State the additional evidence each claim needs.

## CPU exercise (optional, 25–35 minutes)
Create a synthetic panel with 3 training houses and 1 held-out house. Use persistent binary appliance states, house-specific calibration gain/offset, aggregate power, and one spurious calendar feature. Compare:
- random split after overlapping windows are created;
- chronological split with an explicit purge;
- leave-one-house-out split.

Use a threshold or logistic baseline, fixed seed, and no deep network. Report per-house F1/MAE and worst-house metric. This is a leakage diagnostic, not a reproduction of FOIL or COGS. Never tune on the outer test house.

## Required output
- `journal/2026-12-29.md`: independent answers, corrected protocol, threat-model checklist, inductive/transductive declaration, claim/evidence table, unresolved questions, and AI-assistance disclosure.
- Optional `experiments/2026-12-29-protocol-audit.py` and `experiments/results/2026-12-29-protocol-audit.md`.

## Acceptance criteria
- Raw-index overlap and purge logic are explicit and internally consistent.
- Temporal, cross-house, and combined OOD are separately defined.
- All fitted preprocessing / thresholds / model selection / environment inference objects are assigned to train-only or clearly declared transductive scope.
- Test-time assignment does not access test targets for the inductive claim.
- Claims distinguish prediction robustness, empirical invariance, and causal identification.
- Learner answers are written independently before AI critique; this guide itself does not raise mastery.
