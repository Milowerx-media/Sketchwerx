# Sketchwerx Studio v1.7

Sketchwerx is a browser-based digital illustration and storyboarding application built for iPad and desktop workflows. It combines Storyboard Pro and Sketchbook Pro ergonomics with a unified responsive **Tools** toolbar, a double-click **Brush Properties** dialog, flicker-free color selection, line-expand flood fills, stage-linked swatches, and a 16-point bicubic warp lattice.

## What's New in v1.7

* **Unified Responsive Tools Toolbar**: Combined all 14 drawing/eraser tools and all 5 utility tools (Paint Bucket Fill, Magic Wand, Select by Color, 16-Point Warp, and Eyedropper) into a single **Tools** toolbar. Whenever the screen height isn't tall enough to fit every tool vertically, the toolbar dynamically expands into a second (or multi-column) row and shifts the Layers island cleanly beside it.
* **Double-Click Brush Properties Modal Window**: Double-clicking any drawing tool icon in the toolbar (or double-tapping on iPad) opens the full **Brush Properties** window with **Tip** (Circle, Diamond, Square shapes, Maximum/Minimum Size, live Roundness & Angle preview, Hardness, Spacing, and Stamp Count), **Smoothing**, **Transparency**, and **Spatter & Halo** tabs.
* **Flicker-Free Magic Wand & Select by Color**: Rebuilds the selection overlay smoothly in-place and locks the selection seed so tapping or dragging Tolerance never flickers.
* **Swatch Import, Save, Delete & Export + Live Stage Link**: Save custom swatches, export or import `.json` palettes, and tweak Hue, Saturation, or Lightness/Darkness in real time across the stage.
* **Paint Bucket Line Edge Expand**: Grows fill color underneath soft anti-aliased line edges so there is no white feathered gap where fill meets line art.

## GitHub Pages Deployment

1. Upload `index.html` and `README.md` to the root of your `sketchwerx` GitHub repository.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. Open `https://<username>.github.io/sketchwerx/` in Safari on your iPad (or use **Share > Add to Home Screen**).

## Keyboard Shortcuts

* **`P` / `B` / `A` / `E`**: Switch to Graphite Pencil, Graphite-Airbrush, Soft Airbrush, or Soft Kneaded Eraser
* **Double-Click Any Drawing Tool**: Open the full **Brush Properties** window
* **`G` / `W` / `Shift+W` / `I`**: Switch to Paint Bucket Fill, Magic Wand, Select by Color, or Eyedropper
* **`[` / `]`**: Decrease or increase active tool size
* **`Shift` (while drawing)**: Snap stroke to a straight line
* **`M`**: Cycle mirror symmetry (*Off*, *Vertical*, *Horizontal*, *Quad*)
* **`Ctrl/Cmd + T`**: Enter 16-Point Warp (`Enter` to apply, `Esc` to cancel)
* **`Ctrl/Cmd + Z` / `Ctrl/Cmd + Y`**: Undo / Redo
* **`Space` + Drag**: Pan stage
* **`1` / `2`**: Zoom out / Zoom in