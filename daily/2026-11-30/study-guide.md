# Day 00 — Diagnostic assessment & causal thinking

## Primary reading (25 min)
Schölkopf et al. (2012), [On Causal and Anticausal Learning](https://arxiv.org/abs/1206.6471). Read abstract and introduction only; skip proofs and experiments today. [Elements of Causal Inference](https://mitpress.mit.edu/9780262037310/elements-of-causal-inference/) is supplementary; no basic math revision required.

## Theory
Prediction estimates a conditional distribution, but intervention changes a structural assignment. For a toy NILM system, let E be household environment, Y appliance state, A appliance power, B background load and X aggregate power. Consider E→Y, E→B, Y→A, A→X, B→X, and optionally E→A for differences in device characteristics. X=A+B. Predicting Y from X reverses the generative direction. Even if P(X|Y,E) is stable, P(Y|X,E) may change when the prior P(Y|E) changes. This follows from Bayes' rule. Neither stable prediction nor a good benchmark alone identifies a causal effect.

## Diagnostic questions (35 min)
Answer independently before consulting AI: (1) Draw the toy DAG, identify two different mechanisms that can shift across houses, and distinguish causal from anticausal prediction. (2) Suppose P(X=1|Y=1)=0.9 and P(X=1|Y=0)=0.2, with P(Y=1)=0.1 versus 0.7 across two environments. Derive P(Y=1|X=1) in each; explain why a stable measurement mechanism is insufficient for invariant posterior prediction. (3) Explain the difference between conditioning on appliance state and intervening on appliance state; give one confounding example and one assumption required to identify an effect.

## Optional CPU check (15 min)
Simulate the binary example with NumPy, seed 42 and 10000 observations per environment. Compare empirical and analytical posteriors. State sampling variability and do not interpret this as real NILM evidence.

## Output (15 min)
Write answers, derivations, DAG and uncertainties into `journal/2026-11-30.md`; optionally save code in `experiments/day00_prior_shift.py`. Separate own reasoning from AI assistance. Push results. No need to reproduce tomorrow's chain/fork/collider exercise.
