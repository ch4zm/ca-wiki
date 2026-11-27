---
title: SIRS model
category: Concepts
summary: A stochastic lattice epidemic model whose sites cycle susceptible to infected to recovered to susceptible again by local rates - an interacting particle system, or stochastic lattice gas - whose simulated critical infection rate is bracketed by a mean-field approximation below and a pair approximation above
tags: [concept, sirs, epidemic, stochastic, interacting-particle-system, compartment-model, mean-field, pair-approximation]
sources: [joo-lebowitz-2004-pair-approximation-sirs-lattice]
created: 2026-11-26
updated: 2026-11-26
---

# SIRS model

## Description

**The cycle.** The susceptible-infected-recovered-susceptible (SIRS) model puts each site of
a lattice in one of three states. A susceptible site becomes infected at a rate proportional
to its number of infected neighbors, an infected site recovers to immune at rate 1, and a
recovered site loses immunity and becomes susceptible again at rate gamma. In the limit
gamma to infinity the recovered state is passed through instantly, giving the SIS model, the
contact process.[^1]

**A stochastic lattice automaton.** Sites, discrete states, and local transition rates place
this in the family of cell-based automata with stochastic updating. The paper names the
class an interacting particle system and a stochastic lattice gas.[^2] Unlike the discrete
synchronous steps of a deterministic cellular automaton, the model evolves in continuous
time: each site flips state at a per-site rate rather than all sites updating together.[^1]

**Mean field versus pair approximation.** The site probabilities obey an open hierarchy of
moment equations. The mean-field approximation closes it by factorizing the S-I pair
probability, neglecting correlations. The pair approximation keeps single and pair
probabilities as unknowns and approximates triads by a product of pairs divided by the
shared site's probability. Against Monte Carlo simulation the pair approximation is
consistently better, and in one dimension the improvement is qualitative.[^3]

**Critical infection rate.** There is a smallest infection rate lambda_c(gamma) above which
the epidemic persists. In the SIS limit it is about 1.6489 in one dimension and 0.4122 in
two. As gamma tends to zero, lambda_c diverges in one dimension but stays finite in two or
more - a dimensional difference the pair approximation reproduces but the mean field misses
(mean field gives lambda_c = 1/z). The system converges to its steady state through damped
oscillations in some parameter ranges, and clustering of infected sites slows the
epidemic.[^4]

## Appearances in Sources

- [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] - the mean-field and pair-approximation analysis against simulation

## Related Concepts

- [[greenberg-hastings-rule](pages/greenberg-hastings-rule.md)] - the excitable rules whose stochastic counterparts connect to epidemic (forest-fire) models
- [[local-structure-theory](pages/local-structure-theory.md)] - the mean-field level and its pair refinement, in the CA setting
- [[lattice-gas-automaton](pages/lattice-gas-automaton.md)] - the deterministic particle automaton whose stochastic form shares the lattice-gas name
- [[cellular-automaton](pages/cellular-automaton.md)] - the deterministic counterpart

[^1]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] p.3 [synthesis] - a site is S, I or R; "S to I at rate lambda n(x)", "I to R at rate delta", "R to S at rate gamma"; n(x) the number of infected neighbors; "The limit gamma to infinity corresponds to ... the SIS model, also known as the contact process"; time units with delta = 1

[^2]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] p.2 [synthesis] - "These systems fall into the category of what mathematicians call interacting particle systems and physicists call stochastic lattice gases"; each site is "a small spatial region" whose "time evolution ... is stochastic"

[^3]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] pp.4-5, 8, 10 [synthesis] - MFA assumes Pt(Sx, Iy) = Pt(Sx)Pt(Iy), "it neglects correlations between different sites"; PA approximates the triad by "the product of two pair probabilities ... divided by the probability Pt(beta_y)"; "the PA is found to improve over the MFA both for the stationary and for the time dependent states"; "In one dimension the improvement is even qualitative"

[^4]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] pp.3, 6-7, 9-10 [synthesis] - SIS critical values lambda_c(infinity) about 1.6489 (d=1) and 0.4122 (d=2); "lim gamma to 0 lambda_c(gamma) ... is finite when d >= 2 while lambda_c(0) = infinity when d = 1"; the pair approximation reproduces this while MFA gives lambda_c = 1/z; damped oscillations via nonzero imaginary eigenvalues; clustering "reduces both the speed of growth and the maximum fraction of infected sites"
