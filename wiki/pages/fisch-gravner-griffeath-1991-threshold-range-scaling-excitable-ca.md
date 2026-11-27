---
title: Threshold-Range Scaling of Excitable Cellular Automata
category: Sources
summary: Fisch, Gravner and Griffeath's framework and computer-aided study of Greenberg-Hastings and cyclic excitable cellular automata - color-wheel rules with a range, threshold and color count - whose self-organization into spirals, stable periodic objects and wave fronts is governed by the threshold-range ratio theta/p^2
tags: [fisch, gravner, griffeath, excitable-media, greenberg-hastings, cyclic-ca, refractory, spiral, phase-transition, threshold, scaling]
sources: [fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca]
created: 2026-11-26
updated: 2026-11-26
---

# Threshold-Range Scaling of Excitable Cellular Automata

**Source:** raw/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.pdf (Fisch, R., Gravner, J., & Griffeath, D. (1991). *Statistics and Computing* 1, 23-39)
**Date ingested:** 2026-11-26
**Type:** paper

> Locators are the journal's printed page numbers (PDF page n = printed page 22 + n). The
> PDF is a scan with OCR errors; quotes below are corrected for obvious OCR slips. Works
> cited here - Greenberg & Hastings 1978, Durrett & Neuhauser 1991, and others - are cited
> via this paper and have not been read.

## Summary

The paper studies two families of two-dimensional excitable cellular automata. Each cell is
painted one of kappa colors arranged in a wheel, and colors advance one step around the
wheel (k to k+1 mod kappa) either automatically or by contact. In a Greenberg-Hastings (GH)
rule, color 0 advances by contact - it needs at least theta neighbors of color 1 within
range p - while every other color advances automatically. In a cyclic cellular automaton
(CCA), every color advances by contact. A family is indexed by three parameters: the range
p, the threshold theta, and the number of colors kappa.[^1]

From ordered starts these rules make periodic traveling waves; from random starts they
self-organize through nucleation into locally periodic spirals ("ram's horns") and, in the
random counterparts, forest-fire equilibria with large-scale stochastic wave fronts. The
paper's aim is a framework - theoretical but driven by interactive computer graphics - for
the complex dynamics shared by excitable media across chemistry, cardiology, epidemiology
and elsewhere.[^2]

## Key Takeaways

- **The two rule families.** GH: only color 0 is excitable, updated by contact, while
  colors 1 through kappa-1 advance automatically and so act as refractory states. CCA: all
  colors update by contact. The neighborhood is a diamond (l1) or box (l-infinity) of
  radius p.[^1]

- **Wave thresholds.** A horizontal band of successive colors makes an upward-traveling
  wave only when theta is small enough. For GH on a box neighborhood the wave survives
  when theta < (2p+1)[(p+1)/2] and dies out above it; for CCA the cutoff is theta <
  (2p+1)p.[^3]

- **Ergodic phase portrait.** For many colors, a GH rule is locally periodic when theta <
  bend(p), dies weakly or clusters between bend and ball, and dies strongly above ball. A
  CCA is locally periodic when theta < bend(p), turbulent between bend and boot, and
  fixates above boot. The cutoffs bend, bug, ball, spo3 and boot are tabulated for p up to
  6.[^4]

- **Stable periodic objects.** An SPO is a finite pattern in which every site of color k
  has at least theta neighbors of color k+1, so it cycles regardless of its surroundings;
  minimal SPOs are clocks. SPOs are the organizing centers behind ram's horns, and their
  existence (for large kappa) coincides with the bend cutoff.[^5]

- **Threshold-range scaling.** For large range, behavior is governed by the ratio theta/p^2
  alone: as p grows, contact updates approach a Euclidean limit in which a site asks
  whether the area of excited neighbors exceeds a fixed fraction. This is why wave shapes
  and phase boundaries scale with p^2.[^6]

- **Epidemic connection.** The random GH models connect to the epidemic-with-regrowth, or
  forest-fire, model; the paper sees multitype particle systems as perturbations of
  excitable cellular automata.[^7]

## Entities & Concepts

- [[greenberg-hastings-rule](pages/greenberg-hastings-rule.md)] - the rule family, its phase portrait and scaling
- [[cellular-automaton](pages/cellular-automaton.md)] - the object studied
- [[self-organization](pages/self-organization.md)] - self-organization from random starts, here into spirals

## Relation to Other Wiki Pages

Excitable media are in the wiki's core scope alongside Generations rules and WireWorld. This
paper gives the refractory-state mechanism in its own right: GH colors 1 through kappa-1
advance automatically, exactly the dying-then-ready cycle that
[[generations-rule](pages/generations-rule.md)] and
[[brians-brain](pages/brians-brain.md)] describe in their own terms. The paper states the
GH-to-epidemic (forest-fire) connection, but not any tie from GH to Generations rules.

[^1]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.23-24 [synthesis] - "color 0 updates by contact and the rest update automatically are called Greenberg-Hastings (GH) rules"; "A system in which all colors update by contact is called a cyclic cellular automaton (CCA)"; each family "indexed by three positive integer-valued parameters: the range, p, of interaction; the threshold, theta, of sites needed for excitation; and the number kappa of available colors"

[^2]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] p.23 [synthesis] - "Started from random configurations the same rules exhibit complex self-organization, typically characterized by nucleation of locally periodic 'ram's horns' or spirals"; "Corresponding random processes give rise to a variety of 'forest fire' equilibria"; the aim is "investigation of the complex dynamics shared by excitable media in a broad spectrum of scientific contexts"

[^3]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] p.24 [synthesis] - "In the GH case, if theta < (2p + 1)[(p + 1)/2], then a wave propagates upward ... If theta > (2p + 1)[(p + 1)/2], then the configuration dies out"; "In the CCA case, if theta < (2p + 1)p, then a wave propagates upward ... If theta > (2p + 1)p, then the initial configuration never changes"

[^4]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.31-34 [synthesis] - display (9): GH "is locally periodic if and only if theta < bend(p), dies weakly or clusters if and only if bend(p) < theta < ball(p), dies strongly if and only if theta > ball(p)"; display (12): CCA "is locally periodic if and only if theta < bend(p), is turbulent if and only if bend(p) < theta < boot(p), fixates if and only if theta > boot(p)"; Table 1 lists bend, bug, ball, spo3, boot for p up to 6

[^5]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] p.28 [synthesis] - "an SPO is a finite configuration of colors at sites such that every site with color k has at least theta neighbors within range p of color k + 1 mod kappa"; "SPOs were called demons and minimal SPOs were called clocks"; the conjecture that a (p, theta, kappa)-SPO exists for large kappa if and only if theta < bend(p)

[^6]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] pp.35-36 [synthesis] - "the behavior of any GH or CCA rule is effectively determined by the ratio lambda = theta/p^2, at least for kappa sufficiently large"; rescaling in the manner of Riemann so the neighborhood approaches a Euclidean ball, contact becomes an area question

[^7]: [[fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca](pages/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.md)] p.26 - "the steady-state indicates a close connection to the epidemic with regrowth, or 'forest-fire model', that is studied in a beautiful paper by Durrett and Neuhauser (1991)"
