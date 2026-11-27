# Tasks: papers for the automaton-stability-metrics page

Source papers for the planned wiki page described in `tasks-stability-metrics.md`. Read that file first for the goal.

## Rules for every ingest

- Run the `wiki-skills:wiki-ingest` skill and follow `SCHEMA.md` (frontmatter, footnote citations, scope gate).
- Follow the ca-wiki memory rules in `~/.claude/memory/personal/ca-wiki/wiki-content.md`:
  - Read-source claims only. No own derivations, analogies or rulestring translations unless a read source states them; an unsourced connection becomes a source search in `TODO.md`.
  - Current facts only: drop claims that were true only when an old paper was written.
  - No source page for a LifeWiki article; its material goes on the concept page, cited to `raw/lifewiki-<slug>.md` with line ranges. Papers and book chapters do get source pages.
- Writing: American spelling, no emdashes, no tables.
- Raw PDFs are gitignored; the wiki pages are tracked.
- Commits: `git commit --no-gpg-sign`, a `Wiki-Op: ingest` trailer, and the pre-commit hook in `bin/hooks` must pass. Commit only when Chaz asks.
- Work is on `main`, not pushed. No MR, no ticket.
- Check each paper off in `TODO.md`, section "Sources wanted for an automaton-stability-metrics page", once it is ingested.

## Ingested

- [x] Gravner, J., & Griffeath, D. (1998). Cellular automaton growth on Z²: Theorems, examples, and problems. *Advances in Applied Mathematics* 21, 241-304. https://doi.org/10.1006/aama.1998.0599
  - File: `raw/gravner-griffeath-1998-cellular-automaton-growth-on-z2.pdf` (authors' preprint; page numbers are its printed pages).
  - Pages: `gravner-griffeath-1998-cellular-automaton-growth-on-z2`, `threshold-growth`, `life-without-death`, `diamoeba`, plus additions to `game-of-life`, `spaceship`, `still-life-density`, `larger-than-life`, `overview.md`.
  - Commits: `6bcc3c8` and `cd69b21`.

## Free, in raw/, not yet ingested (in this order)

- [x] Gutowitz, H. A., & Victor, J. D. (1987). Local structure theory in more than one dimension. *Complex Systems* 1(1), 57-68.
  - File: `raw/gutowitz-victor-1987-local-structure-theory-in-more-than-one-dimension.pdf`
  - Feeds: the mean-field measure.
  - Seen so far (abstract, Life section, conclusions only): long-run Life density 0.37 under mean field, 0.30 under 1 × 2 and 1 × 3 block theories, 0.036 under 2 × 2, against a measured 0.029. The conclusions ask "How does the geometry of a lattice shape the behavior of cellular automata on that lattice?"
- [x] Reia, S. M., & Kinouchi, O. (2014). Conway's game of life is a near-critical metastable state in the multiverse of cellular automata. https://arxiv.org/abs/1407.1006
  - File: `raw/reia-kinouchi-2014-life-near-critical-metastable-state.pdf`
  - Feeds: the mean-field measure.
  - Seen so far (abstract and method only): single-site mean-field return maps for 6,144 outer-totalistic rules on the Moore neighborhood; the maps match lattices whose neighbors are random.
- [x] Fisch, R., Gravner, J., & Griffeath, D. (1991). Threshold-range scaling of excitable cellular automata. *Statistics and Computing* 1, 23-39.
  - File: `raw/fisch-gravner-griffeath-1991-threshold-range-scaling-excitable-ca.pdf`
  - Feeds: the refractory-states measure. Covers Greenberg-Hastings rules and cyclic cellular automata. Only the abstract has been read. Look for anything tying these rules to Generations rules or to epidemic (SIRS) models.
  - Scope: core (excitable media).
- [x] Joo, J., & Lebowitz, J. L. (2004). Pair approximation of the stochastic susceptible-infected-recovered-susceptible epidemic model on the hypercubic lattice. https://arxiv.org/abs/q-bio/0404035
  - File: `raw/joo-lebowitz-2004-pair-approximation-sirs-lattice.pdf`
  - Feeds: the refractory-states measure. Compares mean-field and pair approximations for SIRS (susceptible-infected-recovered-susceptible) on 1D and 2D lattices.
  - Scope: a stochastic epidemic lattice model outside the Life family. Apply the `SCHEMA.md` scope gate before ingesting.
- [x] Boon, J. P., Dab, D., Kapral, R., & Lawniczak, A. (1996). Lattice gas automata for reactive systems. *Physics Reports* 273, 55-147. https://arxiv.org/abs/comp-gas/9512001
  - File: `raw/boon-dab-kapral-lawniczak-1996-lattice-gas-automata-reactive-systems.pdf`
  - Feeds: the dispersion-relation measure. Linearizes lattice gas automata (particles with velocities hopping between cells), solves in Fourier modes, and derives dispersion relations and Turing pattern wavelengths. It ran simulations on hexagonal lattices because square lattices create spurious conserved quantities.
  - Scope: outside the Life family. Apply the scope gate; at most a source page plus a mention.

## Paywalled, waiting on Chaz to obtain

Save each to `raw/` under the filename given.

- [ ] Gutowitz, H. A., & Victor, J. D. (1989). Local structure theory: Calculation on hexagonal arrays, and interaction of rule and lattice. *Journal of Statistical Physics* 54, 495-514. https://doi.org/10.1007/BF01023491
  - Save as `raw/gutowitz-victor-1989-local-structure-theory-hexagonal-arrays.pdf`
  - The only source found that compares square and hexagonal grids directly. Highest priority.
- [ ] Gutowitz, H. A., Victor, J. D., & Knight, B. W. (1987). Local structure theory for cellular automata. *Physica D* 28, 18-48. https://doi.org/10.1016/0167-2789(87)90120-5
  - Save as `raw/gutowitz-victor-knight-1987-local-structure-theory.pdf`
- [ ] Dormann, S., Deutsch, A., & Lawniczak, A. T. (2001). Fourier analysis of Turing-like pattern formation in cellular automaton models. *Future Generation Computer Systems* 17, 901-909. https://doi.org/10.1016/S0167-739X(00)00068-6
  - Save as `raw/dormann-deutsch-lawniczak-2001-fourier-analysis-turing-patterns.pdf`
- [ ] McIntosh, H. V. (2010). Life's still lifes. In A. Adamatzky (Ed.), *Game of Life Cellular Automata* (pp. 35-50). Springer. https://doi.org/10.1007/978-1-84996-217-9_4
  - Save as `raw/mcintosh-2010-lifes-still-lifes.pdf`
  - Builds still lifes on strips with de Bruijn diagrams. Unknown whether it gives a growth rate or entropy.

All four citations were checked against Crossref.

## Searches that found nothing

- A source tying Generations rules (such as Star Wars, B2/S345/C4) to Greenberg-Hastings rules or SIRS dynamics. The nearest hit is a Wikipedia talk page calling Brian's Brain close to Greenberg-Hastings, which is not citable.
- A source computing still-life entropy (growth rate of the number of still lifes per cell) with a transfer matrix. OEIS A136278 (read) counts n × n still lifes up to n = 15 but gives no growth rate.

## Leads not fetched

- Schulman, L. S., & Seiden, P. E. (1978), mean field for Life; already in `TODO.md` under "Second tier".
- Greenberg, J. M., & Hastings, S. P. (1978), origin of refractory states; already in `TODO.md` under "Core, in ingest order".
- Bagnoli, Rechtman & Ruffo (1991), "Some facts of life", mean field and local structure for Life; citation from search results only, not verified.
- Ban, Lin & Lin, spatial entropy of 2D lattice patterns by transition matrices (square lattice, no CA rules).
