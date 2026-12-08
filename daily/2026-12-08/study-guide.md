# Checkpoint — mechanism shift versus prior shift (AI-authored)
## Primary source
[On Causal and Anticausal Learning (2012)](https://arxiv.org/pdf/1206.6471), §3 opening and §3.1.1, verified in original PDF. Skip SSL and §4.
## Theory
In NILM, let Y be appliance state, A=100Y appliance power, B background load and S=A+B. Even if A|Y is invariant, S|Y can change when background changes. Assuming B independent of Y within each environment, S|Y is a translated background distribution. Thus physical invariance does not imply label shift. A fixed posterior is not guaranteed either. Unlabeled target observations cannot generally distinguish a change in prior from a change in the conditional without extra assumptions.
## Independent exercises
1. Source: Y~Bernoulli(0.2), B~Normal(50,20²); target A: prior 0.7, same B; target B: prior 0.2, B~Normal(100,20²). Derive conditional means and variances of S given Y and marginal means in all three. Which target satisfies label shift? Explain why.
2. Draw a DAG with household H affecting Y and B, Y→A, A→S, B→S. Explain conditioning on S versus intervening on S; identify a collider path.
3. Propose a falsifiable check of S|Y invariance using labeled source households, and explain why passing it does not establish invariance in an unseen target. Separate DG from adaptation.
## CPU check (optional)
NumPy seed 42, 10000 independent samples per environment. Before running, record predicted conditional means. Report empirical conditional means and standard deviations, plus error of fixed rule S>100 in each environment. Target labels only for evaluation, not fitting. Synthetic evidence only; Gaussian background is a toy approximation, not a physical nonnegative load model.
## Completion
Save independent derivations, DAG, assumptions and AI assistance disclosure in journal/2026-12-08.md. Optional code experiments/week1_mechanism_shift.py. Record command and results. Reuse Day 00/01 tasks; no duplicate.
