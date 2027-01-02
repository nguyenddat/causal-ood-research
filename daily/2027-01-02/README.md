# Daily research requirements — 2027-01-02

## Repository and evidence audit
Latest commits on the default branch include supervisor-authored `5e513fd` (backlog-count correction) and `17c742c` (2027-01-01 requirements), preceded by `72500f3` (COGS guide). No learner-authored research output appears in the latest 12 commits. `daily/2027-01-02/` did not exist at audit time. The only learner-provided journal found is `journal/2026-11-30.md`; it explicitly says independent diagnostic answers and derivations were not yet recorded. The 2027-01-01 requirements and guide are supervisor-authored, not learner evidence.

Current tracked state: `PROGRESS.md` leaves all six areas Unverified; `questions/README.md` and `experiments/README.md` are templates. Topic notes directories exist, including `notes/06-temporal-causality/` and `notes/05-causal-representation/`, but no learner-authored checkpoint was found there in this audit. Do not infer no study from absent commits.

## Mastery assessment (0–5)
All topics remain **Unverified**, not zero, because the available repository evidence does not contain independently authored answers or reviewed experiments:
- Causal foundations: Unverified.
- Causal inference / DML: Unverified.
- Distribution shift / causal-anticausal: Unverified.
- ICP / IRM / REx / GroupDRO and limitations: Unverified.
- Causal representation / identifiability: Unverified.
- Temporal causality / OOD: Unverified.

## Workload decision
The target Todoist project contains 13 active tasks, all overdue as of 2027-01-02; the account-wide overdue query returns the same 13 tasks and the account-wide today query returns none. Do not reschedule, complete, delete, or edit old tasks. Add only one 90-minute task today, aimed at producing independent evidence rather than another broad reading assignment.

## Learning Objective
Critically evaluate whether nonstationary time-series causal discovery assumptions are plausible for Smart Home/NILM. Distinguish (1) temporal nonstationarity, (2) lagged causal dependence, (3) latent or unobserved confounding, and (4) changes in causal mechanisms. Identify what a time-indexed environment variable can and cannot represent, and explain why a discovered lagged graph is not automatically an interventionally identified causal graph.

## Reading Scope
1. Liu et al. (2024), *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning* (FOIL), PMLR 235: https://proceedings.mlr.press/v235/liu24ae.html. Read the Abstract, Introduction, method description and experimental discussion; focus on the two stated obstacles (unobserved core variables and lack of environment labels), surrogate loss, and joint environment-inference/invariant-learning design. Skip supplementary implementation details and full hyperparameter tables on this pass.
2. Sadeghi, Gopal & Fesanghary (published online 16 Nov 2024; journal volume 2025), *Causal discovery from nonstationary time series*, open access: https://link.springer.com/article/10.1007/s41060-024-00679-7. Read Sections 1, 2, 2.1, 2.2 (including 2.2.1 and 2.2.2), 2.3, and Section 4 discussion/conclusion. Focus on Assumptions 1–5, time-indexed node, lagged edges, CI tests, pseudo-sufficiency and the authors' caveat about randomness in time series. Skip detailed financial case-study narratives and hyperparameter minutiae.

## Input
- Today's supervisor-authored [study guide](study-guide.md).
- Existing `PROGRESS.md`, `ROADMAP.md`, `questions/README.md`, `experiments/README.md`.
- Previous supervisor guide: [COGS identifiability audit, 2027-01-01](../2027-01-01/study-guide.md).
- Prerequisites: SCM/DAG, conditional independence, lagged time-series variables, NILM aggregate power. Do not review elementary probability or calculus.

## Output
Required learner-authored output: `journal/2027-01-02.md`. Include:
1. A table of five CD-NOTS assumptions: what it means, observable diagnostic (if any), NILM-specific risk, and what remains untestable.
2. Two competing NILM explanations for a detected time-indexed edge (e.g. occupancy/seasonal confounding versus sensor/measurement drift).
3. A counterexample where lagged predictive dependence exists but the proposed causal interpretation is wrong or incomplete.
4. A comparison of FOIL environment inference with CD-NOTS' time-indexed node: target, assumptions, and what each does not establish.
5. A conservative causal claim and a clearly rejected overclaim; mark AI assistance separately from the unaided first pass.

Optional CPU output: `experiments/2027-01-02-temporal-confounding.py` and `experiments/results/2027-01-02-temporal-confounding.md`. Use synthetic data only; no household-private data.

## Acceptance Criteria
- Correctly state the five CD-NOTS assumptions, especially pseudo-causal sufficiency and causal consistency.
- Explain why time-varying distribution does not by itself prove a causal mechanism changed.
- Distinguish a time-indexed node used to absorb smooth confounding from an observed intervention/environment label.
- Identify at least one time-series CI-test validity issue and explain the paper's own caveat about randomness/p-values.
- Compare FOIL and CD-NOTS without claiming either identifies causal structure from predictive performance alone.
- The first-pass reasoning is authored by the learner before AI critique; no mastery score is raised from supervisor-generated material.

## Checkpoint questions
1. If occupancy changes smoothly over time and is unobserved, when could a time-indexed node act as a useful proxy, and when would it fail to represent occupancy's effect on appliance activation?
2. A NILM graph shows aggregate power at time t-1 associated with appliance ON at t. Give two non-equivalent SCM explanations and one measurement/intervention that could distinguish them.
3. Why does a low conditional-independence-test p-value not, by itself, establish a causal edge in autocorrelated time series?

## Time budget
90 minutes: 30 min targeted reading; 35 min independent assumptions table and competing SCMs; 15 min FOIL/CD-NOTS comparison; 10 min journal and AI disclosure. Optional CPU sanity check only if the written reasoning is complete.

## Study guide
[Temporal causality, nonstationarity and NILM: assumption audit](study-guide.md)
