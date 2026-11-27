---
title: Local Structure Theory in More Than One Dimension
category: Sources
summary: Gutowitz and Victor extend local structure theory - a hierarchy of block-probability approximations that generalizes mean-field theory - from one-dimensional cellular automata to multi-dimensional Euclidean lattices, and test it on the Game of Life, where the (2 x 2) theory predicts long-run density 0.036 against the measured 0.029
tags: [gutowitz, victor, local-structure-theory, mean-field, game-of-life, density, block-probability]
sources: [gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension]
created: 2026-11-26
updated: 2026-11-26
---

# Local Structure Theory in More Than One Dimension

**Source:** raw/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.pdf (Gutowitz, H. A., & Victor, J. D. (1987). *Complex Systems* 1(1), 57-68)
**Date ingested:** 2026-11-26
**Type:** paper

> Locators are the journal's printed page numbers (PDF page n = printed page 56 + n).
> The paper cites Gutowitz, Victor & Knight's one-dimensional local structure theory (then
> submitted to *Physica D*) as its origin, and Schulman & Seiden's Monte Carlo density for
> Life; neither is read here.

## Summary

The paper develops the local structure theory for cellular automata on lattices of more
than one dimension. Local structure theory is a generalization of mean-field theory, built
on the assumption that the correlations a cellular automaton creates decay with distance.
Given a consistent assignment of probabilities to blocks of a fixed finite size, the theory
extends those probabilities to blocks of all sizes and then pushes the resulting measure
forward under the rule, giving an estimate of the next generation's statistics.[^1]

In one dimension this extension is a Markov process, and the machinery is exact. In more
than one dimension the maximum-entropy extension is no longer solvable in closed form: the
variational problem becomes a system of polynomial equations, and each larger frame needs a
new, bigger system. The paper therefore uses an approximate Bayesian extension, the direct
analogue of the one-dimensional formula, adjusting it when needed so the result stays
normalized and shift-invariant.[^2]

The theory is ordered by the size of the block whose probabilities are carried. A (1 x 1)
frame is mean-field theory. A (1 x n) frame tracks correlations along one direction only.
The (2 x 2) frame is the first that connects correlations in both dimensions. The paper
computes each order for the Game of Life and compares against Monte Carlo sampling.[^3]

## Key Takeaways

- **The hierarchy in one sentence.** Mean field (1 x 1) ignores all correlation; the
  (1 x n) theories track correlation in one direction; the (2 x 2) theory is the first
  fully two-dimensional order. The (1 x 2) and (1 x 3) theories are nearly
  indistinguishable.[^4]

- **Mean-field theory on the square lattice.** With no correlations, the density at the
  next generation is a polynomial in the current density, summed over all (3 x 3) blocks,
  and its fixed points are taken as the long-run density. The (1 x 1) local structure theory
  is identical to this mean-field theory.[^5]

- **Life density estimates.** For the Game of Life the long-run density comes out 0.37 for
  mean field, 0.30 for the (1 x 2) and (1 x 3) theories, and 0.036 for the (2 x 2) theory.
  Monte Carlo runs were still decreasing after 512 generations; Schulman and Seiden report
  the measured large-time density as 0.029 +/- 0.009. The (2 x 2) prediction falls within
  that experimental error, while the one-dimensional theories barely improve on mean
  field.[^6]

- **First generation is easy, later generations are hard.** All orders predict the
  first-generation density (about 0.27) correctly, since it is just the fraction of
  (3 x 3) blocks that yield a live cell. As correlations develop, the orders diverge. The
  (2 x 2) theory moves in the right direction (downward) but too fast.[^7]

- **Normalization must be patched.** The approximate Bayesian extension can assign (4 x 4)
  blocks probabilities that sum to more than 1. The paper fixes this by assigning the
  all-zero block whatever is left over; at the (2 x 2) fixed point the correction is small
  (the unadjusted sum is 1.02).[^8]

- **The lattice-geometry question is posed, not answered.** The conclusions list as an open
  problem "How does the geometry of a lattice shape the behavior of cellular automata on
  that lattice?"[^9]

## Entities & Concepts

- [[local-structure-theory](pages/local-structure-theory.md)] - the method this paper extends to two dimensions
- [[game-of-life](pages/game-of-life.md)] - the rule tested in Section 10
- [[cellular-automaton](pages/cellular-automaton.md)] - the object the method approximates

## Relation to Other Wiki Pages

Mean-field theory appears throughout the wiki as the coarse first cut. Wolfram's
master equation for one-dimensional rules is the same idea in one dimension
([[self-organization](pages/self-organization.md)], [[statistical-mechanics-of-cellular-automata](pages/statistical-mechanics-of-cellular-automata.md)]).
Gutowitz and Victor here spell out the hierarchy above it and show that on the square
lattice only the fully two-dimensional order reproduces Life's measured density. The
hierarchy is also the one [[lambda-parameter](pages/lambda-parameter.md)] names, with
Langton's lambda as its simplest level and mean field next.

[^1]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.57-58 [synthesis] - "The local structure theory is a generalization of the mean-field theory for cellular automata. It is based on the assumption that the correlations generated by cellular automaton evolution decay with distance"; given a consistent assignment of probabilities to blocks of fixed finite size, the theory approximates an arbitrary shift-invariant measure

[^2]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.59-60 [synthesis] - "In more than one dimension maximum entropy extension is considerably more delicate"; the variational problem "translates into a system of polynomial equations, whose explicit solution in terms of radicals is in general not possible"; the paper approximates the maximum-entropy extension by a formula "a straightforward analog of the one-dimensional formula"

[^3]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.62-64 [synthesis] - Section 7.1 defines mean field, Section 8 the (1 x n) theory, Section 9 the (2 x 2) theory, and Section 10 compares each to Monte Carlo estimates for the Game of Life

[^4]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.62-63, 66 [synthesis] - the (1 x 2) theory's inverse image of a block is a union of (3 x 4) blocks and only one-dimensional correlation can be expressed in terms of (1 x 2) blocks; the (2 x 2) theory's inverse image is a union of (4 x 4) blocks; "the (1 x 2) and (1 x 3)-theories are hardly distinguishable"

[^5]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] p.62 [synthesis] - "The mean-field theory for cellular automata assumes that no correlation between states of cells is generated by cellular automata evolution"; the density at t + 1 is "a polynomial function of the density at time t" with fixed points as the long-time approximation; "the local structure theory on a (1 x 1)-frame is identical with the mean-field theory"

[^6]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] p.64 [synthesis] - "The large time density is 0.37 for the first order (mean-field) theory, 0.30 for the (1 x 2) and (1 x 3) theories, and 0.036 for the (2 x 2)-theory"; "The Monte Carlo density appears to be still decreasing after 512 generations"; Schulman and Seiden "report the large time density as 0.029 +/- 0.009"; "Its predicted limit density is within experimental error of Schulman and Seiden's empirical estimate"

[^7]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] p.66 [synthesis] - "All orders of theory accurately predict the density at the first generation"; "The density at the first generation is approximately 0.27"; "The (2 x 2)-theory proceeds in the correct direction (downward), but at a much faster rate than the cellular automaton itself"

[^8]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] pp.63-64 [synthesis] - "Equation (8) is used to assign values to all (4 x 4)-blocks save the block composed of all 0's. The sum of these values subtracted from 1 is then assigned to the 0 (4 x 4)-block"; "If we used the fixed-point (2 x 2)-block probabilities ... the sum of these estimates is 1.02"

[^9]: [[gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension](pages/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.md)] p.67 - "How does the geometry of a lattice shape the behavior of cellular automata on that lattice?"
