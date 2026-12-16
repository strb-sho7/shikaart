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

## How it works (map of index.html)

Sections start with `/* ----------` banners: `grep -n "^/\* ----------" index.html`.

- State: `M` (the molecule as read), `S` (settings; saved per structure name in localStorage
  `shikaart_layout:<name>`). Defaults in `DEF`.
- Reading: `readStructure` (NGL `autoLoad`, model 1, protein and nucleic-acid heavy atoms; other residues but water
  become `M.hets`, one per residue with its centre `x` and id `<rn>_<chain><resno>`, kinds in `M.hetKinds`). Copies of one molecule (`same`: ≥ 90 % identical residue names at shared residue numbers) share a
  hue from `HUES`; the first copy is darker, the last lighter (`c.col`, used when `S.pal` is 'mol'). Otherwise `chainCol` takes
  `PALS[S.pal]` (ShikaMol's lists; default 'pastel') by the chain's place in `M.prot`, greys left out when there is nucleic acid (`palList`). Default view `R0`: down the shortest principal axis,
  always right-handed (never a mirror image).
- Tails: `findCores` — the core of a chain is one continuous stretch that starts and ends with 10 crowded residues
  (CA with ≥ 14 CA neighbours within 12 Å, majority over 7). What lies beyond it at each end is a tail.
- Nucleic acids: `findDuplexes` — pairs by purine N1–pyrimidine N3 < 3.4 Å; the axis runs through paired C1′
  midpoints averaged over 11 bp; gaps of up to 3 nt do not break a helix. Unpaired stretches: thin tube.
  These axes are the "tube" style (`S.dnaSty`); the default 'helix' draws `m.strands` (a line through the P atoms,
  split at breaks > 9 Å, Catmull-Rom in 3D, pieces of one nucleotide, width `S.bbW`), `m.rungs` (C4′–C4′ per base pair)
  and `m.stubs` (C4′ → base-ring centre of unpaired nucleotides). SVG ids `<tag>_DNA_<chain>_<k>_<n>`, `<tag>_bp_<n>`.
- Outlines: `chainShape` — by default (`S.outl` 'sil') the chain's solid silhouette (`solidMask`: 2.4 Å discs on the
  frame's grid, holes filled, cached in `maskCache`; `poolMask` to the coarser grid) is blurred; the old way ('dens')
  splats the projected atoms (`box.g`, coarser for larger σ) and blurs them (`blur`); either is cut by `march` (marching squares) at the level that keeps the area of the chain's real silhouette
  (`silhouetteArea`: 2.4 Å discs, holes filled). Then `fair` (Taubin smoothing), `simplify` and `closedPath` (Catmull-Rom → Béziers).
- Abstraction: one value `S.sigma` (1–12 Å). Presets ① 1.2, ③ 5, ⑤ 10 Å (`PRESETS`). `tailStage` maps σ to the
  tail look in "auto": blob (< 2), cross-fade (2–3; the full shape fades under the trimmed one), lines that get
  thinner and fainter (3–10), none (≥ 10). `shadeOn`: the SVG filter `#soft` (specular light + inner shade), only when `S.shade` is 'soft';
  matte is the default (the owner found the relief fake; old 'auto' layouts are read as 'flat').
- Drawing: `panelSVG` (painter's order by mean depth: chains, tails just under their own chain, DNA in pieces of
  4 points whose fills overlap so the joints do not show); see-through DNA (`S.dnaA < 1`) is one group drawn last.
  `svgText` puts the front view and, if `S.side`, the view turned 90° (`sideOf`) side by side. Units are Å.
- Beads (`S.style` 'beads', the default since the owner preferred it; `S.beadR`): one flat disc per CA instead of the outline, every chain's discs sorted
  together by depth (the look of the turning preview, which the owner liked); runs of one chain share a group
  `<tag>_<chain>_<k>` carrying the fill. `S.beadSoft` > 0 (つなぎ, Å) joins them softly: `softBeads` cuts a chain
  into pieces of `PIECE` CA, each the outline of a sum of Gaussians (width = softness) over its beads and two neighbours
  each side, level set so a lone bead keeps `beadR`; pieces keep their own depth. Outlines (`S.lw`, slider in the Proteins section) only where the colour changes: `colourEdges` walks each
  disc's edge (or the soft piece's own spline) in 0.12 Å steps and keeps a step where the disc is on top just inside (`top`: last-drawn
  shape at a point, through a 4 Å grid; opaque DNA counts) and nothing or another colour just outside; kept runs are drawn as arcs (or
  polylines) on top of everything but see-through DNA, one path `<tag>_<chain>_line` per chain in `<tag>_outlines`. Runs under
  `MIN_EDGE` (1 Å) between chains are dropped (dots), but not against the background (the outer outline between two beads).
  Stroking each run under its fills was tried: lines between runs of one chain. σ, shading and tails do not apply (`#secAbs` hidden).
- Cofactor marks: `hetMarks` (called at the end of `panelSVG`, drawn over every shape; groups `<tag>_ligands` →
  `<tag>_lig_<rn>` → one circle per residue). Per kind `S.het[rn]` {hide, col, label}; `HET_NOISE` kinds start hidden
  (`hetOn`); `S.hetShow`, `S.hetR` (radius, Å), `S.hetLab` (names, label keys `<tag>:h:<id>`). Symbol sets are not done.
- View and labels: `turn` (rotation about a screen axis), `hookSvg` (drag the drawing to turn it, with a CA preview
  on `#prev`; drag a label to move it, offsets in `S.lab`).
- Panel: `panel()`; export: `exportSvg`, `exportPng` (3× the nominal size, 12 px/Å).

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

- Take the view from ShikaMol (the orientation set there), and a "ShikaArt" button in ShikaMol.
- Domains instead of whole chains (ranges set by hand or from ShikaMol), and tail ranges set by residue numbers.
- Symbol sets for the cofactor marks (cube, diamond, hexagons …; user SVGs); marks for damaged nucleotides; arrows and text for mechanism panels.
- Several states side by side (storyboard), from superposed structures.
- A better depth order where chains interleave (split chains, or clip where they cross).
- Licence: not chosen yet; ask the owner.
