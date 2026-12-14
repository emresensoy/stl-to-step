# STL → STEP Converter

[![CI](https://github.com/emresensoy/stl-to-step/actions/workflows/ci.yml/badge.svg)](https://github.com/emresensoy/stl-to-step/actions/workflows/ci.yml)

A fully client-side STL → STEP converter that runs entirely in your browser. **Your file is never uploaded to any server** — parsing and conversion happen locally in JavaScript.

**Live demo:** https://emresensoy.github.io/stl-to-step/

![Turkish flag](https://img.shields.io/badge/made%20in-T%C3%BCrkiye-E30A17) ![License: MIT](https://img.shields.io/badge/license-MIT-0d7c86)

## Features

- **Upload STL** (ASCII *and* binary), drag & drop or click to browse
- **Live 3D preview** (drag to rotate) — theme-aware, no external 3D library
- Converts the triangle mesh into a valid **faceted (tessellated) B-rep** STEP file (ISO 10303, AP214)
- Shared vertex/edge stitching → **manifold solid** or **open shell** output
- **Triangle reduction (simplify)** via vertex clustering — shrink dense meshes and file size with a slider
- Unit selection: millimetre / metre / centimetre / inch
- Light & dark theme (follows your OS preference)
- **No dependencies, no build step** — a single `index.html` file

## How it works

STL is only a triangle mesh; STEP expects a solid/surface (B-rep) model. This tool turns each triangle
into a planar face and stitches neighbouring triangles along shared vertices and edges to produce a valid
STEP file. Duplicate vertices are merged, edges are shared between adjacent faces (`ORIENTED_EDGE` with the
correct `.T.`/`.F.` orientation), and the faces are wrapped in a `CLOSED_SHELL` → `MANIFOLD_SOLID_BREP` →
`ADVANCED_BREP_SHAPE_REPRESENTATION`. The result opens in FreeCAD, Fusion 360, SolidWorks and similar CAD
programs.

> **Note:** This is a mesh-to-B-rep conversion, **not** reverse engineering. You get triangular facets, not
> clean analytic surfaces (planes, cylinders, fillets). For a truly clean solid you still need a CAD tool's
> reverse-engineering / ScanTo3D workflow.

### Triangle reduction

Very dense meshes produce very large STEP files (hundreds of MB). The **Reduce triangle count** option uses
**vertex clustering**: the model is divided into a 3D grid, all vertices in a cell collapse to a single
averaged point, and triangles that degenerate as a result are dropped. The slider controls grid resolution —
left = coarser (fewer triangles, smaller file), right = more detail. The preview and stats update live.

## Usage

1. Open the [live page](https://emresensoy.github.io/stl-to-step/) (or `index.html` locally).
2. Drag in an STL file.
3. *(Optional)* enable **Reduce triangle count** and adjust the slider.
4. Pick solid type and unit, click **Convert to STEP**, then **Download (.step)**.

## Run locally

No server or build needed — just open the file:

```bash
git clone https://github.com/emresensoy/stl-to-step.git
cd stl-to-step
# then open index.html in any browser
```

## Tech

- Vanilla HTML/CSS/JavaScript, single file
- Custom binary + ASCII STL parser
- Custom STEP (ISO 10303-21, AP214) writer
- Canvas 2D painter's-algorithm 3D preview (no WebGL / Three.js)

## License

[MIT](LICENSE) — free and open source. Contributions and issues welcome.
