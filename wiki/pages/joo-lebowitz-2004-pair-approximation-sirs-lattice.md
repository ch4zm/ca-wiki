---
title: Pair Approximation of the Stochastic SIRS Epidemic Model on the Hypercubic Lattice
category: Sources
summary: Joo and Lebowitz compare mean-field and pair approximation against Monte Carlo simulation for the susceptible-infected-recovered-susceptible epidemic on one- and two-dimensional lattices, showing pair approximation gives consistently better agreement and reproduces the dimensional difference in the critical infection rate - a compartment-model reference for refractory-state cycles, not a cellular automaton
tags: [joo, lebowitz, sirs, epidemic, mean-field, pair-approximation, compartment-model, lattice-model]
sources: [joo-lebowitz-2004-pair-approximation-sirs-lattice]
created: 2026-11-26
updated: 2026-11-26
---

# Pair Approximation of the Stochastic SIRS Epidemic Model on the Hypercubic Lattice

**Source:** raw/joo-lebowitz-2004-pair-approximation-sirs-lattice.pdf (Joo, J., & Lebowitz, J. L. (2004). arXiv:q-bio/0404035v1)
**Date ingested:** 2026-11-26
**Type:** paper

> Locators are the preprint's page numbers (p.1 = first page).

## Summary

The paper studies the susceptible-infected-recovered-susceptible (SIRS) epidemic on one- and
two-dimensional lattices. Each site is susceptible (S), infected (I), or recovered-and-immune
(R), and it transitions S to I at a rate proportional to the number of infected neighbors,
I to R at rate 1, and R back to S at rate gamma. In the limit gamma to infinity the
recovered state is passed through instantly, giving the SIS model (the contact
process).[^1]

Because the moment equations for the site probabilities form an infinite hierarchy, the
paper closes them two ways and compares both to Monte Carlo simulation. The mean-field
approximation (MFA) factorizes the joint probability of a neighboring S-I pair, neglecting
all correlations. The pair approximation (PA) instead keeps single-site and pair
probabilities as unknowns and approximates triads by a product of pairs divided by the
shared site's probability.[^2]

## Key Takeaways

- **The S-I-R-S cycle.** A site cycles susceptible to infected to recovered to susceptible
  again, with gamma the rate at which immunity wears off and delta = 1 the recovery rate.
  This three-compartment cycle is the SIRS model's core.[^1]

- **Pair approximation beats mean field.** Against simulation, the PA gives consistently
  better agreement than the MFA, for steady states and for time evolution. In one dimension
  the improvement is qualitative, not just quantitative.[^3]

- **Critical infection rate.** There is a smallest infection rate lambda_c(gamma) above
  which the epidemic persists. The SIS limit gives lambda_c(infinity) about 1.6489 in one
  dimension and about 0.4122 in two. As gamma tends to zero, lambda_c(gamma) diverges in one
  dimension but stays finite in two or more, a dimensional difference the PA reproduces but
  the MFA misses (MFA gives lambda_c = 1/z, independent of gamma).[^4]

- **Damped oscillations.** Linearizing the pair approximation about its steady state gives a
  fifth-order characteristic polynomial; in some parameter ranges the eigenvalues have
  nonzero imaginary parts, so the system converges to the steady state through damped
  oscillations.[^5]

- **Clustering slows the epidemic.** In the stochastic model infected sites cluster into
  islands, which reduces contacts between S and I and so lowers both the growth speed and
  the peak infected fraction. Both the MFA and PA overestimate the infected density because
  they understate this clustering.[^6]

## Entities & Concepts

- [[sirs-model](pages/sirs-model.md)] - the stochastic epidemic model

## Relation to Other Wiki Pages

The [[greenberg-hastings-rule](pages/greenberg-hastings-rule.md)] source notes that the
random counterparts of its excitable rules connect to epidemic-with-regrowth (forest-fire)
models; this paper supplies the [[sirs-model](pages/sirs-model.md)] side of that
compartmental picture.

[^1]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] p.3 [synthesis] - a site is S, I or R; "S to I at rate lambda n(x)", "I to R at rate delta", "R to S at rate gamma"; n(x) the number of infected neighbors; "The limit gamma to infinity corresponds to ... the SIS model, also known as the contact process"; time units with delta = 1

[^2]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] pp.4-5 [synthesis] - "In the MFA Eqs. (2a)-(2c) are closed by assuming that Pt(Sx, Iy) = Pt(Sx)Pt(Iy), i.e., it neglects correlations between different sites"; in PA the triad is approximated by "the product of two pair probabilities ... divided by the probability Pt(beta_y)" (Eq. 4)

[^3]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] pp.8, 10 [synthesis] - "the PA gives results closer to those obtained from the stochastic model"; "the PA is found to improve over the MFA both for the stationary and for the time dependent states"; abstract: "In one dimension the improvement is even qualitative"

[^4]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] pp.3, 6-7 [synthesis] - SIS critical values lambda_c(infinity) about 1.6489 (d=1) and 0.4122 (d=2); "lim gamma to 0 lambda_c(gamma) ... is finite when d >= 2 while lambda_c(0) = infinity when d = 1"; PA critical curve lambda_c(gamma) = (gamma+1)/(2d-2+(2d-1)gamma); MFA gives lambda_c = 1/z independent of gamma

[^5]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] p.9 [synthesis] - linearization about the steady state, fifth-order characteristic polynomial P5(xi); "The eigenvalues of P5(xi) have non-zero imaginary parts in some regions ... the PA-SIRS system ... will converge to the steady state in a damped oscillatory manner"

[^6]: [[joo-lebowitz-2004-pair-approximation-sirs-lattice](pages/joo-lebowitz-2004-pair-approximation-sirs-lattice.md)] pp.8, 10 [synthesis] - infected sites "cluster into localized islands, reducing the contacts between S and I"; "the clustering of infected sites in the stochastic model reduces both the speed of growth and the maximum fraction of infected sites"; MFA and PA overestimate P(I)
