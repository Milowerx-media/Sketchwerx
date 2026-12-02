# Sketchwerx Studio v1.9

Sketchwerx is a browser-based digital illustration and storyboarding application built for iPad and desktop workflows. It combines Storyboard Pro and Sketchbook Pro ergonomics with a dockable full-color **Tools** bar, **Light Table** tracing mode, multi-select drag-and-drop **Layers**, a 1-inch movable **Brush Puck**, a double-click **Brush Properties** dialog, flicker-free color selection, line-expand flood fills, stage-linked swatches, and a 16-point bicubic warp lattice.

## What's New in v1.9

* **Optional Light Table Mode (`L`)**: Toggle the **Light Table** button in the top bar (or radial marking menu) to view your currently active drawing layer at **100% opacity** while automatically dimming all other visible layers to **50% opacity** until turned off.
* **Multi-Select, Duplicate, Delete & Drag-and-Drop Layers**:
  * **Duplicate (`Dupe` / `Ctrl+J`) & Delete (`Delete`)**: Duplicate or delete individual layers or multi-selected groups from the Layers panel header or per-layer icons.
  * **Shift+Click Multi-Select**: Hold `Shift` and click across layers to select a contiguous range for batch duplication, deletion, or reordering.
  * **Drag-and-Drop Layer Reordering**: Drag any single layer or multi-selected layer group above or below another layer in the stack.
* **Dockable & Full-Color Tools Toolbar**: Restored to the **left side** by default with vibrant, color-graded custom SVG icons across all 19 tools. Drag the **Tools** header to float it anywhere on screen or snap-dock it to the **Left (`L`)**, **Right (`R`)**, **Top (`T`)**, or **Bottom (`B`)** edge.
* **1-Inch Movable Teardrop Brush Puck (`96×96 px`)**: Swipe left or right across the recessed center disc with your stylus/brush to decrease or increase the active brush size smoothly, or drag the top-right grip dot to reposition the puck anywhere.
* **Double-Click Brush Properties Window**: Double-click any drawing tool icon (or double-tap on iPad) to configure **Tip Shape** (*Circle*, *Diamond*, *Square*), **Max/Min Size**, **Roundness & Angle**, **Hardness**, **Spacing**, **Count**, **Smoothing**, **Transparency**, and **Spatter & Halo**.

## GitHub Pages Deployment

1. Upload `index.html` and `README.md` to the root of your `sketchwerx` GitHub repository.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. Open `https://<username>.github.io/sketchwerx/` in Safari on your iPad (or use **Share > Add to Home Screen**).

## Keyboard Shortcuts

* **`L`**: Toggle **Light Table** mode (active layer 100%, all other layers 50%)
* **`P` / `B` / `A` / `E`**: Switch to Graphite Pencil, Graphite-Airbrush, Soft Airbrush, or Soft Kneaded Eraser
* **Double-Click Any Drawing Tool**: Open the full **Brush Properties** window
* **`G` / `W` / `Shift+W` / `I`**: Switch to Paint Bucket Fill, Magic Wand, Select by Color, or Eyedropper
* **`[` / `]`** (or swipe left/right on the **1" Brush Puck**): Decrease or increase active tool size
* **`Ctrl/Cmd + J`**: Duplicate selected layer(s)
* **`Shift` (while drawing)**: Snap stroke to a straight line
* **`M`**: Cycle mirror symmetry (*Off*, *Vertical*, *Horizontal*, *Quad*)
* **`Ctrl/Cmd + T`**: Enter 16-Point Warp (`Enter` to apply, `Esc` to cancel)
* **`Ctrl/Cmd + Z` / `Ctrl/Cmd + Y`**: Undo / Redo
* **`Space` + Drag**: Pan stage
* **`1` / `2`**: Zoom out / Zoom in