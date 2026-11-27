# Reading List: Life-Family Cellular Automata

Scope: see **Scope** in `SCHEMA.md`. Verify each citation (volume, pages, URL) at ingest
time; entries here are working references, not checked bibliography.

## Core, in ingest order

- [x] Gardner, M. (1970). Mathematical games: The fantastic combinations of John Conway's new solitaire game "life." *Scientific American, 223*(4), 120–123. https://doi.org/10.1038/scientificamerican1070-120
- [ ] Berlekamp, E. R., Conway, J. H., & Guy, R. K. (1982). *Winning ways for your mathematical plays: Vol. 2. Games in particular*. Academic Press. (Ch. 25, "What Is Life?")
- [ ] Johnston, N., & Greene, D. (2022). *Conway's Game of Life: Mathematics and construction*. (Free PDF, https://conwaylife.com/book/) Chapter by chapter.
- [ ] LifeWiki rule pages (https://conwaylife.com/wiki/): [x] Generations, [x] Star Wars, [x] List of Generations rules, [x] Life-like cellular automaton, [x] Rulestring, [x] Brian's Brain, [x] Seeds, [x] Star Trek, [x] WireWorld, [x] Larger than Life, [x] Higher-range outer-totalistic rule, [x] Higher-range isotropic non-totalistic rule, [x] von Neumann neighbourhood, [x] Hexagonal neighbourhood, [x] Unit cell, [x] RuleLoader; still to do: HighLife, Day & Night, Isotropic non-totalistic rule
- [ ] Golly help documentation (https://golly.sourceforge.io/Help/): [x] Generations algorithm; still to do: rule formats, RuleLoader / rule tables, QuickLife vs. HashLife
- [ ] Gosper, R. W. (1984). Exploiting regularities in large cellular spaces. *Physica D: Nonlinear Phenomena, 10*(1–2), 75–80. (HashLife)
- [ ] Adamatzky, A. (Ed.). (2010). *Game of Life cellular automata*. Springer. Chapter-picked: [x] Eppstein, "Growth and decay in Life-like cellular automata"; next: Johnston, "The B36/S125 '2x2' Life-like cellular automaton."
- [ ] Greenberg, J. M., & Hastings, S. P. (1978). Spatial patterns for discrete models of diffusion in excitable media. *SIAM Journal on Applied Mathematics, 34*(3), 515–523. (Origin of refractory states)
- [ ] Dewdney, A. K. (1990, January). Computer recreations: The cellular automata programs that create Wireworld, Rugworld and other diversions. *Scientific American, 262*(1).
- [ ] Toffoli, T., & Margolus, N. (1987). *Cellular automata machines: A new environment for modeling*. MIT Press.

## Second tier

- [ ] Schulman, L. S., & Seiden, P. E. (1978). Statistical mechanics of a dynamical system based on Conway's Game of Life. *Journal of Statistical Physics, 19*(3), 293–314.
- [ ] Gutowitz, H. A., Victor, J. D., & Knight, B. W. (1987). Local structure theory for cellular automata. *Physica D: Nonlinear Phenomena, 28*(1-2), 18-48.
- [ ] Bak, P., Chen, K., & Creutz, M. (1989). Self-organized criticality in the "Game of Life." *Nature, 342*, 780–782.
- [ ] Magnier, M., Lattaud, C., & Heudin, J.-C. (1997). Complexity classes in the two-dimensional Life cellular automata space. *Complex Systems, 11*(6).
- [ ] Wójtowicz, M. *Mirek's Cellebration* rule lexicon, Generations family (source of Star Wars and many named Generations rules).
- [ ] Catagolue and apgsearch documentation (https://catagolue.hatsya.com/): random-soup census methodology. [x] LifeWiki apgsearch and Catagolue articles.
- [ ] Rendell, P. (2002). Turing universality of the Game of Life. In A. Adamatzky (Ed.), *Collision-based computing*. Springer.
- [x] Eppstein, D. (2002). Searching for spaceships. In R. J. Nowakowski (Ed.), *More games of no chance* (MSRI Publications 42, pp. 433-453). Cambridge University Press. https://arxiv.org/abs/cs/0004003
- [x] Eppstein, D. Gliders in Life-like cellular automata (web site and glider.db). https://www.ics.uci.edu/~eppstein/ca/
- [x] Bays, C. (1987). Candidates for the game of Life in three dimensions. *Complex Systems, 1*, 373-400. Plus [x] triangular tessellation (1994, *Complex Systems 8*, 127-150) and [x] hexagonal and pentagonal tessellations (2005, *Complex Systems 15*, 245-252).
- [ ] ConwayLife forum threads (save from browser; site blocks fetches): "List of the Turing-complete totalistic life-like CA" (t=2597), "Glider Syntheses in Other Rules" (t=1197).

## Sources wanted for an automaton-stability-metrics page

Measures of how one rule behaves on different grids (square Moore, hexagonal, triangular), prompted by Star Wars (B2/S345/C4) scaffolds crumbling faster on a hexagonal grid than on a square one. The page takes each measure once a read source states it.

- [ ] Boundary shapes: neighbor counts seen by the cells inside and outside a flat edge, corner, or notch on each grid, plus how many neighbors two adjacent cells share, as a predictor of which shapes a B/S rule holds still.
  - [x] Gravner, J., & Griffeath, D. (1998). Cellular automaton growth on Z²: Theorems, examples, and problems. *Advances in Applied Mathematics, 21*(2), 241-304. https://doi.org/10.1006/aama.1998.0599 (raw PDF; half-space speeds set the asymptotic shape; square lattice, growth-only rules)
- [ ] Mean field across grids: survival and birth odds at a given density for outer-totalistic rules on neighborhoods of different sizes, and how far the λ parameter alone separates them. Start from Gutowitz, Victor & Knight (1987) and Schulman & Seiden (1978).
  - [x] Gutowitz, H. A., & Victor, J. D. (1987). Local structure theory in more than one dimension. *Complex Systems, 1*(1), 57-68. (raw PDF; Life densities under mean field and block theories)
  - [ ] Gutowitz, H. A., & Victor, J. D. (1989). Local structure theory: Calculation on hexagonal arrays, and interaction of rule and lattice. *Journal of Statistical Physics, 54*(1-2), 495-514. https://doi.org/10.1007/BF01023491 (paywalled)
  - [x] Reia, S. M., & Kinouchi, O. (2014). Conway's game of life is a near-critical metastable state in the multiverse of cellular automata. https://arxiv.org/abs/1407.1006 (raw PDF; mean-field maps for 6144 outer-totalistic rules)
- [ ] Refractory states as a compartment model: Generations rules treated as a discrete SIRS (susceptible-infected-recovered-susceptible) epidemic, with births as inflow, deaths as outflow, a live cell's residence time, and fixed-point stability. Start from Greenberg & Hastings (1978).
  - [x] Fisch, R., Gravner, J., & Griffeath, D. (1991). Threshold-range scaling of excitable cellular automata. *Statistics and Computing, 1*, 23-39. (raw PDF; Greenberg-Hastings and cyclic rules, phase portraits, theta/p^2 scaling)
  - [x] Joo, J., & Lebowitz, J. L. (2004). Pair approximation of the stochastic susceptible-infected-recovered-susceptible epidemic model on the hypercubic lattice. https://arxiv.org/abs/q-bio/0404035 (raw PDF)
  - [ ] Still wanted: a source tying Generations rules to Greenberg-Hastings or SIRS dynamics.
- [ ] Dispersion relation: linearizing a spatial mean-field equation so each Fourier mode decouples and the grid enters only through the neighborhood's Fourier transform, giving growth rates, a fastest-growing wavelength, and wave speeds.
  - [x] Boon, J. P., Dab, D., Kapral, R., & Lawniczak, A. (1996). Lattice gas automata for reactive systems. *Physics Reports, 273*(2), 55-147. https://arxiv.org/abs/comp-gas/9512001 (raw PDF; lattice gas automata, not Life-family rules)
  - [ ] Dormann, S., Deutsch, A., & Lawniczak, A. T. (2001). Fourier analysis of Turing-like pattern formation in cellular automaton models. *Future Generation Computer Systems, 17*(7), 901-909. https://doi.org/10.1016/S0167-739X(00)00068-6 (paywalled)
- [ ] Transfer-matrix still-life entropy: counting still lifes on strips of fixed width with a row-pair transfer matrix, the largest eigenvalue's growth giving entropy per cell, ideally on more than one grid.
  - [ ] McIntosh, H. V. (2010). Life's still lifes. In A. Adamatzky (Ed.), *Game of Life cellular automata* (pp. 35-50). Springer. https://doi.org/10.1007/978-1-84996-217-9_4 (paywalled; de Bruijn diagrams on strips)
  - [ ] Still wanted: a source giving a still-life growth rate or entropy per cell.
