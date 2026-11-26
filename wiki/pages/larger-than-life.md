---
title: Larger than Life
category: Rules
summary: David Griffeath's early-1990s proposal, defined and studied by Kellie Evans in her 1996 thesis: a family of range-r outer-totalistic rules in which a cell is born or survives when its neighbour count falls in a single interval; at large range an LtL rule acts like a pair of density thresholds and can be rescaled to any range, converging as range grows to a continuum limit, RealLife; hollow "bugs" in Bosco's Rule, slow circular "solid ships"; run by Golly's Larger than Life algorithm, generalized by HROT
tags: [rule-family, larger-than-life, ltl, higher-range, outer-totalistic, bugs, golly, mcell]
sources: [raw/lifewiki-larger-than-life.md, raw/lifewiki-higher-range-outer-totalistic-rule.md, raw/lifewiki-rulestring.md, raw/lifewiki-catagolue.md, raw/lifewiki-apgsearch.md, raw/lifewiki-unit-cell.md, raw/lifewiki-hexagonal-neighbourhood.md, gravner-griffeath-1998-cellular-automaton-growth-on-z2]
created: 2026-09-25
updated: 2026-11-26
---

# Larger than Life

## Description

*Larger than Life* (LtL) is a family of rules proposed by David Griffeath in the early
1990s, to test whether Life sits near a critical point as neighbourhood range grows.[^13]
Kellie Michele Evans defined and studied it in her 1996 thesis. Gravner and Griffeath describe it as a
whole parameterized family close to critical, with glider-like bugs, breeders and
replicators.[^15] Each cell looks at an extended neighbourhood of range r, and counts its live
cells.[^1] What sets the family apart is the shape of the rule: a dead cell is born if
the count lies in **one interval** [bmin, bmax], and a live cell survives if it lies in
**one interval** [smin, smax].[^2] Rules that allow any list of counts, not just one
interval, are the broader
[[higher-range-outer-totalistic-rule](pages/higher-range-outer-totalistic-rule.md)]
family (HROT).

**Life is the smallest case.** At range 1 on the Moore neighbourhood, birth on [3, 3] and
survival on [2, 3] is [[game-of-life](pages/game-of-life.md)]; R1,C2,S2-3,B3 is the default
rule of Golly's Larger than Life algorithm.[^3] Life's survival set {2, 3} happens to be an
interval. So Life is Larger than Life at its smallest scale (own reasoning).

**Intervals as densities.** At large range a cell sees hundreds of neighbours, and an
interval of counts says what *fraction* of the neighbourhood must be alive. Evans's
range-conversion rule makes this concrete: to move a rule to another range or
neighbourhood, multiply all four limits by the ratio of neighbourhood sizes and round.[^4]
For example, range 2 to range 7 on the Moore neighbourhood multiplies by 225/25 = 9,
turning S5..9, B7..9 into S45..81, B63..81.[^4] The recipe is built to keep the
fraction of the neighbourhood each limit stands for, so at large range an LtL rule reads
as a statement about local density (own reasoning). David Griffeath's rule Majority,
R4,C2,S40-80,B41-81, is the plainest example.[^5] A range-4 Moore neighbourhood has 80
cells around the centre, so survival needs at least half of them alive and birth needs
more than half: a majority vote (own reasoning from the rule's numbers).

**The continuum limit.** LtL structures at longer range look like rescaled, higher-resolution
versions of those at shorter range. Evans conjectured that they converge, and Marcus Pivato
proved it: as range grows, LtL rules converge to a rule on the continuous plane, which he
called *RealLife*, and their still lifes, oscillators and bugs converge to RealLife
still lifes, oscillators and bugs.[^14] In that form the four limits are fractions of
the neighbourhood; Life is survival on [1/3, 4/9] and birth at exactly 1/3.[^14] Evans's
"winged" bugs at ranges 50, 100 and 200, with parameters such as
(50, 2361, 3120, 2613, 3974), are the most complex bug shapes seen in LtL.[^13]

**Notations.** There are several, differing mainly in whether the middle cell counts.[^6]
- **HROT form** (current): Rr,Cc,Ssurvival,Bbirth,Nn, with dashes for runs.
- **MCell form** (Mirek Wójtowicz): Rr,Cc,Mm,Ssmin..smax,Bbmin..bmax,Nn. M1 means the
  middle cell counts toward its own total.
- **Evans's form**: r,bmin,bmax,smin,smax, with the middle cell counted. Life is 1,3,3,3,4:
  a live cell with 2 or 3 live neighbours sees 3 or 4 counting itself.
- **Catagolue/apgsearch form**: letters t ("to") mark intervals, with an optional state
  count.

The middle-cell convention shifts survival limits by one. Bosco's Rule is R5,C2,S33-57,B34-45
in HROT form and R5,C0,M1,S34..58,B34..45,NM in the MCell form Catagolue lists. Only the
survival interval moves (own reasoning from the two strings).[^7]

**States.** With more than two states (Cc, c > 2), cells that fail to survive decay
through the extra states, as in a [[generations-rule](pages/generations-rule.md)]; decaying
cells do not count as live. C0 and C1 mean the same as C2.[^8]

**Patterns.**[^9]
- **Bugs**: hollow travelling patterns, usually spaceships, typified by those of Bosco's
  Rule (range 5, chaotic, by Evans).
- **Solid ships**: extremely slow, circular spaceships.
- **Roomba bugs**: travelling patterns that usually settle into low-period oscillators
  after very long runs, though a few turn out to be true spaceships.

Bosco's Rule has also been shown universal: a Rule 110 unit cell has been built in it
([[rule-110](pages/rule-110.md)]).[^10]

**Where it runs.** Golly (from 3.0) and LifeViewer simulate LtL with range up to 500 and up
to 256 states, on the Moore, von Neumann, circular and other neighbourhoods, including
the [[hexagonal-neighbourhood](pages/hexagonal-neighbourhood.md)].[^11] Golly ships a
folder of example patterns, mostly from MCell.[^5] [[apgsearch](pages/apgsearch.md)] can
soup-search LtL rules up to range 7, and [[catagolue](pages/catagolue.md)] holds results
for Bosco's Rule.[^12]

## Appearances in Sources

- LifeWiki "Larger than Life" (raw/lifewiki-larger-than-life.md) - the whole article
- LifeWiki "Higher-range outer-totalistic rule" (raw/lifewiki-higher-range-outer-totalistic-rule.md) - LtL as the one-interval case of HROT
- LifeWiki "Rulestring" (raw/lifewiki-rulestring.md) - LtL rulestrings
- LifeWiki "Catagolue" (raw/lifewiki-catagolue.md), LifeWiki "apgsearch" (raw/lifewiki-apgsearch.md) - soup search in LtL
- LifeWiki "Unit cell" (raw/lifewiki-unit-cell.md) - Bosco's Rule unit cell
- Evans (2016), "Larger than Life", in *Art of Cellular Automata* - origin and winged bugs
- Pivato (2007), "RealLife", *Theoretical Computer Science* 372 - the continuum limit
- [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] - Evans's near-critical family

## Related Concepts

- [[higher-range-outer-totalistic-rule](pages/higher-range-outer-totalistic-rule.md)] - the generalization to any count lists
- [[life-like-cellular-automaton](pages/life-like-cellular-automaton.md)] - the range-1 two-state case
- [[generations-rule](pages/generations-rule.md)] - the decay mechanism for extra states
- [[moore-neighbourhood](pages/moore-neighbourhood.md)], [[von-neumann-neighbourhood](pages/von-neumann-neighbourhood.md)] - the two neighbourhoods MCell supports
- [[rulestring](pages/rulestring.md)] - how LtL rules are written

[^1]: raw/lifewiki-larger-than-life.md L6 - "an algorithm that supports a specific family of higher-range outer-totalistic cellular automata with an extendable neighbourhood, as defined by Kellie Michele Evans in her 1996 thesis"
[^2]: raw/lifewiki-larger-than-life.md L40 - "While the former defines only one continuous range of birth and one continuous range of survival conditions, the latter allows for any list of birth and survival conditions to be defined"
[^3]: raw/lifewiki-larger-than-life.md L48-51 - "R1,C2,S2-3,B3 B3/S23 Life the default rule for this algorithm in Golly"
[^4]: raw/lifewiki-larger-than-life.md L109-124 [synthesis] - compute N as the ratio of neighbour counts, multiply the four limits by N and round; example R2,C2,M1,S5..9,B7..9,NM to range 7: N = 225 / 25 = 9, giving R7,C2,M1,S45..81,B63..81,NM
[^5]: raw/lifewiki-larger-than-life.md L43,L56-59 [synthesis] - "The Patterns/Larger-than-Life folder included with Golly contains a number of example patterns (mostly from the MCell collection)"; "R4,C2,S40-80,B41-81 - Majority a stable rule by David Griffeath"
[^6]: raw/lifewiki-larger-than-life.md L22-39,L103-107 [synthesis] - MCell notation Rr,Cc,Mm,Ssmin..smax,Bbmin..bmax,Nn with "Mm specifies if the middle cell is included in the neighborhood count"; superseded by HROT notation Rr,Cc,Ssranges,Bbranges,Nn; Evans's notation r,bmin,bmax,smin,smax; the Catagolue/apgsearch/LifeViewer form with t for ranges; "These notations assume an extended Moore neighbourhood in which a live middle cell is included in the neighbourhood count. For example, Life can be entered as 1,3,3,3,4 in Evans' notation"
[^7]: raw/lifewiki-larger-than-life.md L60-63 - "R5,C2,S33-57,B34-45 - Bosco's Rule a chaotic rule by Kellie Evans"; raw/lifewiki-catagolue.md L454 - "R5,C0,M1,S34..58,B34..45,NM (Bosco's Rule)"
[^8]: raw/lifewiki-larger-than-life.md L41 - "If the number of states (specified after C) is greater than 2, then states 1 and above don't die immediately but gradually decay. Note that state values above 1 are not included in the neighborhood counts ... C0 and C1 are equivalent to C2"
[^9]: raw/lifewiki-larger-than-life.md L60-63,L101 [synthesis] - Bosco's Rule, R5, chaotic, by Kellie Evans; "'bugs', which are patterns (usually spaceships, but sometimes oscillators) which are hollow, characterised by those from Bosco's Rule, 'solid ships', which are typically extremely slow circular spaceships ..., and 'roomba bugs', travelling patterns that usually stabilise into low-period oscillators after intense amounts of generations but are infrequently found to be real spaceships"
[^10]: raw/lifewiki-unit-cell.md L42,L59 [synthesis] - "Selection of Life-like rules with constructed W110 unit cells" includes "Bosco's Rule"
[^11]: raw/lifewiki-larger-than-life.md L7,L35-39 [synthesis] - supported by "Golly 3.0 and onwards and LifeViewer build 260 and onwards"; range 1 to 500; C for Circular and other neighbourhoods; raw/lifewiki-higher-range-outer-totalistic-rule.md L14 - "Golly supports c from 0 to 256"; raw/lifewiki-hexagonal-neighbourhood.md L19 - "LifeViewer and Golly support Larger than Life rules in this neighbourhood"
[^12]: raw/lifewiki-apgsearch.md L99 - "Larger than Life rules. (up to range 7)"; raw/lifewiki-catagolue.md L454 - "R5,C0,M1,S34..58,B34..45,NM (Bosco's Rule)"
[^13]: raw/evans-2016-larger-than-life.pdf pp.27-28 - "LtL was proposed by David Griffeath in the early 1990s to explore whether Life might be a clue to a critical phase point in the threshold-range scaling limit"; winged bugs (50, 2361, 3120, 2613, 3974), (100, 9350, 12360, 10350, 15740), (200, 37214, 49194, 41194, 62647); "These winged bugs have the most complex bug geometry seen in LtL rules (to date)"
[^14]: raw/pivato-2007-reallife.pdf pp.1-2 [synthesis] - "We prove a conjecture of Evans: as their radius grows to infinity, LtL CA converge to a 'continuum limit' Euclidean automaton, which we call 'RealLife'"; life forms of LtL "converge to life forms of RealLife"; thresholds as neighbourhood fractions, Life s0 = b0 = b1 = 1/3, s1 = 4/9; "introduced by Evans [Eva96, ...]"
[^15]: [[gravner-griffeath-1998-cellular-automaton-growth-on-z2](pages/gravner-griffeath-1998-cellular-automaton-growth-on-z2.md)] p.46 - Evans studied "higher-range generalizations of Conway's rule known as Larger than Life, finding a whole parameterized family of CA rules which are close to critical and support various glider-like bugs, breeders, replicators etc."
