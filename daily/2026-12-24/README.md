# Daily research requirements — 2026-12-24

## Supervisor assessment
The latest repository commits are the 2026-12-23 supervisor-authored guide and plan (b000abfa89fc3913e87616a903f215b1f8e3f735, 02238b8e0d0cdf513b06e01630c814a2d621a44a). No learner-authored comparison, journal, or experiment output is present for 2026-12-23. The corresponding Todoist task remains active and overdue; do not duplicate, complete, or reschedule it. Missing files are missing evidence, not evidence that no study occurred.

PROGRESS.md still marks all six topic groups Unverified. The repository has Day 00 reading notes imported from the learner's Obsidian vault, but no independent answers for the Day 01 SCM/DAG task or subsequent invariant-learning critique. Today's work is a distinct, paper-focused bridge to causal representation and temporal OOD, based on a newly surfaced AAAI-26 paper.

## Learning Objective
Critically reconstruct COGS (Causal OOD Generalization for time-Series): its temporal SCM, latent-variable identifiability assumptions, causal/non-causal latent split, inferred domains, prediction objective and empirical protocol. Determine what would need to change before applying it to cross-house NILM. Separate a theorem's conditional identifiability claim from empirical evidence and from causal proof.

## Reading Scope
1. Song et al., “COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series,” AAAI-26. Official open paper: https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714
   - Read: Introduction; Related Work — Causal Representation Learning; Background — OOD Generalization for Time Series and Temporal Causal Generative Process; Latent Variable Identification Module — Sequential VAE, Prior Network, Identifiability of Latent Variables; Method — Latent Causal Graph Discovery Module, Causally Invariant Prediction, Domain Inference; Experiments — Baselines, Implementation Details, Experimental Settings, Experiment Results, Ablation Study; Conclusion.
   - Skip on first pass: supplementary proof details, long algebraic derivations, reference list, and dataset-specific implementation details that do not affect the assumptions being assessed.
2. Optional context only if needed: Yao, Chen & Zhang (2022), TDRL is cited by COGS for latent temporal identifiability. Use the COGS paper's related-work discussion first; do not spend today's time reconstructing all TDRL proofs.

The official PDF was opened and section headings, theorem statement, experiment setting and conclusion were checked on 2026-12-24. The source paper is not copied into this public repository.

## Input
- [Today's supervisor-authored study guide](study-guide.md).
- [PROGRESS.md](../../PROGRESS.md), [ROADMAP.md](../../ROADMAP.md).
- [Invariant-learning notes index](../../notes/04-invariant-learning/README.md) and [causal representation notes index](../../notes/05-causal-representation/README.md).
- Prior task records in Todoist: Day 00, Day 01, ICP cross-house critique, and ICP/IRM/REx/GroupDRO comparison. Do not treat supervisor-generated guides as learner evidence.
- Domain context: cross-house NILM, household-level shift, appliance ON/OFF or power target. No private household data is required.

## Output
- Learner-authored critique: notes/05-causal-representation/2026-12-24-cogs-critique.md.
- Learner journal: journal/2026-12-24.md.
- Optional CPU synthetic experiment: experiments/2026-12-24-cogs-toy.py and experiments/results/2026-12-24-cogs-toy.md.
- Do not edit existing learner notes or results. Record AI assistance separately and keep personal reasoning identifiable.

## Questions for independent verification
1. Which exact nonstationarity and latent-process assumptions are needed for COGS' identifiability result, and why might they fail across only a few similar households?
2. COGS uses non-causal latent variables for domain inference but causal latent variables for prediction. Construct a case where domain clusters reflect meter type/acquisition protocol rather than meaningful causal environments.
3. What evidence would be required to claim that a learned latent coordinate is a causal parent of appliance state, rather than a predictive proxy?

## Acceptance Criteria
- Reconstruct the COGS pipeline and distinguish prediction branch from domain-inference branch.
- State at least four assumptions and assess plausibility for NILM.
- Identify at least three failure modes/validity threats (latent identifiability, domain inference, causal-parent selection, target mechanism shift, or leakage).
- Propose a leave-one-house-out NILM protocol with time-aware splits, per-house and worst-house metrics, calibration checks, and leakage controls.
- Formulate one falsifiable research question for NILM.
- Mark personal reasoning versus AI-assisted text. No mastery score increase until learner-authored answers are reviewed.

## Duration
120 minutes: 40 min focused reading, 45 min independent reconstruction/critique, 25 min NILM protocol and research question. Optional CPU experiment: additional 20–30 min only if the core deliverables are complete.

## Study guide
[study-guide.md](study-guide.md)

## Evidence and backlog
- All six groups in PROGRESS.md remain Unverified; do not infer zero knowledge from absent commits.
- Active overdue tasks exist in this project: Day 00 diagnostic, Day 01 SCM/DAG, ICP cross-house critique, and 2026-12-23 invariant-method comparison. Do not duplicate or modify them.
- Whole-account overdue items also include the Distributed Systems report in another project. Today's workload is capped at one 120-minute task to avoid compounding the backlog.
