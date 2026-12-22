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
  Proteins are drawn as beads, nucleic acids as double helices; cofactors, ligands and ions as marks.
- **Proteins as beads**: one flat disc per Cα, the discs of all chains sorted by depth; the size can be changed and
  neighbouring beads can be joined softly (the joins slider). The outline is drawn only where the colour changes
  (against the background, another chain or DNA), never between beads of one chain (its width can be changed; 0 hides it).
  The older outlined-shape style (abstraction σ, tails, shading) has been removed.
- **DNA / RNA** as a double helix (each strand a line through its phosphates, one rung per base pair, a short
  stub for each unpaired base), or as a tube along the helix axis (base pairs found from the coordinates), with colour, width and
  opacity; unpaired stretches as a thinner tube.
- **Colours**: a palette as in ShikaMol (pastel by default, Okabe–Ito, ShikaMol's default), one colour per chain
  (greys are skipped when DNA or RNA, drawn in grey, is present), or one hue per molecule with the first copy darker
  and the last lighter; each chain can be recoloured, hidden and renamed, and "Clear own colours" goes back to the palette.
  Colours are picked from the same swatches as in ShikaMol (PyMOL's named colours, recent colours, or a #rrggbb value).
- **View**: drag the drawing to turn it (it turns like a trackball, Shift + drag turns in the plane of the screen; the preview while turning stays in place and shows the double helix), or use the 15° and 90° buttons; a second view turned 90° about the vertical axis (its right side towards you) can be placed beside it, at the same height as the first.
- **Cofactors, ligands and ions**: a mark at the centre of each one, drawn over the shapes, with colour, size,
  name and visibility per kind (buffer components such as glycerol and sulfate start hidden). In the SVG each kind
  and each mark is a named group, so marks can be replaced by symbols by hand.
- **Names**: written on the molecules, or as a legend beside the figure (both can be on): a square for a chain (in chain-ID order, as in ShikaMol and ShikaPlot), a band for DNA/RNA, a disc for a
  cofactor mark, each with the edge it has in the figure;
  the legend wraps into columns past 12 entries and lists DNA/RNA and the cofactor marks shown. Names and the legend can be dragged.
- **Outline width**: shared by proteins and DNA; 0 draws no lines.
- **Outline colour**: one dark grey (default) or each colour darkened. See-through DNA keeps its place in depth (proteins in front of it stay in front).
- **Guide**: the first screen lists the steps with two examples (1KX5, 1TRO); tips on handling the figure sit at its lower left
  (× closes them, ? in the header brings them back).
- **Control panel**: settings for the whole figure (view, colours, outline, names) on top; proteins, DNA/RNA and cofactors in tabs.
- **From ShikaMol**: "Schematic in ShikaArt" in ShikaMol (View & export tab, image export) opens the structure here in
  ShikaMol's orientation, with its chain colours and hidden chains.
- **3D in ShikaMol** opens the structure in ShikaMol in a new tab (a PDB ID by address, a file from the computer handed over).
- **Export**: SVG (named groups per chain, one outline path per chain, named groups for DNA, for finishing in Illustrator or
  Inkscape) and PNG (12 px per Å).
- Settings are kept per structure in the browser. Japanese and English (shared with ShikaMol).

## Use

Open `index.html` next to a ShikaMol checkout (`../shikamol/ngl.js` is used to read structures), or the published
page once it is on GitHub Pages. `?pdb=1KX5` loads an entry directly.

## Acknowledgements

Structures are read with [NGL Viewer](https://github.com/nglviewer/ngl) (MIT licence), as in ShikaMol.
The idea of flat discs with outlines where molecules meet is familiar from David Goodsell's illustrations and the
program *Illustrate* (Goodsell, Autin & Olson, *Structure* 27:1716–1720, 2019,
[doi:10.1016/j.str.2019.08.011](https://doi.org/10.1016/j.str.2019.08.011)); ShikaArt's drawing is its own.
