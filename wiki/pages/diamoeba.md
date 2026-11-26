---
title: Diamoeba (B35678/S5678)
category: Rules
summary: Dean Hickerson's Life-like rule B35678/S5678 - square seeds with odd sides grow into diamonds and then collapse to nothing on an exactly computable schedule, while slightly lopsided seeds grow chaotically for millions of steps with edges ruled by one-dimensional automata ("cilia"); back-to-back c/7 spaceships fill the plane
tags: [rule, life-like, diamoeba, b35678-s5678, growth, cilia, spacefiller]
sources: [gravner-griffeath-1998-cellular-automaton-growth-on-z2, eppstein-2010-growth-and-decay-in-life-like-ca, eppstein-2002-searching-for-spaceships]
created: 2026-11-26
updated: 2026-11-26
---

# Diamoeba (B35678/S5678)

## Description

**The rule.** Diamoeba is the [[life-like-cellular-automaton](pages/life-like-cellular-automaton.md)]
B35678/S5678, found by Dean Hickerson. A live cell with all eight neighbors alive
survives, so cells can only die at the edge of the occupied region (an "interfacial"
rule). Its name comes from the diamond shapes it grows and the amoeba-like way their edges
move.[^1]

**Collapsing squares.** Small random seeds usually die out.[^2]
- A square with an even side grows into a diamond twice its size and then settles into a
  period-2 cycle.
- A square with odd side 2n + 1 also grows toward a diamond, then withers away completely.
  For the first n steps it is a 12-gon between the square and the diamond, from n to 2n a
  shrinking 12-gon, and after that mostly 16-gons passing through a cycle of six
  octagons.
- Hickerson found the exact lifetime: 12n - 8 - 4n₁ + 2n₁₁ + (n mod 2), where n₁ is the
  number of 1s in n's binary form and n₁₁ the number of adjacent 11 pairs. A 301 × 301
  square (n = 150) dies at 1,778.
- Other large symmetric seeds, such as lattice balls, are drawn into the same collapse.

**Chaotic growth.** Slightly lopsided seeds behave very differently. Gravner and
Griffeath ran 2 × N rectangles with one corner cell removed.[^3]
- For N ≤ 64 almost all die by 10,000 steps. N = 34 and 43 settle as period-2 blinkers.
- N = 54 makes a rough diamond, then grows chaotically and stops near step 52,150 at
  about 67,500 cells. Its edges then run independently: one becomes period 4,088 at step
  952,824, another period 167,409,998 at step 731,625,667, and the longest stays aperiodic
  for more than 200 billion steps.
- N = 59 stops for a while near step 940,000 at about 41.9 million cells. N = 63 settles
  by step 14,276 in an 86 × 86 box, with edge periods 1,478, 1,246, 2,936 and 4,628 and an
  overall period of 17,572,432,696.
- Above about N = 65 there seems to be a nucleation transition: most such seeds grow to a
  very large size.

**Cilia.** The edges of a Diamoeba carry moving "cilia". Hickerson identified six cilia
patterns, each modeled exactly by a one-dimensional cellular automaton with boundary
conditions, often the linear XOR rule. Feeding an edge to a 1D simulator predicts when its
cilia will break down and start a new growth spurt. He suggests growth and stasis
alternate as the 1D rules compete along the boundary.[^4]

**Spaceships and spacefilling.** Diamoeba has a c/7 spaceship, and two back-to-back
copies of it form a pattern that fills space.[^5] In Eppstein's terms it is fertile and
mortal ([[fertile-and-mortal-rules](pages/fertile-and-mortal-rules.md)]).[^6]

## Appearances in Sources

- [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] - collapsing squares, chaotic growth from rectangles, cilia
- [[eppstein-2002-searching-for-spaceships](pages/eppstein-2002-searching-for-spaceships.md)] - the c/7 spaceship and its space-filling pairs
- [[eppstein-2010-growth-and-decay-in-life-like-ca](pages/eppstein-2010-growth-and-decay-in-life-like-ca.md)] - fertile and mortal; the spacefiller in the tour

## Related Concepts

- [[threshold-growth](pages/threshold-growth.md)] - the monotone growth theory Diamoeba escapes
- [[life-without-death](pages/life-without-death.md)] - the survey's other wild growth rule
- [[row-by-row-search](pages/row-by-row-search.md)] - the search that found the c/7 ship

[^1]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.5, 38 [synthesis] - "an incredibly wild totalistic CA discovered by Dean Hickerson, and called the Diamoeba for reasons that will become clear shortly"; birth {3,5,6,7,8}, survival {5,6,7,8}; "this rule is interfacial", defined as σ(|N| - 1) = 1 "so that 0's can only arise by interaction at the edge of the growth cluster"
[^2]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.38-39 [synthesis] - small random seeds typically die; even-side boxes "grow to diamonds of twice the size, but then lock into a period 2 orbit"; odd-side collapse through 12-gons and 16-gons; τ_n = 12n - 8 - 4n₁ + 2n₁₁ + (n mod 2), τ₁₅₀ = 1778; lattice r-balls "are drawn toward this collapsing attractor"
[^3]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.39-41 [synthesis] - seeds of size 2N - 1; N = 34, 43 period 2; N = 54 stops near 52,150 at about 67,500 cells, edge periods 4,088 and 167,409,998, southwest edge "aperiodic for more than 200 billion updates"; N = 59 about 41,900,000 cells; N = 63 period 17,572,432,696; "a kind of nucleation transition" above about 65
[^4]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] pp.40-41 [synthesis] - "virtual cilia which run along Diamoeba's boundary"; Hickerson "has actually identified 6 different patterns of cilia ... modeled exactly by one-dimensional CA rules with boundary conditions. For instance the linear XOR rule arises frequently"; 1D simulation predicts breakdown; "He speculates that alternating cycles of growth and stasis arise as the different 1D CA rules compete"
[^5]: [[eppstein-2002-searching-for-spaceships](pages/eppstein-2002-searching-for-spaceships.md)] p.1 [synthesis] - a c/7 Diamoeba spaceship; "two back-to-back copies of these spaceships form a pattern that fills space"
[^6]: [[eppstein-2010-growth-and-decay-in-life-like-ca](pages/eppstein-2010-growth-and-decay-in-life-like-ca.md)] pp.14-22 [synthesis] - Fig. 8 map; Diamoeba among the fertile and mortal rules in the tour, with its spacefiller
