# Daily research requirements — 2027-01-01

## Repository audit
Latest visible commits: supervisor-authored [047cae3](https://github.com/nguyenddat/causal-ood-research/commit/047cae3e8f39e5e6271c29f52e855166848808de) and [f931288](https://github.com/nguyenddat/causal-ood-research/commit/f9312882793e1c3bdc154464577189c8a83579e5), both for 2026-12-31. No learner-authored commit appears in the latest eight commits. `journal/2026-12-31.md` is absent (404); this is not evidence that no study occurred. `PROGRESS.md` still marks all six areas Unverified. `questions/README.md` and `experiments/README.md` contain only templates. The available learner-provided 2026-11-30 journal records reading notes but no independent diagnostic answers. Do not infer mastery from supervisor-authored guides.

## Mastery audit (0–5)
Unverified is not zero. Current evidence does not support a numeric score:
- Causal foundations: Unverified.
- Causal inference / DML: Unverified.
- Distribution shift / causal-anticausal: Unverified.
- ICP / IRM / REx / GroupDRO: Unverified.
- Causal representation / identifiability: Unverified.
- Temporal causality / OOD: Unverified.

## Workload decision
Todoist has 11 active tasks in the target project, all overdue as of 2027-01-01; the account-wide today-plus-overdue query returned those same 11 items and no other overdue task in its result. Preserve all old tasks unchanged. Add only one 60-minute checkpoint today; do not expand the backlog.

## Learning Objective
Critically audit the identifiability and causal-claim boundary in COGS for transfer to cross-house NILM. Separate (i) latent-variable identifiability under the paper's temporal SCM assumptions, (ii) causal-parent selection for the target, (iii) unsupervised domain inference, and (iv) empirical OOD performance. State which assumptions are observable or falsifiable with aggregate-only NILM data and which remain untestable without extra measurements/interventions.

## Reading Scope
Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26, official open-access PDF: https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714
Read: Introduction; Background / OOD Generalization for Time Series; Temporal Causal Generative Process; Latent Variable Identification Module and Theorem 1; Method (causal vs non-causal latent variables and graph learning); Experiments / Experimental Settings / Ablation Study; Conclusion.
Skip on this pass: supplementary proof details, full hyperparameter tables and implementation minutiae. Focus on assumptions and evidence, not reproducing the architecture.

## Input
- [Today's supervisor-authored study guide](study-guide.md).
- [2026-12-31 FOIL audit guide](../2026-12-31/study-guide.md) and [requirements](../2026-12-31/README.md).
- `PROGRESS.md`, `ROADMAP.md`, `questions/README.md`, `experiments/README.md`.
- Prerequisites: temporal SCM, latent-variable identifiability, NILM aggregate signal and appliance-state distinction. No basic mathematics review.

## Output
Required: `journal/2027-01-01.md` containing (a) a claim/assumption/evidence table for COGS, (b) an aggregate-only NILM transportability critique, (c) two counterexamples or failure scenarios, (d) one conservative claim and one claim not justified, and (e) AI-assistance disclosure. Save any optional synthetic diagnostic as `experiments/2027-01-01-cogs-identifiability.py` and its result as `experiments/results/2027-01-01-cogs-identifiability.md`. Do not edit PROGRESS.md until learner-authored evidence is reviewed.

## Acceptance Criteria
1. Explain why temporal nonstationarity alone does not guarantee identifiable latent variables; state the paper's diversity/independence and invertible-mixing assumptions.
2. Distinguish latent recovery from identifying latent causes of target Y.
3. Give two NILM counterexamples (e.g., aggregate non-identifiability from multiple appliance combinations; occupancy/controller confounding) and specify what additional sensor/intervention would discriminate them.
4. Audit the paper's leave-one-domain-out evidence without treating domain accuracy as causal identification.
5. First-pass reasoning is written before AI feedback; uncertainty is explicit.

## Checkpoint questions
1. If the observation map is not invertible, can COGS uniquely recover appliance-level latent variables from aggregate power? What equivalence class or ambiguity remains?
2. Does identifying a latent temporal SCM imply that a selected latent variable is a causal parent of appliance ON/OFF? Which additional target-generation assumptions are required?
3. What evidence would distinguish a domain-specific latent factor representing sensor gain from one representing a real change in appliance behavior?

## Time budget
60 minutes: 25 min targeted reading; 20 min independent assumption/counterexample table; 15 min journal and AI disclosure. CPU experiment is optional and should be skipped if it would reduce the quality of independent reasoning.

## Study guide
[COGS identifiability and aggregate-only NILM critique](study-guide.md)
