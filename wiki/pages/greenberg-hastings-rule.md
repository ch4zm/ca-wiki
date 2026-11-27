---
title: Greenberg-Hastings rule
category: Rules
summary: An excitable cellular automaton on a wheel of colors in which color 0 fires by contact with at least theta neighbors of color 1 while the remaining colors advance automatically as refractory states; with its companion cyclic cellular automaton it self-organizes from random starts into spirals and stable periodic objects, and its phase boundaries scale with the threshold-range ratio theta/p^2
tags: [rule-family, excitable-media, greenberg-hastings, cyclic-ca, refractory, spiral, phase-transition, threshold]
sources: [fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca]
created: 2026-11-26
updated: 2026-11-26
---

# Greenberg-Hastings rule

## Description

**The color wheel.** Each cell of a two-dimensional lattice carries one of kappa colors,
arranged in a wheel and labeled 0 through kappa-1. A color can only advance one step around
the wheel, k to k+1 mod kappa, and only in that direction. A cell of color k advances by
contact when at least theta of its neighbors within range p have color k+1 mod kappa.[^1]

**Greenberg-Hastings (GH).** In a GH rule only color 0 updates by contact; every other
color advances automatically each step. Color 0 is thus the single excitable state, and
colors 1 through kappa-1 are refractory states that a cell passes through before it can be
excited again.[^2]

**Cyclic cellular automata (CCA).** The companion family lets every color update by
contact. GH and CCA are indexed by three positive integers: the range p, the threshold
theta, and the number of colors kappa. The neighborhood is either a diamond (l1 norm) or a
box (l-infinity norm) of radius p.[^2]

**Self-organization.** From ordered initial bands these rules make periodic traveling
waves. From random starts they self-organize through nucleation into locally periodic
spirals called ram's horns. A stable periodic object (SPO) is a finite pattern in which
every cell of color k has at least theta neighbors of color k+1, so it cycles regardless
of its surroundings; minimal SPOs are clocks. SPOs act as the organizing centers from which
spirals grow.[^3]

**Phase portrait.** For many colors the long-run behavior depends on where the threshold
sits among five cutoffs (bend, bug, ball, spo3, boot). A GH rule is locally periodic below
bend, dies weakly or clusters between bend and ball, and dies strongly above ball. A CCA is
locally periodic below bend, turbulent between bend and boot, and fixates above boot.[^4]

**Threshold-range scaling.** For large range, behavior is governed by the ratio theta/p^2:
as p grows, contact updating approaches a Euclidean limit in which a site asks whether the
area of its excited neighbors exceeds a fixed fraction. The cutoff for a horizontal GH wave
is theta = (2p+1)[(p+1)/2] on a box neighborhood, and theta = (2p+1)p for CCA.[^5]

**Connections.** GH and CCA model excitable media in oscillating chemical reactions such as
the Belousov-Zhabotinsky reaction, cardiac arrhythmia, epidemics, and neural networks. The
random GH models connect to the epidemic-with-regrowth, or forest-fire, model.[^6]

## Appearances in Sources

- [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] - the rule family, phase portraits, SPOs and threshold-range scaling

## Related Concepts

- [[generations-rule](pages/generations-rule.md)] - a separate multistate family whose dying cells also pass through refractory states
- [[sirs-model](pages/sirs-model.md)] - the stochastic epidemic model on the other side of the forest-fire connection
- [[brians-brain](pages/brians-brain.md)] - a three-state rule named by a ready/firing/refractory analogy
- [[wireworld](pages/wireworld.md)] - another excitable rule with a refractory tail
- [[self-organization](pages/self-organization.md)] - self-organization from random starts
- [[cellular-automaton](pages/cellular-automaton.md)] - the general notion

[^1]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] p.23 [synthesis] - each cell is painted one of kappa colors "arranged in a 'color wheel'"; "Colors can only advance in one direction around the wheel: k to k+1 mod kappa"; advance by contact when "at least theta neighboring sites within range p of x have value k + 1 mod kappa"

[^2]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.23-24 [synthesis] - "color 0 updates by contact and the rest update automatically are called Greenberg-Hastings (GH) rules"; "A system in which all colors update by contact is called a cyclic cellular automaton (CCA)"; each family indexed by range p, threshold theta, and number of colors kappa; "We call systems in which color 0 updates by contact while all others advance automatically Greenberg-Hastings models"

[^3]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.23, 28 [synthesis] - from random configurations "typically characterized by nucleation of locally periodic 'ram's horns' or spirals"; "an SPO is a finite configuration of colors at sites such that every site with color k has at least theta neighbors within range p of color k + 1 mod kappa"; "SPOs were called demons and minimal SPOs were called clocks"

[^4]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.31-34 [synthesis] - GH phase portrait display (9): locally periodic iff theta < bend(p), dies weakly or clusters iff bend(p) < theta < ball(p), dies strongly iff theta > ball(p); CCA display (12): locally periodic iff theta < bend(p), turbulent iff bend(p) < theta < boot(p), fixates iff theta > boot(p)

[^5]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.24, 35-36 [synthesis] - GH wave cutoff theta < (2p+1)[(p+1)/2], CCA cutoff theta < (2p+1)p; "the behavior of any GH or CCA rule is effectively determined by the ratio lambda = theta/p^2"; the Euclidean limit with area question

[^6]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.25-26 [synthesis] - contexts: Belousov-Zhabotinski reaction, carbon monoxide oxidation, atrial fibrillation, epidemics, neural networks, slime mold, spiral galaxy formation; "the steady-state indicates a close connection to the epidemic with regrowth, or 'forest-fire model'"
