---
title: Lattice Gas Automata for Reactive Systems
category: Sources
summary: Boon, Dab, Kapral and Lawniczak's review of reactive lattice gas automata - point particles with discrete velocities hopping between cells - showing how linearizing the lattice Boltzmann equations and solving them in Fourier modes yields dispersion relations, Turing-pattern wavelengths, and spurious conserved modes that square lattices introduce and hexagonal lattices avoid
tags: [boon, dab, kapral, lawniczak, lattice-gas, dispersion-relation, fourier, turing-pattern, linearization, spurious-mode]
sources: [boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems]
created: 2026-11-26
updated: 2026-11-26
---

# Lattice Gas Automata for Reactive Systems

**Source:** raw/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.pdf (Boon, J. P., Dab, D., Kapral, R., & Lawniczak, A. (1996). *Physics Reports* 273, 55-147; arXiv:comp-gas/9512001)
**Date ingested:** 2026-11-26
**Type:** paper

> Locators are the preprint's page numbers (p.1 = first page, 85 pages).

## Summary

A lattice gas automaton (LGA) models molecules as point particles that occupy the channels
of a lattice and hop from cell to cell with their channel's velocity. The reactive versions
add chemical reactions on top of this particle-hopping dynamics. The review develops the
passage from these microscopic rules to macroscopic reaction-diffusion behavior: the
lattice Boltzmann equations are linearized and solved in Fourier modes, which exposes
damping factors, dispersion relations, and the conserved and spurious modes of the
automaton.[^1]

## Key Takeaways

- **Linearize and Fourier-transform.** A small perturbation propagates according to a set of
  linear finite-difference equations. Writing each mode as N_i(r;k) = N_i exp(ik dot r) A^k
  turns these into a linear algebraic system whose solvability condition det M = 0 gives the
  damping factors A(k).[^2]

- **A diffusion dispersion relation.** For a four-channel square lattice the persisting
  long-wavelength mode has A(1)(k) = 1 - |k|^2/4 + O(k^4), so its continuous damping rate
  omega(k) = ln A(1)(k) = -|k|^2/4. That is the dispersion relation of the diffusion
  equation with D = 1/4: the long-wavelength modes are diffusive.[^3]

- **Lattice structure appears at fourth order.** The dispersion relation is isotropic to
  order |k|^2, where the lattice's orientational discreteness is invisible; anisotropic terms
  only appear at order |k|^4.[^4]

- **Spurious conserved modes.** The square lattice carries a checkerboard parity invariant,
  the difference of mass on odd and even nodes, which oscillates with period 2 and has no
  real-system counterpart. Such spurious invariants can be amplified to the macroscopic
  level once reactions make the Boltzmann equations nonlinear; rest particles couple the two
  checkerboard sublattices and remove the invariant. Some simulations were run on hexagonal
  lattices to avoid these spurious invariants.[^5]

- **Turing wavelengths.** A Turing bifurcation makes a homogeneous steady state unstable to
  an inhomogeneous pattern whose wavelength is intrinsic, fixed by kinetic parameters and
  diffusion coefficients. The wavenumber at bifurcation is k_c = (det A / D1 D2)^(1/4), with
  the unstable wavevectors read off the dispersion relation sigma(k). Simulations of the
  Selkov model form a hexagonal pattern of spots.[^6]

## Entities & Concepts

- [[lattice-gas-automaton](pages/lattice-gas-automaton.md)] - the reversible particle-hopping automaton this review analyzes

## Relation to Other Wiki Pages

This is the dispersion-relation measure's source: the linearize-to-Fourier-modes procedure
that reads growth rates, a fastest-growing wavelength and wave speeds from eigenvalues. The
automaton it studies is [[lattice-gas-automaton](pages/lattice-gas-automaton.md)], the
reversible particle-hopping class that
[[margolus-neighbourhood](pages/margolus-neighbourhood.md)] notes the literature also calls
lattice gases.

[^1]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.8, 18-19 [synthesis] - molecules as point particles with a channel velocity; "The modeling strategy ... similar to those for random walk model of reacting systems"; the passage via the lattice Boltzmann equation to linearized reaction-diffusion behavior

[^2]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] p.18 [synthesis] - "This set of linear, finite-difference equations is conveniently solved in Fourier space"; mode N_i(r;k) = N_i exp(ik dot r) A^k (Eq. 55); "Non-trivial solutions follow from the condition det M = 0" giving a polynomial for the damping factor A

[^3]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] p.19 [synthesis] - A(1)(k) = 1 - |k|^2/4 + O(k^4); omega(k) = ln A(1)(k) = -|k|^2/4 + O(|k|^4); "Equation (70) is the dispersion relation of the diffusion equation" with D = 1/4; "the long wavelength persisting modes in the LGA are diffusive"

[^4]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] p.19 - "an isotropic dispersion relation is obtained to order O(|k|^2) where the orientational discreteness of the lattice is not visible. However, anisotropic terms appear at order O(|k|^4)"

[^5]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.20-22 [synthesis] - the checkerboard parity invariant is "the difference of mass on odd and even nodes", oscillating with period 2; invariants "which ... do not have a counterpart in real systems are called spurious invariants"; the 2-equi-rotation scheme "yields up to seven spurious invariants"; rest particles couple the sublattices; "Some of the simulations ... were carried out on hexagonal lattices to avoid such spurious invariants"

[^6]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.59-60 [synthesis] - "The wavelengh of the Turing pattern is an intrinsic property of the system"; wavenumber at bifurcation k_c = (det A / D1 D2)^(1/4); "The unstable wavevectors are determined from the dispersion relation sigma(k)"; "The final state is a hexagonal pattern of spots"
