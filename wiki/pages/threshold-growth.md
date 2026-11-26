---
title: Threshold Growth
category: Concepts
summary: The two-state growth rule where an empty cell joins once at least θ of its neighbors are occupied and occupied cells stay - the one family whose growth from finite seeds is fully understood; it fills the plane when θ is below about half the neighborhood, and its asymptotic shape is a convex polygon set by how fast flat edges advance in each direction
tags: [concept, growth, asymptotic-shape, threshold, solidification, nucleation, half-space]
sources: [gravner-griffeath-1998-cellular-automaton-growth-on-z2]
created: 2026-11-26
updated: 2026-11-26
---

# Threshold Growth

## Description

**The rule.** Fix a symmetric neighborhood N of the origin on the square lattice and a
threshold θ. At each step an empty site becomes occupied if at least θ of its neighbors
are occupied, and occupied sites never empty. The rule is monotone (more occupied sites
never mean fewer later) and a solidification rule, so the final occupied set A∞ is
well defined.[^1]

**Filling the plane.** Threshold growth is *supercritical* if some finite seed fills the
whole plane, *subcritical* if some set with finite complement fails to fill it, and
*critical* otherwise. For symmetric N the classification is exact. Count the cell itself
in N, and let ι(N) be the most sites of N lying on one line through the origin. Then the rule is supercritical exactly
when θ ≤ (|N| - ι(N))/2 and subcritical exactly when θ > (|N| - 1)/2. For the range-ρ box
the cutoffs are 2ρ² + ρ and 2ρ² + 2ρ. In words, a large ball fills the plane as long as
the threshold is "appreciably less than half the size of the neighbor set".[^2]

**Shape theorem.** For box neighborhoods, any finite seed that fills the plane spreads
linearly in time, and the occupied set scaled by time converges to a shape L that does
not depend on the seed, is convex, and is a polygon.[^3] Bohman proved that for box
neighborhoods any seed that grows without bound fills the plane.[^4] Any monotone rule on
a box neighborhood whose survival threshold is at most its birth threshold θ₀ has the
same shape as threshold growth with θ₀.[^5]

**Flat edges set the shape.** The general proof follows how half-planes advance. A
growing droplet becomes locally flat, so its advance in each direction is the advance of
a half-plane with that outward normal u. One step moves that half-plane forward by its
*speed* w(u). The shape is the polar transform of the region K that extends 1/w(u) in
each direction u, and its size is set by the speed of one of its polygon sides.[^6]

**The basic example.** With the range-1 box (the eight Moore neighbors) and θ = 3, the
highest supercritical threshold there:[^7]
- horizontal and vertical half-planes advance at speed 1, and a half-plane of slope 2
  only at 1/√5;
- K is a nonconvex 16-gon, and its polar is an octagon with vertices (±1/2, 0),
  (0, ±1/2) and (±1/3, ±1/3);
- sides move like half-planes, while corners advance with period 2 (horizontal and
  vertical) and 3 (diagonal).

**Range 2.** The range-2 box has ten supercritical thresholds, θ = 1 to 10. Their shapes
have 4, 8, 8, 12, 8, 12, 4, 4, 8 and 8 sides, and θ = 7 and θ = 8 give the same shape.[^8]
As range and threshold grow with θ/ρ² → λ in [0, 2], the shapes converge to a convex
shape with piecewise smooth boundary, and a moderate range can give a polygon within 2% of
a circle.[^9]

**Small seeds.** When θ ≤ ρ², any θ cells inside a ρ × ρ box fill that box in one step
and keep growing. The smallest case where a growing seed needs more than θ cells is
ρ = 2, θ = 10, where it needs 11.[^10]

**Random starts.** On the Moore neighborhood, with each site occupied independently at
any density p > 0, threshold growth fills the plane almost surely exactly when θ ≤ 4.
With sparse seeding the time T until the origin is occupied shows the two regimes. For
θ ≤ 3 it is of order p^-θ, while at the critical θ = 4 it is exponential in 1/p, a long
metastable wait.[^11]

**Bounds on other rules.** Because threshold growth is monotone, it bounds rules that
grow no faster. [[life-without-death](pages/life-without-death.md)] started from a seed
stays inside threshold-3 growth from the same seed. No [[game-of-life](pages/game-of-life.md)]
pattern can advance horizontally or vertically into empty space faster than 1/2.[^12]

## Appearances in Sources

- [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] - the survey's solvable case and its comparisons with Life and Life without Death

## Related Concepts

- [[life-without-death](pages/life-without-death.md)] - exactly-3 solidification, bounded by threshold-3 growth
- [[spaceship](pages/spaceship.md)] - the orthogonal speed limit of 1/2
- [[fertile-and-mortal-rules](pages/fertile-and-mortal-rules.md)] - Eppstein's yes/no version of the growth question for Life-like rules

[^1]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.5, 9 [synthesis] - (2.1) TA = A ∪ {x : |N^x ∩ A| ≥ θ}; solidification and monotonicity (1.3); A∞ = lim A_n exists
[^2]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.9 - (2.2) "supercritical iff θ ≤ ½(|N| - ι(N)), subcritical iff θ > ½(|N| - 1)"; "In the range ρ box case, these cutoffs are 2ρ² + ρ and 2ρ² + 2ρ"; "a sufficiently large lattice ball fills Z² as long as the threshold is appreciably less than half the size of the neighbor set"
[^3]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.6 [synthesis] - Theorem 1: occupied set spreads linearly; t⁻¹A_t attains a limiting shape L, independent of the seed, convex, a polygon
[^4]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.13 - Theorem 2 [Boh]: "Threshold Growth with neighborhood B_ρ is omnivorous for any (supercritical) θ"
[^5]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.13 [synthesis] - Theorem 1 extends to monotone growth on B_ρ with survival and birth thresholds θ₁ ≤ θ₀, with the shape of threshold growth at θ₀
[^6]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.10-11 [synthesis] - "any expanding droplet should become locally flat as it grows"; T(H_u⁻) = H_u⁻ + w(u)u; K = ∪_u [0, 1/w(u)]u; L = K* (2.4); "the size is then determined by a half-space velocity corresponding to one of the polygonal sides"
[^7]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.9-10 [synthesis] - Basic Example N = B₁, θ = 3, "the Moore neighborhood rule with highest supercritical threshold"; octagon vertices; sides advance like half-spaces, corners with period 2 and 3 (Fig. 1b); K a nonconvex 16-gon; speeds 1 and 1/√5
[^8]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.11 - "there are 10 supercritical polygonal limit shapes for N = B₂ ... the number of sides varies irregularly: 4, 8, 8, 12, 8, 12, 4, 4, 8, 8. Curiously, the limits L are identical for θ = 7 and θ = 8"
[^9]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.11-12, 36 [synthesis] - as ρ, θ → ∞ with θ/ρ² → λ ∈ [0, 2], L converges to a convex shape with piecewise smooth boundary; moderate range "can achieve a polygonal asymptotic shape which approximates a circle within 2%"
[^10]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.14-15 [synthesis] - "if θ ≤ ρ², then any size θ subset of a ρ × ρ box fills that box in one update"; "The smallest example with γ > θ is range 2, threshold 10"; the 11-site configuration of Fig. 3 nucleates, "showing that γ = 11 in this case"
[^11]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.47 [synthesis] - Problem 21 ("not difficult to solve (see [GG2])"): for any p > 0, almost surely A∞ = Z² iff θ ≤ 4; Theorem 5: for θ ≤ 3, Tp^θ converges in distribution; for θ = 4, P(p ln T ∈ [c₁, c₂]) → 1, "a prolonged time of metastability"
[^12]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.30, 44 [synthesis] - LwoD and threshold 3 growth from the same seed: "it is easy to check recursively that" LwoD stays inside it; "by comparison with Threshold 3 Growth, no Life configuration can advance on an empty background in the horizontal or vertical direction at speed greater than ½"
