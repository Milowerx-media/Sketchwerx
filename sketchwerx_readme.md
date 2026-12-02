# Sketchwerx Studio

Sketchwerx is a browser-based digital illustration and storyboarding application built for iPad and desktop workflows. It combines the layout of Storyboard Pro and Sketchbook Pro with a soft graphite-airbrush hybrid brush engine, modular floating panels, and a 16-point bicubic warp transform tool.

## Features

- **Soft Graphite-Airbrush Hybrid Brush Engine**: Produces strokes with a dense dark center core, smooth radial airbrush halo, and outward micro-spatter without harsh paper grain. Includes Apple Pencil pressure sensitivity, velocity taper, stabilization, and straight-line snapping (`Shift`).
- **Storyboard Pro Brush Panel**: Displays the active brush dab thumbnail, live S-curve stroke preview, expandable dynamics drawer (*Core Darkness*, *Outward Spatter*, *Airbrush Halo*, *Flow*, and *Stabilizer*), *Maximum Size* slider with numeric spinner controls, and a customizable preset grid.
- **Modular Floating Islands**: Draggable and collapsible panels for **Tools** (with full-color illustrated icons and rollover tooltips), **Layers**, **Brush Properties**, and **Color Editor** (Hue ring + Saturation/Value square), plus a bottom-left **Quarter Lagoon** and draggable **Brush Puck** (drag horizontally for Size, vertically for Flow).
- **Bottom-of-Stack Reference Art Import**: Import reference images via the **File** menu, top bar, **Layers** island, radial menu, or drag-and-drop. Reference art automatically lands on a new locked `REF` layer at the bottom of the layer stack at 65% opacity for immediate tracing.
- **16-Point Bicubic Warp Lattice (`Ctrl/Cmd+T`)**: Deform artwork on the active layer using a 4x4 Bezier control grid with **16-Pt Warp**, **Perspective**, **Skew**, **Flop H**, **Flop V**, and a draggable **Center Pivot** with **Pivot Bias** weighting.
- **Maya-Style 8-Sector Radial Marking Menu**: Right-click anywhere on the stage to open a quick radial menu for switching tools, importing reference art, toggling symmetry, or triggering Undo/Redo.
- **Multi-Touch & Desktop Navigation**: Supports two-finger pinch-to-zoom and pan on iPad, mouse wheel zoom, `Space` + drag panning, and `1` / `2` zoom shortcuts.

## GitHub Pages Deployment

1. Upload `index.html` and `README.md` to the root of your `sketchwerx` GitHub repository.
2. Open your repository **Settings** and select **Pages** from the left sidebar.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select the `main` branch and `/ (root)` folder, and click **Save**.
4. Open your published `https://<username>.github.io/sketchwerx/` link in Safari on your iPad (or tap **Share > Add to Home Screen** to launch it like a native app).

## Keyboard Shortcuts

- **`B` / `E` / `I`**: Switch to Brush, Eraser, or Eyedropper
- **`[` / `]`**: Decrease or increase brush size
- **`Shift` (while drawing)**: Snap to a straight line
- **`M`**: Cycle mirror symmetry (*Off*, *Vertical*, *Horizontal*, *Quad*)
- **`Ctrl/Cmd + T`**: Enter 16-Point Warp (`Enter` to apply, `Esc` to cancel)
- **`Ctrl/Cmd + Shift + I`**: Import Reference Art to bottom of layer stack
- **`Ctrl/Cmd + Z` / `Ctrl/Cmd + Y`**: Undo / Redo
- **`Space` + Drag**: Pan canvas stage
- **`1` / `2`**: Zoom out / Zoom in