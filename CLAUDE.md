# ShikaArt — notes for Claude

ShikaArt draws schematic, illustration-style figures of macromolecular assemblies (protein–nucleic acid
complexes first) from their coordinates, for mechanism figures at the end of papers and summary slides.
It belongs with ShikaMol (https://github.com/strb-sho7/shikamol, the 3D viewer and analysis) and
ShikaPlot (https://github.com/strb-sho7/shikaplot, 2D interaction diagrams).
It is published with GitHub Pages at https://strb-sho7.github.io/shikaart/ from `main` (the repository is public).

## The owner and how we work

- **Reply in Japanese**, plainly, and say what was and was not checked.
- The owner is a structural biologist (X-ray, cryo-EM; DNA repair proteins). The figures are drafts that the owner
  finishes by hand, so editability (named SVG groups, one path per chain, draggable labels) matters as much as looks.
- Each change follows this flow:
  1. Implement the change and test it in a browser (Playwright, see below).
  2. Report in Japanese, with screenshots when the change is visible.
  3. **Do not push until the owner says 「送って」/「おくって」.** Then push a feature branch made from
     the latest `origin/main` (one topic per branch) and open a PR with `gh api repos/strb-sho7/shikaart/pulls`.
- The owner merges PRs themselves. Never push to `main`, force-push, or merge.
- When citing papers or software, check the reference (WebSearch) and give the source.
- Do not copy the look of other tools or illustrators (BioRender, Illustrate / Goodsell's style, …): ideas may be
  borrowed and credited, the drawing is ShikaArt's own.
- Generated-AI imagery is not used: the figures must be reproducible from coordinates (journals such as Nature
  Portfolio do not accept generative-AI images).
- Keep the token cost down: never read `index.html` whole; grep for a name, then read only that part.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and one `<script>`. NGL is loaded from `../shikamol/ngl.js` (unpkg as a fallback). |
| `README.md`, `README.ja.md` | Feature list (English, Japanese). **Update both** when a feature is added or changed. |
| `manifest.webmanifest`, icons | PWA files; the icon is the deer of ShikaMol and ShikaPlot drawn in ShikaArt's own way (flat beads, lines where the colour changes; ShikaMol's colours: golden antlers, grey ears, red eyes, blue nose) on a slate-blue gradient (#5a6f8f → #2c3546), told apart from ShikaMol's navy one and ShikaPlot's white one (the favicon is an inline SVG in `index.html`; the PNGs were rendered from the same SVG). |

## How it works (map of index.html)

Sections start with `/* ----------` banners: `grep -n "^/\* ----------" index.html`.

- State: `M` (the molecule as read), `S` (settings; saved per structure name in localStorage
  `shikaart_layout:<name>`). Defaults in `DEF`.
- Reading: `readStructure` (NGL `autoLoad`, model 1, protein and nucleic-acid heavy atoms; other residues but water
  become `M.hets`, one per residue with its centre `x` and id `<rn>_<chain><resno>`, kinds in `M.hetKinds`). Copies of one molecule (`same`: ≥ 90 % identical residue names at shared residue numbers) share a
  hue from `HUES`; the first copy is darker, the last lighter (`c.col`, used when `S.pal` is 'mol'). Otherwise `chainCol` takes
  `PALS[S.pal]` (ShikaMol's lists; default 'pastel') by the chain's place in `M.prot`, greys left out when there is nucleic acid (`palList`). Default view `R0`: down the shortest principal axis,
  always right-handed (never a mirror image).
- Nucleic acids: `findDuplexes` — pairs by purine N1–pyrimidine N3 < 3.4 Å; the axis runs through paired C1′
  midpoints averaged over 11 bp; gaps of up to 3 nt do not break a helix. Unpaired stretches: thin tube.
  These axes are the "tube" style (`S.dnaSty`); the default 'helix' draws `m.strands` (a line through the P atoms,
  split at breaks > 9 Å, Catmull-Rom in 3D, pieces of one nucleotide, width `S.bbW`), `m.rungs` (C4′–C4′ per base pair)
  and `m.stubs` (C4′ → base-ring centre of unpaired nucleotides). SVG ids `<tag>_DNA_<chain>_<k>_<n>`, `<tag>_bp_<n>`.
- Drawing: `panelSVG` (painter's order by mean depth: beads, DNA in pieces of
  4 points whose fills overlap so the joints do not show); see-through DNA (`S.dnaA < 1`) keeps its depth: DNA pieces go in groups `<tag>_DNA[_n]` carrying the opacity, a piece joining the last
  group when no bead drawn since touches it on the page; outlines are cut into `<tag>_outlines[_n]` placed under each group (`colourEdges(list, tag, cuts)`).
  Outline colour `S.lineCol` one (default) | chain (each colour darkened); one = (`LINE_ONE`, dark grey), through `edgeCol`. The DNA's edge follows `S.lw` too: an under-stroke `w + 2·lw` for strands, `w + lw` for rungs, none at 0. Pinholes of background shut in within `HOLE` 4 Å (`enclosed`): `colourEdges` reads the background on a 0.5 Å grid; a patch of such points cut off from the open background is a hole, filled under everything (`<tag>_holes`, one path per colour, `E.holes`, also with no lines) with the colour that borders it most, and lines round it follow that colour (`holeAt`); a patch reaching the open background is a notch of the outer outline and gets its line.
  `svgText` puts the front view and, if `S.side`, the view turned 90° about the vertical axis (`sideOf`: the front's right side towards the viewer, same up, so both share heights and stay level; turned about the horizontal axis it wandered up and down) side by side. Units are Å.
- Beads (the only style: the outlined-shape style, with σ, tails and shading, was removed when the owner found the beads enough;
  `restore` drops its old settings; `S.beadR`): one flat disc per CA, every chain's discs sorted
  together by depth (the look of the turning preview, which the owner liked); runs of one chain share a group
  `<tag>_<chain>_<k>` carrying the fill. `S.beadSoft` > 0 (つなぎ, Å) joins them softly: `softBeads` cuts a chain
  into pieces of `PIECE` CA, each the outline of a sum of Gaussians (width = softness) over its beads and two neighbours
  each side, level set so a lone bead keeps `beadR`; pieces keep their own depth. Outlines (`S.lw`, slider in the Proteins section) only where the colour changes: `colourEdges` walks each
  disc's edge (or the soft piece's own spline) in 0.12 Å steps and keeps a step where the disc is on top just inside (`top`: last-drawn
  shape at a point, through a 4 Å grid; opaque DNA counts) and nothing or another colour just outside; kept runs are drawn as arcs (or
  polylines) on top of everything but see-through DNA, one path `<tag>_<chain>_line` per chain in `<tag>_outlines`. Runs under
  `MIN_EDGE` (1 Å) between chains are dropped (dots), but not against the background (the outer outline between two beads) or against DNA (`seen` gives 3; DNA counts in `top` along its strokes with the width drawn, edge included, so protein lines meet the DNA's edge).
  Stroking each run under its fills was tried: lines between runs of one chain.
- Cofactor marks: `hetMarks` (called at the end of `panelSVG`, drawn over every shape; groups `<tag>_ligands` →
  `<tag>_lig_<rn>` → one circle per residue). Per kind `S.het[rn]` {hide, col, label}; `HET_NOISE` kinds start hidden
  (`hetOn`); `S.hetShow`, `S.hetR` (radius, Å), `S.hetLab` (names, label keys `<tag>:h:<id>`). Symbol sets are not done.
- View and labels: `turn` (rotation about a screen axis), `hookSvg` (drag the drawing to turn it, a trackball: each move turns the view about the screen axis across it, Shift turns in the screen plane;
  `preview` draws CA beads, DNA strands and rungs on `#prev` in each panel's place (its group's screen matrix), hiding the panels; drag a label to move it, offsets in `S.lab`).
- Colour picker: `openPicker(anchor, current, cb)` (`#pop`, `COLORS` = ShikaMol's PyMOL named colours, recent colours shared
  with ShikaMol in localStorage `pdv_recent`, a #rrggbb field); swatch buttons `.sw` for chains, kinds of marks and DNA.
- Panel: `panel()`: `.glob` (whole figure: view, palette, outline, names) on top, then tabs `prot` / `na` / `het` (`.pane`,
  localStorage `shikaart_tab`), so many chains do not push the rest away. Legend: `legendSVG` (`S.legend`, beside the figure; chains in chain-ID order by `chainCmp`, as ShikaMol and ShikaPlot, while `chainCol` keeps the file's order for colours;
  group `legend` dragged as a whole with offset `S.lab.legend`; columns past 12 entries; chains with the same colour and name
  listed once; square = chain, band = DNA/RNA, disc = cofactor, each with its edge colour and width in the figure); `svgText` widens the viewBox to hold it wherever it is.
- "3D in ShikaMol" (`#b3d`): a PDB ID by `?pdb=`; a file (`M.src`, a Blob) through ShikaMol's `#shikaplot-open-structure`
  handshake, as ShikaPlot does. The loader is `openStructure`: a top-level `function open` replaced `window.open`.
- From ShikaMol ("ShikaArt で模式図にする", ShikaMol's `artSend`): opened at `#shikamol-art` (`molOpener`), posts
  `shikaart-ready`, gets `{pdb | file, name, R, chains: [{id, col, hide}]}`; `R` replaces `S.R` and the chain colours and hidden
  chains replace the saved ones (the point is to draw what was set up there). `openStructure` returns whether it loaded.
- Guide: `#empty` holds the steps and example buttons (`data-ex`, written in `texts()`); `#tips` (`tipsFill`, `tipsShow`) over the figure's lower
  left after a load until closed (localStorage `shikaart_tips` = off); `#bHelp` (?) clears that and shows them again.
- Export: `exportSvg`, `exportPng` (3× the nominal size, 12 px/Å).

## Testing

- Chromium and Playwright are installed: `require('playwright')`. Do not install them again.
- Write test scripts in the scratchpad, not in the repo.
- Serve ShikaMol and ShikaArt side by side so `../shikamol/ngl.js` resolves: put both checkouts under one folder as
  `shikamol/` and `shikaart/` and serve that folder with `python3 -m http.server`. Open `shikaart/?pdb=1KX5`.
- Test structures: 1KX5 (nucleosome, tails), 1TRO (four copies, two duplexes), 1DSZ. Download them with curl and
  answer `files.rcsb.org` requests with `page.route` if the browser cannot reach RCSB.
- Check that the script parses:
  ```bash
  node -e "const s=require('fs').readFileSync('index.html','utf8');[...s.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach(x=>new Function(x[1]))"
  ```

## Style

- Code comments in plain English, explaining why.
- The UI is Japanese with English through `L(ja, en)` (the language follows ShikaMol's setting `pdv_lang`).
- Keep everything in `index.html` (no build step). Ask the owner before adding a library.

## Plans (not started)

- Domains instead of whole chains (ranges set by hand or from ShikaMol), and tail ranges set by residue numbers.
- Symbol sets for the cofactor marks (cube, diamond, hexagons …; user SVGs); marks for damaged nucleotides; arrows and text for mechanism panels.
- Several states side by side (storyboard), from superposed structures.
- Licence: not chosen yet; ask the owner.
