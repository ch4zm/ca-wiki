---
title: Local structure theory
category: Concepts
summary: A hierarchy of analytical approximations to a cellular automaton's statistics, built on block probabilities and ordered by block size - mean-field (1 x 1) at the bottom, one-dimensional (1 x n) theories next, and fully two-dimensional (2 x 2) theories above; each order generalizes the one below and estimates the next generation by extending block probabilities and pushing them forward under the rule
tags: [concept, local-structure-theory, mean-field, block-probability, density, analysis]
sources: [gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension, reia-kinouchi-2014-life-near-critical-metastable-state]
created: 2026-11-26
updated: 2026-11-26
---

# Local structure theory

## Description

**What it is.** Local structure theory is an analytical method for computing the
statistical properties of a cellular automaton's evolution. It is a generalization of
mean-field theory, resting on the assumption that the correlations an automaton creates
decay with distance. Starting from a consistent assignment of probabilities to blocks of a
fixed finite size, the theory extends those probabilities to blocks of all sizes, then maps
the resulting measure forward under the rule to estimate the next generation.[^1]

**Mean field is the zero order.** The lowest order of the theory carries probabilities on a
(1 x 1) frame - a single cell - and is identical to mean-field theory. Mean field assumes
the evolution creates no correlations, so the density at the next generation is a
polynomial in the current density, summed over every neighborhood block (for a
Moore-neighborhood rule, all (3 x 3) blocks). The fixed points of this polynomial
recursion are taken as the approximation to the long-run density.[^2] In the single-site
form the neighbor count is binomial in the density, and the map for Life is 28 rho^3
(1-rho)^5 (3-rho), with stable fixed points at rho = 0 and rho = 0.37 and a saddle at
rho = 0.19.[^6]

**Higher orders add block structure.** A (1 x n) theory tracks probabilities of horizontal
blocks of length n and can express correlation only along one direction. A (2 x 2) theory
is the first that connects correlations in both spatial dimensions. Each step up extends
block probabilities by a Bayesian extension - a formula rational in the smaller blocks'
probabilities - to the larger blocks that are the inverse image of a block under the rule,
then sums over those predecessors.[^3]

**Approximation in two dimensions.** In one dimension the extension is exact and is an
n-step Markov process. In more than one dimension the exact maximum-entropy extension
becomes a system of polynomial equations with no closed-form solution in general, and the
approximate Bayesian extension can assign probabilities that fail to sum to one. The theory
patches this by handing the all-zero block whatever probability is left over.[^4]

**What it shows for Life.** For the Game of Life on the square lattice, the predicted
long-run density is 0.37 under mean field, 0.30 under the (1 x 2) and (1 x 3) theories, and
0.036 under the (2 x 2) theory. Monte Carlo sampling gives about 0.029 +/- 0.009, so only
the fully two-dimensional order lands within experimental error of the measured value. The
one-dimensional orders barely improve on mean field, and all orders get the first
generation right (about 0.27) before correlations develop.[^5]

**Why mean field overshoots.** Reia and Kinouchi attribute the gap between the mean-field
0.37 and the square-lattice 0.03 to vacuum nucleation: bubbles of the rho = 0 phase nucleate
inside the alive phase and grow, so the observed density is a spatial average of vacuum and
rho*-like regions. They define an interfacial density rho+ = rho*/2 and a rule-table control
parameter sigma_0 = (1 - M(rho+))/(1 - rho+) that tells whether the vacuum phase expands
(sigma_0 > 1) or contracts (sigma_0 < 1). Life sits at sigma_0 = 1.006, just at the
threshold, so its zero-phase nucleation is a slow power law.[^7]

## Appearances in Sources

- [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] - the method extended to multi-dimensional lattices and tested on Life
- [[reia-kinouchi-2014-life-near-critical-metastable-state](pages/reia-kinouchi-2014-life-near-critical-metastable-state.md)] - the single-site return map and sigma_0 as a stability control parameter

## Related Concepts

- [[cellular-automaton](pages/cellular-automaton.md)] - the object whose statistics the theory approximates
- [[self-organization](pages/self-organization.md)] - mean-field theory in one dimension, where it fails by 10-20%
- [[lambda-parameter](pages/lambda-parameter.md)] - the one-number level below mean field in Gutowitz's hierarchy
- [[game-of-life](pages/game-of-life.md)] - the rule whose density the (2 x 2) theory reproduces

[^1]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.57-58, 61-62 [synthesis] - "The local structure theory is a generalization of the mean-field theory"; it assumes "the correlations generated by cellular automaton evolution decay with distance"; block probabilities are extended to all sizes and the local structure operator maps them forward under the rule

[^2]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] p.62 [synthesis] - "the local structure theory on a (1 x 1)-frame is identical with the mean-field theory"; mean field assumes no correlation is generated; the next density is a polynomial in the current density summed over all (3 x 3) blocks; "The fixed points of this polynomial recursion equation are taken as an approximation to the density in the limit of large time"

[^3]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.62-63 [synthesis] - the (1 x 2) theory estimates the probability of a (3 x 4) block from its (1 x 2) sub-blocks and "only one-dimensional correlation may be expressed in terms of (1 x 2)-blocks"; the (2 x 2) theory estimates a (4 x 4) block from its (2 x 2) sub-blocks

[^4]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.59-60, 63-64 [synthesis] - in one dimension a finite block measure is "equivalent to a Markov process with memory n"; in more than one dimension the maximum-entropy extension becomes a system of polynomial equations; the approximate extension may violate normalization, fixed by assigning the all-zero block the leftover probability

[^5]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] p.64, 66 [synthesis] - "The large time density is 0.37 for the first order (mean-field) theory, 0.30 for the (1 x 2) and (1 x 3) theories, and 0.036 for the (2 x 2)-theory"; Schulman and Seiden "report the large time density as 0.029 +/- 0.009"; "The one-dimensional theories are only slightly better at predicting limit density than the [zero-dimensional] mean-field theory"; first-generation density about 0.27
[^6]: [[reia-kinouchi-2014-life-near-critical-metastable-state](pages/reia-kinouchi-2014-life-near-critical-metastable-state.md)] pp.3-4 [synthesis] - the neighbor count is binomial (Eq. 2); Life's map is 28 rho^3 (1-rho)^5 (3-rho); "There are three fixed points. Two of then, rho_0 = 0 and rho* = 0.37, are stable ones, while the fixed point rho_s = 0.19 is unstable (the saddle point)"
[^7]: [[reia-kinouchi-2014-life-near-critical-metastable-state](pages/reia-kinouchi-2014-life-near-critical-metastable-state.md)] pp.4-5, 7-9 [synthesis] - vacuum bubbles "appear and grow"; rho+ = rho*/2; sigma_0 = (1 - M(rho+))/(1 - rho+); "LIFE (sigma_0 = 1.006) is near criticality in the sense that zero phase nucleation is slow (a power law growth)"
