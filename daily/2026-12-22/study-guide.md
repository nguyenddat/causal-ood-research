# Study guide — Invariance, anticausal prediction, and cross-house OOD
Date: 2026-12-22

> Supervisor-authored learning material. It is not evidence of the learner's mastery. Do not copy source-paper text into this public repository.

## Learning target
Explain why causal predictors may preserve the conditional mechanism across environments, why an anticausal predictor can be sensitive to changes in class/device prevalence, and why observed invariance is not by itself proof of causality. Apply the assumptions to cross-house NILM.

## Primary sources and exact reading scope

1. Schölkopf et al. (2012), [On Causal and Anticausal Learning — official ICML PDF](https://icml.cc/2012/papers/625.pdf).
   - Read: **1. Introduction**, **2.1.1 Robustness w.r.t. input changes**, **3. Predicting Cause from Effect**, and **3.2.1 Robustness w.r.t. output changes**.
   - Skip: detailed derivations in Section 4 and empirical results in Section 5 for this session.
   - Verified section headings against the official PDF on 2026-12-22.

2. Peters, Bühlmann & Meinshausen (2016), [Causal inference by using invariant prediction: identification and confidence intervals — author-hosted full PDF](https://people.math.ethz.ch/~peterbu/Files/Manuscripts/invariant-causal-prediction.pdf).
   - Read: **1.1 Data from multiple environments or experimental settings**, **1.2 New contribution**, **2 Assumed invariance of causal prediction**, and the discussion of violations/relaxations in **Sections 5 and 6.2–6.3**.
   - Skip: proofs, Section 7 application details, and appendices unless a specific assumption is unclear.
   - Verified section headings and stated assumptions against the author-hosted PDF on 2026-12-22.

## Core concepts

### 1. Cause-to-effect versus effect-to-cause prediction
A generative mechanism may be stable in the causal direction while the reverse conditional changes. In an image classifier, for example, object class can cause image features; in NILM, appliance state and operating conditions generate electrical measurements, while the model predicts appliance state from measurements. This is an anticausal prediction task.

For an anticausal task:
\[
P_e(Y\mid X)=\frac{P_e(X\mid Y)P_e(Y)}{P_e(X)}.
\]
Even if the sensor likelihood \(P_e(X\mid Y)\) remains stable, a change in appliance prevalence \(P_e(Y)\) can change the posterior. If the measurement process or background-load composition changes, then \(P_e(X\mid Y)\) may change too; prior correction alone is insufficient.

### 2. Invariant prediction (ICP)
Let \(e\) index environments and \(S^*\) denote a candidate set of causal predictors. A central ICP assumption is that a shared mechanism and residual distribution describe the target in every environment:
\[
Y^e=g(X^e_{S^*},\varepsilon^e),\qquad
\varepsilon^e\sim F_\varepsilon,\quad
\varepsilon^e\perp X^e_{S^*}.
\]
The marginal distribution of predictors may vary by environment. ICP tests candidate subsets for invariance and constructs a conservative set of plausible/identifiable predictors. Invariance is evidence under assumptions, not an unconditional causal certificate.

### 3. Assumptions and failure modes to challenge
- **Environment diversity:** environments must induce informative heterogeneity; several nearly identical houses may not identify useful causes.
- **No target intervention / stable target mechanism:** if the target's own mechanism changes, invariance can fail.
- **Hidden confounding:** an unobserved factor affecting both selected predictors and target can break the causal interpretation.
- **Incomplete causal parents:** omitting a direct cause can make the conditional target mechanism vary across environments.
- **Model/test misspecification and finite samples:** a low-powered invariance test may fail to detect changes; a rejected model may reflect the function class rather than causality.
- **Non-identifiability:** multiple predictor sets may satisfy the observed invariance constraints. Do not claim a unique causal graph without the needed assumptions and interventions.

### 4. Cross-house NILM translation
Define target \(Y\) as appliance power or ON/OFF state. Candidate inputs may include local voltage/current features, aggregate load, time-of-day, household context, and other appliance channels. Environment \(e\) may be a house, season, or dataset.

Ask explicitly:
1. Which variables are direct causes of the target versus proxies or consequences?
2. What can change between houses: appliance prevalence, device model, occupancy, background load, sensor calibration, or the physical appliance-to-power mechanism?
3. Which changes preserve \(P_e(Y\mid X_{S^*})\), and which violate it?
4. Are houses legitimate environments, or are they mixtures with different measurement protocols and selection effects?

Do not treat house ID as an intervention label without justification.

## Independent reasoning exercises

1. Construct a DAG for appliance state, appliance power signature, aggregate power, background load, occupancy, and house. Mark the direction of data generation and the direction of prediction.
2. Give one cross-house shift where \(P(X)\) changes but \(P(Y\mid X_{S^*})\) plausibly remains invariant. Give a second where the conditional mechanism changes.
3. Explain why two environments with the same observed conditional distribution do not prove that the selected feature is a direct cause.
4. State at least three ICP assumptions and one observable diagnostic or design choice for each. Separate what can be tested from what must be justified by domain knowledge.
5. Compare ICP's causal-predictor objective with ERM's predictive-risk objective. Explain why GroupDRO may improve worst-group performance without identifying causal parents.

## CPU experiment (optional, 30–40 minutes)
Use synthetic data, NumPy and scikit-learn only. Fix seed 42 and generate three environments. Let a causal feature \(C\) generate target \(Y=2C+\epsilon_Y\); let a proxy \(Z=a_eY+\epsilon_Z\), with environment-specific \(a_e\). Train linear predictors on two environments and evaluate on a held-out environment. Then create a mechanism-shift condition by changing the coefficient from 2 to 3 in the target environment.

Compare:
- ERM using \((C,Z)\),
- predictor using \(C\) only (oracle causal-feature baseline),
- predictor using \(Z\) only.

Report train/test MSE, coefficients, seed, generator, and a short explanation. This is a controlled illustration, not a causal discovery algorithm and not evidence that a real NILM feature is causal.

## Deliverables and completion criteria
- Learner-authored note: `notes/03-distribution-shift/2026-12-22-invariance-critique.md`.
- Optional script/result: `experiments/2026-12-22-invariance-toy.py` and `experiments/results/2026-12-22-invariance-toy.md`.
- Journal: `journal/2026-12-22.md` with answers, assumptions, confidence, unresolved questions, and a clear AI-assistance attribution section.

Complete when the learner can (a) draw and explain the NILM DAG, (b) distinguish prior/covariate/mechanism shift, (c) state ICP's invariance assumption and at least three limitations, (d) explain why invariance is not sufficient for causal identification, and (e) produce one falsifiable cross-house hypothesis. The learner's own answers—not this guide—are the evidence.
