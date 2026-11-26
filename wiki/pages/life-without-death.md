---
title: Life without Death
category: Rules
summary: Conway's Life with no deaths - a dead cell with exactly three live neighbors is born and live cells stay forever; it grows by porous "lava" and by ladders moving at speed 1/3, with parasitic shoots at 2/3, and its ladders can turn and block each other well enough to emulate any logic circuit
tags: [rule, life-like, life-without-death, solidification, growth, ladder, p-complete]
sources: [gravner-griffeath-1998-cellular-automaton-growth-on-z2, eppstein-2010-growth-and-decay-in-life-like-ca]
created: 2026-11-26
updated: 2026-11-26
---

# Life without Death

## Description

**The rule.** Life without Death (LwoD) is [[game-of-life](pages/game-of-life.md)] with
the live-to-dead transitions removed. A dead cell is born with exactly three live
neighbors, as in Life, and a live cell stays live forever. Gravner and Griffeath call it
the Exactly 3 solidification rule, and named it LwoD. Its earliest appearance in print
seems to be in Toffoli and Margolus (1987, pp.6-7; cited via Gravner and Griffeath, not
read).[^1]

**From round seeds.** Lattice balls up to "radius" 10 freeze. From radius 11, many balls
grow into spreading crystals that look like the Zia sun symbol, with arms along the
axes.[^2]

**Three kinds of growth.**[^3]
- **Lava** is a porous, dendritic phase that spreads slowly and unpredictably.
- **Ladders** are horizontal and vertical strips of a single design. They emerge from the
  lava seemingly at random and advance at speed 1/3, weaving back and forth with period
  12 and four spatial phases at the tip, so they outrun the lava.
- **Parasitic shoots** form where ladders hit the sides of other ladders. They live only on
  the edges of ladders or other shoots and move at speed 2/3. When one reaches a ladder's
  tip it sets off a lava eruption, whose kind depends on the phase of the collision.

**Grow or freeze.** Gravner and Griffeath know two ways to settle whether a seed grows
forever. A fixed core with finitely many ladders running away and no active shoots grows
forever, into a cross of arms reaching 1/3 along each axis. If lava stops every ladder and
shoot and then stops itself, the pattern freezes. Ladders can also meet cleanly: at right
angles to form a corner, head on to form a border, or side-on so one blocks the other.[^4]

**Sensitivity to seeds.** For any finite seed there are two 28-cell additions, one that
makes the pattern grow forever and one that freezes it. The proof places side and corner
seeds far out so that their ladders close a frame before growth from the seed can reach
it. In one design the frame shuts everything in; in the other, ladders also leave the
frame and run off forever. LwoD started from a seed stays inside
[[threshold-growth](pages/threshold-growth.md)] with θ = 3 from the same seed, which gives
the frame time to close.[^5]

**Circuits.** Griffeath and Moore showed LwoD can emulate any logic circuit, which makes
it P-complete (cited via Gravner and Griffeath, not read). Ladders encode signals: an
input ladder present or absent is true or false, a 4-cell configuration turns a ladder
right, and one ladder can block another. So deciding whether a seed grows forever is at
least as hard as predicting a Boolean circuit.[^6] Eppstein cites the same result, and
places LwoD among the rules that are fertile (some pattern escapes every box) but immortal
([[fertile-and-mortal-rules](pages/fertile-and-mortal-rules.md)]).[^7]

**Relatives.** Four rules with the same births but deaths at certain counts still have
ladders of a similar build: death at 8, at 7, at 7 or 8, and at 1 or 3.[^8]

## Appearances in Sources

- [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] - lava, ladders and shoots; the 28-cell theorem; circuits
- [[eppstein-2010-growth-and-decay-in-life-like-ca](pages/eppstein-2010-growth-and-decay-in-life-like-ca.md)] - P-completeness by ladders; fertile but immortal

## Related Concepts

- [[game-of-life](pages/game-of-life.md)] - the same birth rule, with deaths
- [[threshold-growth](pages/threshold-growth.md)] - the monotone rule that bounds LwoD's growth
- [[fertile-and-mortal-rules](pages/fertile-and-mortal-rules.md)] - fertility without spaceships, through ladders
- [[metacell](pages/metacell.md)] - LwoD is one of the rules with a unit cell

[^1]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.26 - "this is Conway's Game of Life with no 1 → 0 transitions, so upon discovering its exotic properties a few years ago we named it Life without Death"; "The earliest reference to LwoD in the literature would appear to be [TM, pp.6-7]"
[^2]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.26 - "Starting from most small seeds, e.g., from all lattice balls of 'radius' up to 10, LwoD fixates. However, beginning with 'radius' 11 ... many such lattice balls produce spreading crystals reminiscent of the ancient Zia design"
[^3]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.27 [synthesis] - lava; ladders "advance at speed 1/3 by a back and forth weaving motion of period 12 with 4 spatial phases at the tip"; shoots "can only evolve on the edges of ladders or other shoots", "Shoots have speed 2/3"; eruptions at the tips
[^4]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.27-28 [synthesis] - two resolvable scenarios; cruciform shape {|x₁| ≤ 1/3, x₂ = 0} ∪ {x₁ = 0, |x₂| ≤ 1/3}; ladders forming a clean corner, a clean final border, or blocked at right angles
[^5]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.28-30 [synthesis] - Theorem 3: configurations D₁ and D₂ of 28 cells; side and corner seeds; closed frame; comparison with Threshold 3 Growth started from the same seed
[^6]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.31 [synthesis] - "it is shown in [GM] that this rule can emulate any logical circuit ... P-completeness"; Fig. 11 right turn after collision with a 4-cell configuration; "growth model prediction is at least as hard as Boolean circuit prediction"
[^7]: [[eppstein-2010-growth-and-decay-in-life-like-ca](pages/eppstein-2010-growth-and-decay-in-life-like-ca.md)] pp.14-25 [synthesis] - Fig. 8 map of fertile, infertile, mortal and immortal rules; Life Without Death ladders "can be arranged to simulate any Boolean circuit, showing that it is P-complete"
[^8]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.31 - "Four totalistic alternatives we know have the same birth rule, but preclude survival for certain population counts: (a) 8, (b) 7, (c) 7 or 8, and (d) 1 or 3"
