---
title: "Gravner & Griffeath (1998), Cellular Automaton Growth on Z²"
category: Sources
summary: Gravner and Griffeath's survey of how two-state cellular automata grow from finite seeds - threshold growth, whose asymptotic shape is set by the speeds of flat edges and whose ability to fill the plane depends on the threshold against half the neighborhood; then rules that break that theory, including Life without Death, Hickerson's Diamoeba, Wolfram's Crystal and Conway's Life
tags: [source, paper, gravner, griffeath, growth, asymptotic-shape, threshold-growth, life-without-death, diamoeba, life, nucleation]
sources: [gravner-griffeath-1998-cellular-automaton-growth-on-z2]
created: 2026-11-26
updated: 2026-11-26
---

# Gravner & Griffeath (1998), Cellular Automaton Growth on Z²

**Source:** raw/gravner-griffeath-1998-cellular-automaton-growth-on-z2.pdf (Gravner, J., & Griffeath, D., "Cellular automaton growth on Z²: Theorems, examples, and problems", *Advances in Applied Mathematics* 21 (1998), 241-304, https://doi.org/10.1006/aama.1998.0599; the file is the authors' "definitive version, April 1998" preprint, and page numbers below are its printed pages 1-58)
**Date ingested:** 2026-11-26
**Type:** paper (survey)

## Summary

The survey asks what shape a two-state cellular automaton takes as it grows from a finite
seed on the square lattice. A rule has an asymptotic shape L when the occupied set,
scaled down by time, converges to L. Rules where cells can die get a refinement that also
tracks the density of occupied cells inside the shape.[^1] The most tractable case is
[[threshold-growth](pages/threshold-growth.md)]: an empty site joins once at least θ of its
neighbors are occupied, and occupied sites stay. There the theory is complete. Whether a
rule can fill the plane depends on θ against about half the neighborhood, and the shape is
always a convex polygon fixed by how fast flat edges advance in each direction.[^2]

The rest of the paper shows each part of that theorem failing for rules without
monotonicity.[^3] Exactly-1 solidification grows a lace with fractal boundaries and limit
shapes that exist only along subsequences of times. In Biased Voter automata a crystal can
have a density that jumps at a boundary. 2 OR 5 solidification gives different shapes from
different seeds, and 3 OR 7 grows sublinearly from some seeds.[^4]
[[life-without-death](pages/life-without-death.md)] grows by porous "lava" and fast
ladders, and can emulate logic circuits.[^5] Wolfram's Crystal grows nearly round, and
[[diamoeba](pages/diamoeba.md)] grows and collapses in ways no one can yet predict.[^6]

Conway's [[game-of-life](pages/game-of-life.md)] gets its own case study: universality,
breeders and spacefillers, methuselahs, and whether Life is sub- or supercritical. The
authors judge it "remarkably close to critical".[^7] A closing section turns to random
growth, where subadditivity is the only general tool for proving a shape exists.[^8]

## Key Takeaways

- A growing blob flattens locally. Each flat edge advances at a speed w(u) that depends
  on its direction, and the shape follows from those speeds by a polar transform. In the
  range-1 box with θ = 3, axis-parallel edges move at speed 1 and slope-2 edges at 1/√5,
  and the shape is an octagon.[^2]
- Threshold growth on a symmetric neighborhood N fills the plane from some finite seed
  exactly when θ ≤ (|N| - ι(N))/2, where N counts the cell itself and ι(N) is the most
  sites of N on one line through the origin.[^9]
- Any monotone rule on a box neighborhood with birth threshold at least its survival
  threshold has the same shape as threshold growth with that birth threshold.[^10]
- By comparison with threshold-3 growth, no Life pattern advances into empty space
  horizontally or vertically faster than 1/2.[^11]
- Life without Death's ladders move at speed 1/3 and its shoots at 2/3. For any finite
  seed, 28 added cells can make it grow forever or freeze.[^5]
- Diamoeba squares with odd side 2n + 1 die after exactly 12n - 8 - 4n₁ + 2n₁₁ +
  (n mod 2) updates, by Hickerson's analysis.[^6]

## Entities & Concepts

- [[threshold-growth](pages/threshold-growth.md)] - the solvable case: criticality, half-space speeds, polygonal shapes
- [[life-without-death](pages/life-without-death.md)] - lava, ladders, shoots, circuits
- [[diamoeba](pages/diamoeba.md)] - Hickerson's collapsing and chaotic growth
- [[game-of-life](pages/game-of-life.md)] - speed bound, near-criticality
- [[spaceship](pages/spaceship.md)] - the orthogonal speed limit via threshold growth
- [[still-life-density](pages/still-life-density.md)] - Max and Elkies's density-1/2 theorem
- [[methuselah](pages/methuselah.md)] - the R-pentomino as the first example
- [[larger-than-life](pages/larger-than-life.md)] - Evans's near-critical family
- [[breeder](pages/breeder.md)] - Gosper's breeder as the first seed with a two-dimensional shape

## Relation to Other Wiki Pages

The survey's growth questions sit beside Eppstein's
[[fertile-and-mortal-rules](pages/fertile-and-mortal-rules.md)]: both ask whether a finite
seed escapes every box. Gravner and Griffeath add the shape of the escape and the speeds
of its edges. Its Life material matches the wiki's
[[still-life-density](pages/still-life-density.md)] (Elkies's bound of 1/2) and
[[methuselah](pages/methuselah.md)] (the R-pentomino settles in generation 1,103).[^12]

[^1]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.5, 19 [synthesis] - growth model and asymptotic shape defined by Hausdorff convergence of t⁻¹A_t (1.4); a density-profile refinement (3.3) for rules where occupied sites can become empty
[^2]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.6, 9-11 [synthesis] - Theorem 1 (linear spread, limit shape independent of seed, convex, polygon); Basic Example N = B₁, θ = 3 gives the octagon; "any expanding droplet should become locally flat as it grows"; horizontal and vertical half-spaces "advance with speed 1, a half-space with slope 2 only advances at speed 1/√5"; L = K* (2.4)
[^3]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.6 - "in CA growth models which are nonmonotone, any and all of (i) - (v) above may fail"
[^4]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.17-24, 34-35 [synthesis] - Biased Voter star with density 1 inside, 1/2 in the striped box; Exactly 1 limits along subsequences t_k = a2^k with fractal edges; 3 OR 7 grows sublinearly (Hickerson); 2 OR 5 shapes depend on the seed
[^5]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.26-31 [synthesis] - lava, ladders "advance at speed 1/3", shoots "have speed 2/3"; Theorem 3 (28-cell configurations); emulation of logical circuits and P-completeness [GM]
[^6]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.36-41 [synthesis] - Wolfram's Crystal eccentricity table (about 1.04 at time 10,000); Diamoeba rule, collapse of odd squares, τ_n = 12n - 8 - 4n₁ + 2n₁₁ + (n mod 2), chaotic growth from 2 × N rectangles
[^7]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.41-46 [synthesis] - universality and pattern synthesis, breeders and spacefillers, nucleation; "the Game of Life is remarkably close to critical, by any reasonable definition"
[^8]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.46-53 [synthesis] - random seeding and randomly perturbed dynamics; "subadditivity is apparently the only general tool for proving convergence of a random sequence of sets"
[^9]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.9 [synthesis] - (2.2): supercritical iff θ ≤ ½(|N| - ι(N)), subcritical iff θ > ½(|N| - 1), with ι(N) = max{|N ∩ ℓ| : ℓ a line through 0}
[^10]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.13 [synthesis] - Theorem 1 extends "to any monotone growth model on B_ρ parameterized by survival and birth thresholds θ₁ ≤ θ₀, with L = L_{ρ,θ₀}"
[^11]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.44 - "by comparison with Threshold 3 Growth, no Life configuration can advance on an empty background in the horizontal or vertical direction at speed greater than ½"
[^12]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.44-45 [synthesis] - Elkies: ½ "is the maximum possible density for a still life"; the R-pentomino "stabilizes in generation 1103 after producing 6 gliders"
