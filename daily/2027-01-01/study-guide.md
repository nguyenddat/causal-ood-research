# Study guide — COGS identifiability and aggregate-only NILM critique

**Date:** 2027-01-01  
**Authorship:** Supervisor-authored synthesis. This is not the source paper and is not evidence of learner mastery.

## Research question
What exactly is identified by COGS under its temporal generative assumptions, and which parts of that claim can transfer to aggregate-only NILM?

## Primary source (official open access)
Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26.
- Official PDF: https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714
- Read: Introduction; Background / OOD Generalization for Time Series; Temporal Causal Generative Process; Latent Variable Identification Module and Theorem 1; Method; Experiments (especially Experimental Settings and Ablation Study); Conclusion.
- Skip: supplementary proof derivations, full hyperparameter tables and implementation details on this pass.
- The PDF states a latent mixing relation x_t = g(z_t), assumes an invertible potentially nonlinear mixing function, models lagged latent parents, domain-specific change factors, mutually independent exogenous noises and no instantaneous latent causal relations. Its identifiability discussion requires sufficiently diverse nonstationary domain effects. Read the theorem and its assumptions rather than relying on the paper's intuitive summary.

## Theory in brief

### 1. Four distinct claims
Do not collapse these:
1. **Latent-variable recovery:** infer coordinates representing the hidden generating process from observed sequences.
2. **Latent causal-graph recovery:** infer lagged dependencies among recovered coordinates.
3. **Target-causal selection:** decide which latent coordinates directly cause target Y.
4. **OOD prediction:** show performance on held-out domains.

Evidence for one does not automatically establish the next. Reconstruction quality or domain separation is not proof of semantic recovery. A recovered latent coordinate may be an invertible component-wise transform or permutation under the theorem's conditions, not necessarily a human-readable appliance identity.

### 2. Why nonstationarity can help—and when it cannot
Temporal variation can provide multiple regimes whose changes constrain the latent dynamics. But “there are several domains” is not enough. The variation must be sufficiently rich in the specific transition mechanisms required by the identifiability theorem. If all domains change in nearly the same direction, or only the sensor measurement map changes, the diversity condition may fail or identify a different latent factorization.

### 3. Aggregate-only NILM is a harder observation problem
For aggregate power, a simplified observation is
P_total(t) = sum_k P_k(t) + P_background(t) + noise(t).
Different appliance-state configurations can yield the same aggregate value. This is a many-to-one measurement map, so the invertible-mixing assumption is not automatically credible. A model may recover stable predictive coordinates without uniquely recovering each appliance's state or causal mechanism.

Potential confounders include occupancy, user intent, thermostat/controller state, appliance age, and sensor calibration. Without submetering or carefully justified interventions, causal attribution from aggregate-only observations is underdetermined.

### 4. Domain inference is not intervention discovery
A prototype cluster inferred from non-causal/domain-specific latent features is an estimated partition. It may encode household identity, sensor gain, season, sampling protocol or appliance composition. It is not automatically a causal environment or an intervention. Validate inferred domains against metadata that was not used to fit the partition, and keep held-out-house labels out of model selection.

### 5. Claim ladder for the paper-to-NILM transfer
- Safe: “COGS improves leave-one-domain-out classification on the reported datasets.”
- Conditional: “The learned representation is stable across the evaluated partitions.”
- Not established by performance alone: “The latent coordinates are physical appliance causes” or “the method identifies appliance mechanisms from aggregate power.”

## Independent reasoning exercises
1. Construct two distinct appliance configurations with the same aggregate power. Explain why this violates a naive invertible observation assumption.
2. Draw two SCMs that produce similar aggregate sequences: (A) stable appliance mechanism plus sensor gain shift; (B) changed appliance activation mechanism. Name one additional measurement or intervention that could separate them.
3. Explain why a theorem about latent-variable identifiability does not, by itself, prove that the latent variable selected for target prediction is a causal parent of Y.
4. Audit leave-one-domain-out evaluation: what is held out, what may be used to infer environments, and what leakage would invalidate the claim?
5. Write one defensible empirical claim and one stronger causal claim that remains unsupported.

## Optional CPU diagnostic
Use a tiny seeded synthetic example with two binary appliances whose power draws can sum to the same aggregate as one appliance. Enumerate configurations and show collisions in P_total. Add a sensor gain parameter and compare the observed aggregate under gain shift versus a changed appliance activation probability. This is a measurement-identifiability sanity check, not a reproduction of COGS. No GPU or external data required.

## Required output
Write `journal/2027-01-01.md` with the five exercise answers, a table with columns “claim / assumptions / evidence in paper / NILM transfer risk / falsification or extra data”, one conservative conclusion, one unsupported causal claim, and AI-assistance disclosure. Keep the unaided first pass separate from AI feedback.

## Acceptance criteria
- State the invertible-mixing and sufficiently diverse nonstationarity assumptions accurately.
- Separate latent recovery, latent graph discovery, target-causal selection and OOD performance.
- Include two concrete aggregate-only ambiguity scenarios and discriminating measurements/interventions.
- Explain why domain clusters are not interventions.
- Do not claim causal identification from benchmark accuracy or visualization alone.
