# ShikaArt

[日本語](README.ja.md)

ShikaArt draws schematic, illustration-style figures of macromolecular assemblies from their coordinates —
for the mechanism figure at the end of a paper or the summary slide of a talk.
It belongs with [ShikaMol](https://github.com/strb-sho7/shikamol) (3D viewer and analysis) and
[ShikaPlot](https://github.com/strb-sho7/shikaplot) (2D interaction diagrams).

Every shape comes from the structure: there is no generated imagery, so a figure can be reproduced and described
in the Methods.

## Features

- **Input**: a PDB ID (fetched from RCSB) or a structure file (PDB, mmCIF, BinaryCIF; drag and drop works).
  Proteins and nucleic acids are drawn as shapes; cofactors, ligands and ions as marks.
- **Proteins as beads (the default) or as outlined shapes**: beads are one flat disc per Cα, all chains sorted by depth (size adjustable);
  the outline is drawn only where the colour changes (against the background, another chain or DNA), never between beads of one chain, and they can be joined softly to their neighbours (the joins slider); the abstraction settings below apply to the shapes.
- **Abstraction slider** (σ, 1–12 Å) with three presets:
  - ① Blob — close to the molecular surface,
  - ③ Illustration — smooth shapes,
  - ⑤ Schematic — simple blobs.
  Each chain is one outline: its silhouette on the screen (atoms as discs, holes filled), blurred by σ, and cut at the
  level that keeps the silhouette's area, so sizes stay true while detail goes. Fills are matte by default; gloss and
  shade can be switched on, and the older outline from the atom density can still be chosen.
- **Tails**: flexible terminal tails are part of the blob at ①, become lines (cross-fading at σ 2–3 Å) that get
  thinner and fainter, and disappear at ⑤. They can also be fixed as blob, lines or hidden.
- **DNA / RNA** as a double helix (each strand a line through its phosphates, one rung per base pair, a short
  stub for each unpaired base), or as a tube along the helix axis (base pairs found from the coordinates), with colour, width and
  opacity; unpaired stretches as a thinner tube.
- **Colours**: a palette as in ShikaMol (pastel by default, Okabe–Ito, ShikaMol's default), one colour per chain
  (greys are skipped when DNA or RNA, drawn in grey, is present), or one hue per molecule with the first copy darker
  and the last lighter; each chain can be recoloured, hidden and renamed, and "Clear own colours" goes back to the palette.
- **View**: drag the drawing to turn it, or use the 15° and 90° buttons; a second view turned 90° can be placed beside it.
- **Cofactors, ligands and ions**: a mark at the centre of each one, drawn over the shapes, with colour, size,
  name and visibility per kind (buffer components such as glycerol and sulfate start hidden). In the SVG each kind
  and each mark is a named group, so marks can be replaced by symbols by hand.
- **Labels** can be dragged.
- **Export**: SVG (one named path per chain, named groups for tails and DNA, for finishing in Illustrator or
  Inkscape) and PNG (12 px per Å).
- Settings are kept per structure in the browser. Japanese and English (shared with ShikaMol).

## Use

Open `index.html` next to a ShikaMol checkout (`../shikamol/ngl.js` is used to read structures), or the published
page once it is on GitHub Pages. `?pdb=1KX5` loads an entry directly.

## Acknowledgements

Structures are read with [NGL Viewer](https://github.com/nglviewer/ngl) (MIT licence), as in ShikaMol.
The idea of outlines that show the shape of a molecule is familiar from David Goodsell's illustrations and the
program *Illustrate* (Goodsell, Autin & Olson, *Structure* 27:1716–1720, 2019,
[doi:10.1016/j.str.2019.08.011](https://doi.org/10.1016/j.str.2019.08.011)); ShikaArt's drawing is its own.
