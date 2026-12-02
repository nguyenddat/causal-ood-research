# Consolidation — intervention versus conditioning
Original supervisor-authored guide; not learner evidence.

## Reading (20 min, included in existing Day 01 budget)
[Peters et al., Elements of Causal Inference, open book](https://www.loc.gov/item/2020719758/): §6.2 structural causal models and §6.3 interventions; revisit §6.5 only if needed. [Verified publisher contents from Dec 1 review](https://mitp-content-server.mit.edu/books/content/sectbyfn?collid=books_pres_0&fn=11283.pdf&id=11283). Skip estimation and discovery. See [previous reading correction](../2026-12-01/review-and-reading-update.md).

## Concept
An observational conditional distribution selects cases in the original system. An ideal intervention do(X=x) replaces X's structural equation with a constant; other equations and exogenous distributions remain unchanged. For a fully observed acyclic Markovian SCM, the interventional factorization removes the factor for X and fixes its value. This is not generally the same as conditioning on X=x. For NILM, a predictor of appliance state from aggregate power is not automatically a causal effect estimator.

## Independent checks (use existing Day 01 reasoning time)
1. Let Z,U,V be independent standard Gaussians, X=Z+U, Y=2X+3Z+V. Derive E[Y|X=x] and E[Y|do(X=x)] without simulation first. Identify the backdoor path and explain the difference.
2. Compare the chain X→M→Y with the fork X←M→Y. Which conditional independence is shared? What happens to Y under do(X=x) in each graph? State assumptions.
3. In a NILM model A→S←B, S=A+B, explain why observing S differs from replacing the measurement equation with S=s. Would intervening on a recorded meter value physically change appliance consumption in this model?

## Optional verification (within existing experiment time, not extra)
Use NumPy seed 42, n=10000. Simulate the first SCM, estimate observational slope by least squares; simulate do(X=0) and do(X=1) with the same Z,V draws and compare mean outcomes. Compare with analytical slopes. State why this is a simulated intervention, not identification from arbitrary observational data. If Day 01 experiment unfinished, prioritize it instead.

## Output and acceptance
Use the existing Day 01 output files, optionally append a clearly dated section to the learner's own journal or create journal/2026-12-02.md. Show independent derivation, assumptions, and interpretation; label AI assistance. Do not copy solutions. No additional mandatory experiment or task.