# Plotter studio

A browser tool for making generative line art for pen plotters (AxiDraw, iDraw, NextDraw and similar). Tune sliders, preview the plot on paper, and export a millimetre-accurate SVG with one Inkscape layer per pen.

**Live:** https://adworetzky.github.io/plotter-studio/

## Generators

Patterns: flow field, ridgelines (with hidden-line removal), moiré rings, harmonograph, Truchet tiles, single-stroke lettering.

From a photo (upload or drag onto the sheet): stipple (dots or one continuous line), contours, squiggle, spiral, crosshatch.

## Plot tools

- Path ordering to cut pen-up travel, with an optional travel overlay
- Line simplification
- Up to 3 pens, split by alternating lines, bands, regions or layer
- Ink preview on white, cream, kraft or black paper
- Stroke count, ink length, travel and plot-time estimate including pen swaps
- Seeds, presets, saved setups, undo and redo

## Exported SVG

Units are millimetres and each pen is an Inkscape layer named `1-pen1`, `2-pen2` and so on, so it works with the AxiDraw Inkscape extension (plot by layer), vpype and Saxi.

## Running locally

It is one self-contained `index.html` with no build step. Open it in a browser, or serve the folder with any static server.
