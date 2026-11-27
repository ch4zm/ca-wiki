---
title: Lattice gas automaton
category: Concepts
summary: A reversible cellular automaton whose point particles carry discrete velocities and hop between lattice cells, colliding and randomizing velocity by local rules; linearizing its Boltzmann equations and solving them in Fourier modes gives a diffusion dispersion relation and Turing-pattern wavelengths, with square lattices introducing spurious conserved modes that hexagonal lattices avoid
tags: [concept, lattice-gas, reversible, particle, velocity, dispersion-relation, turing-pattern, fluid]
sources: [boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems]
created: 2026-11-26
updated: 2026-11-26
---

# Lattice gas automaton

## Description

**What it is.** A lattice gas automaton (LGA) models matter as point particles that occupy
the channels of a lattice and hop from cell to cell with their channel's velocity. A
collision or velocity-randomization rule then scrambles the incoming velocities at each
node, conserving mass. The result is a reversible, deterministic cellular automaton; adding
chemical reactions turns it into a reactive LGA for reaction-diffusion systems.[^1]

**Dispersion relation.** Linearizing the automaton's lattice Boltzmann equations and
writing each mode as N_i(r;k) = N_i exp(ik dot r) A^k turns the dynamics into a linear
algebraic system whose damping factors A(k) come from det M = 0. For a four-channel square
lattice the persisting long-wavelength mode has A(1)(k) = 1 - |k|^2/4 + O(k^4), so its
continuous damping rate is omega(k) = ln A(1)(k) = -|k|^2/4: the dispersion relation of the
diffusion equation with D = 1/4.[^2]

**Lattice structure at fourth order.** The dispersion relation is isotropic to order |k|^2,
where the lattice's orientational discreteness is invisible; anisotropic terms appear only
at order |k|^4, where the fine structure of the lattice shows through.[^3]

**Spurious modes.** Square lattices carry a checkerboard parity invariant, the difference of
mass on odd and even nodes, which oscillates with period 2 and has no real-system
counterpart. Reactions can amplify such spurious modes to the macroscopic level. Rest
particles couple the two sublattices and remove the invariant; some simulations were run on
hexagonal lattices to avoid spurious invariants altogether.[^4]

**Turing patterns.** A Turing bifurcation destabilizes a homogeneous steady state into an
inhomogeneous pattern with an intrinsic wavelength set by kinetic parameters and diffusion
coefficients. The wavenumber at bifurcation is k_c = (det A / D1 D2)^(1/4), with the
unstable wavevectors read off the dispersion relation sigma(k). Reactive LGA simulations of
the Selkov model form a hexagonal pattern of spots.[^5]

## Appearances in Sources

- [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] - the review that develops the linearization, dispersion relation and Turing-pattern analysis

## Related Concepts

- [[margolus-neighbourhood](pages/margolus-neighbourhood.md)] - the block-partition scheme whose generalized form is also called a lattice gas
- [[reversible-cellular-automaton](pages/reversible-cellular-automaton.md)] - the reversibility LGA shares
- [[cellular-automaton](pages/cellular-automaton.md)] - the general notion

[^1]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.8, 18-19 [synthesis] - molecules as point particles with a channel velocity; propagation along lattice links plus a collision/velocity-randomization rule; the lattice Boltzmann equation follows the deterministic evolution of an ensemble

[^2]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.18-19 [synthesis] - mode N_i(r;k) = N_i exp(ik dot r) A^k (Eq. 55); "Non-trivial solutions follow from the condition det M = 0"; A(1)(k) = 1 - |k|^2/4 + O(k^4); omega(k) = ln A(1)(k) = -|k|^2/4 + O(|k|^4); "the dispersion relation of the diffusion equation" with D = 1/4

[^3]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] p.19 - "an isotropic dispersion relation is obtained to order O(|k|^2) where the orientational discreteness of the lattice is not visible. However, anisotropic terms appear at order O(|k|^4)"

[^4]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.20-22 [synthesis] - the checkerboard parity invariant is "the difference of mass on odd and even nodes", oscillating with period 2; spurious invariants "do not have a counterpart in real systems"; rest particles couple the sublattices; "Some of the simulations ... were carried out on hexagonal lattices to avoid such spurious invariants"

[^5]: [[boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems](pages/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.md)] pp.59-60 [synthesis] - "The wavelengh of the Turing pattern is an intrinsic property of the system"; wavenumber at bifurcation k_c = (det A / D1 D2)^(1/4); "The unstable wavevectors are determined from the dispersion relation sigma(k)"; "The final state is a hexagonal pattern of spots"
