# Week 1 — Prior shift and identifiability
AI-authored study guide, 2026-12-06.
## Original reading
Schölkopf et al., On Causal and Anticausal Learning (2012), https://arxiv.org/pdf/1206.6471 — opening of §3 and §3.1.1 (Robustness w.r.t. Input Changes). Skip SSL and Section 4 for now.
## Theory
Let Y denote appliance state and X a binary aggregate feature. Set q=P(Y=1), a=P(X=1|Y=1), b=P(X=1|Y=0). The observed marginal m=b+(a-b)q. If a,b are known and stable and a≠b, q is uniquely recoverable; if a=b it is not. Small |a-b| amplifies errors in estimating m. If a,b can change, one marginal generally cannot identify all three parameters. This is a toy model, not evidence that real household NILM satisfies label shift. Target adaptation using unlabeled samples is distinct from domain generalization without target samples.
## Independent questions
1. Derive q from m and state assumptions; compute q for m=.69,a=.9,b=.2.
2. Construct another valid (a,b,q) with m=.69 but a different posterior P(Y=1|X=1). Explain why marginal matching alone cannot establish predictive invariance.
3. Explain why a finite sample estimate of m becomes unreliable for estimating q when a approaches b. Optional CPU: simulate 1000 Bernoulli observations of X with NumPy seed 42, compare q estimates for (a,b)=(.9,.2) and (.55,.45) at q=.7; repeat 100 times and report RMSE, without clipping or using target labels.
## Completion
Write independent derivation, assumptions and counterexample in journal/2026-12-06.md; label AI assistance. Optional experiment experiments/day00_prior_shift.py (do not overwrite existing work). Record limitations and commit. No new mandatory task beyond Day 00.
