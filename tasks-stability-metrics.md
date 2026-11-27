# Tasks: automaton-stability-metrics wiki page

## Origin

Chaz runs Star Wars (B2/S345/C4, a Generations rule: cells that fail to survive pass through two dying states before they can be born again) on a square grid and on a hexagonal grid. The hex grid is pointy-top hexagons in horizontal rows, stored as a brick layout with alternate rows offset by half a cell. Both runs start from large random blobs and settle into "holey" scaffolds. On hex the blobs crumble faster, need many more starting cells, and leave much smaller scaffolds. Chaz also asked how a triangular grid would go: 3 neighbors across edges, or 12 counting neighbors that share only a corner.

The question: how do the rule and the grid's connectivity combine to set stability and crumbling speed? Can quantities such as eigenvalues, flow balances (births in, deaths out, like a chemical reactor) or a characteristic equation measure it?

## Goal

A Concepts page `wiki/pages/automaton-stability-metrics.md` presenting five measures. Each measure appears only as far as a read source states it.

The wiki takes read-source claims only. These derivations from the chat are Claude's own reasoning and cannot go on the page unless a source states them:

- On the hex grid, a dead cell against a flat wall sees 2 live neighbors (a B2 birth), against 3 on the square grid.
- At density 0.3, mean-field survival odds are about 44% on the square grid and 26% on hex.
- Langton's λ for Star Wars is 0.41 on the square grid and 0.44 on hex.
- Two adjacent cells share 4 neighbors on the square grid, 2 on hex, and 0 on the 3-neighbor triangular grid.
- The ranges of the neighborhood's Fourier transform: [-4, 8] square, [-3, 6] hex, [-3, 3] triangular.

Any such connection that seems true but has no source becomes a source search in `TODO.md`.

## The five measures

- [ ] **Edge speeds and growth threshold:** partly sourced, for the square grid.
  - Source: Gravner & Griffeath 1998, already ingested. Use `wiki/pages/threshold-growth.md`: a growing blob's flat edges each advance at a speed that depends on direction, and those speeds fix its shape. A threshold rule fills the plane exactly when θ ≤ (|N| - ι(N))/2, where N is the neighborhood including the cell and ι(N) is the most sites of N on one line through the cell.
  - Still to check: the already-ingested Bays pages for grid comparisons, `wiki/pages/bays-1994-cellular-automata-in-the-triangular-tessellation.md` and `wiki/pages/bays-2005-game-of-life-in-hexagonal-and-pentagonal-tessellations.md`.
  - No source covers hex or triangular edge counts.
- [ ] **Mean field across grids:** waits on ingests.
  - Free papers to ingest: Gutowitz & Victor 1987, Reia & Kinouchi 2014.
  - The paper that compares grids directly, Gutowitz & Victor 1989 (hexagonal arrays), is paywalled and waits on Chaz.
  - Existing wiki material: `wiki/pages/lambda-parameter.md` notes Gutowitz's hierarchy, with λ as the simplest level and mean field next (cited via Langton).
- [ ] **Refractory states as a compartment model:** waits on ingests, and has a gap.
  - The idea treats each cell as cycling alive → dying → dying → dead → alive, like an SIRS epidemic: births are inflow, deaths outflow, plus residence time and fixed-point stability.
  - Free papers to ingest: Fisch, Gravner & Griffeath 1991; Joo & Lebowitz 2004.
  - Gap: no source found that ties Generations rules to Greenberg-Hastings rules or to SIRS.
- [ ] **Dispersion relation:** weak.
  - The idea linearizes the dynamics, splits them into Fourier modes, and reads growth rates, a fastest-growing wavelength and wave speeds from the eigenvalues.
  - The only free source, Boon et al. 1996, covers lattice gas automata, so the page can describe the method only as used there.
  - Dormann, Deutsch & Lawniczak 2001 is paywalled and waits on Chaz.
- [ ] **Still-life entropy by transfer matrix:** unsourced.
  - The idea counts stable patterns on strips of fixed width with a transfer matrix; the growth rate of the largest eigenvalue gives entropy per cell, a number for how much room a grid leaves for scaffolds.
  - No source found. McIntosh 2010 is a paywalled candidate.

## Writing the page

- [ ] Ingest the free papers listed in `tasks-papers.md`, in its order.
- [ ] Ingest the paywalled papers once Chaz adds them to `raw/`.
- [ ] Write `wiki/pages/automaton-stability-metrics.md`:
  - category Concepts, frontmatter and footnotes per `SCHEMA.md`, every claim cited to an ingested source page;
  - a section only for each measure that has a source;
  - links to `threshold-growth`, `lambda-parameter`, `hexagonal-neighbourhood`, `triangular-neighbourhood`, `generations-rule`, `star-wars-rule` and `still-life` where the sources support them.
- [ ] Run the wiki-ingest backlink audit and contradiction check for the new page, run `python3 bin/generate-index.py`, run `python3 bin/lint-mechanical.py`, and update `wiki/overview.md`.
- [ ] Check off the matching entries in `TODO.md`, section "Sources wanted for an automaton-stability-metrics page".

## Repo state

- Work is on `main`, not pushed. No MR, no ticket.
