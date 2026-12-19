# Study guide — Anticausal NILM checkpoint
Original supervisor-authored guide, not learner evidence.
## Source
Schölkopf et al. (2012), On Causal and Anticausal Learning, https://arxiv.org/abs/1206.6471 (Abstract and Introduction; official conference PDF https://icml.cc/2012/papers/625.pdf). Verified 2026-12-19. Skip proofs and experiments.
## Theory
A device state Y causes a measured signal X, but NILM predicts Y from X. Bayes: P_e(Y|X) = P_e(X|Y)P_e(Y)/P_e(X). Stable sensor likelihood does not guarantee stable posterior when usage prevalence changes. A change in background loads can also change the likelihood itself. Prior correction only works under label shift and adequate support; target prior must be known or estimated under assumptions, not obtained from test labels.
## Independent exercise
Let Y be binary, P(X=1|Y=1)=0.9, P(X=1|Y=0)=0.2. Source prior 0.2, target prior 0.6. Derive both posteriors for X=0 and X=1 without AI. Draw a DAG with household context, device state, background load and aggregate. Explain which edge or distribution changes when background load changes. Distinguish observing X=1 from intervening on X.
## CPU exercise
NumPy seed 42, 10000 samples per environment. Generate Y and X with the probabilities above. Estimate source posterior from counts; freeze it. Compare target Brier score of frozen predictor and oracle prior-corrected predictor using specified target prior (not target labels for fitting). Repeat with target false-positive rate 0.4 as a mechanism-shift stress test. Record predicted results before running, empirical frequencies, seed, command and limitations. Oracle correction is a diagnostic, not a deployable method.
## Completion
Four posterior values with derivation, DAG, two shift explanations, conditioning/intervention distinction, and optional reproducible experiment. Label AI assistance separately. Use existing Day 00 output paths; do not overwrite existing work.