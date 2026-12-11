# Sketchwerx Studio v2.6

A single-file, zero-dependency HTML5 digital illustration, vector inking, storyboarding, and 2D animation studio built for desktop browsers and **iPad + Apple Pencil**.

---

## What's New in v2.6
- **AI Upscale (Upscalewerx):** **File → AI Upscale Artwork (2x / 4x)…** sends your flattened drawing to a built-in ESRGAN upscaler that runs on your device (nothing is uploaded). Pick **Fast**, **Balanced**, or **Max detail**, compare before/after with a slider, blend with **AI strength**, then **Save PNG** or **Open in Sketchwerx** as a new canvas (up to 4096 px a side). Also works on its own at `upscale.html`. Needs an internet connection the first time to load the AI library; the model files live in `models/`.
- **Storyboard Pro / SketchBook Pro Smooth Stroke Engine:**
  - **Solid-Center → Smooth Zero-Opacity Falloff:** Replaced stepped halo/spatter dabs with a spacing-compensated continuous bell-curve radial falloff so the centerline reaches rich solid opacity while the sides drift smoothly down to `0%` with zero beading or dark outer rings.
  - **Quadratic Midpoint Splines & Arc-Length Spacing:** Tight uniform spacing (`3.5%–6.5%`) with quadratic curve interpolation for silky, bead-free curves.
  - **Per-Stroke Opacity Buffer & World-Aligned Additive Paper Tooth:** Caps single-stroke max opacity cleanly with zero blotchy self-intersections and applies canvas-aligned fine paper grain (`scale 8`) that shows tooth on light strokes/feathered edges and fills in smoothly under pressure.
  - **Matched Storyboard Pro Presets:** **`SBPro Texture Brush` (`B`)** matches your Storyboard Pro `Brush 1` & `Texture 1–14` sizes (`5`–`61px`, `13.7%` min size, `0.3/5` soft core, `75.3%` max stroke opacity, aligned paper tooth), and **`Solid Brush / Sharpie Ink` (`K`)** includes **`Solid Brush 1`** (`5px`, `20%` min size, `5/5` crisp edge).
- **Slim Studio Workspace Layout:**
  - **Drag-to-Dock Slim Tools Rack:** Grab the `⋮⋮ TOOLS` handle and drag to any screen edge (left, right, top, or bottom) to dock with a live glow preview—no wasted toolbar margin.
  - **Aligned Slim Right Column:** **Layers → Tool Properties → Color Editor** stack cleanly along the right edge (`256px` wide) to maximize drawing real estate.
  - **Streamlined Layers Panel:** Layer actions (`Dupe`, `Merge`, `Clear`, `Del`) live in a top-right pull-down menu (`▾`), and new layer creation (`+ BMP`, `+ VEC`, `+ REF`) sits in a compact footer bar at the bottom of the palette.
  - **Dockable Tabbed Palettes:** Drag **Layers**, **Tool Properties**, or **Color Editor** onto one another to merge into tabs; drag a tab out (or tap `↗`) to undock again.
- **One-Click Animation ↔ Drawing Mode Switch:** Toggle seamlessly between **🎬 Anim Mode** and **✏ Draw Mode** from the top bar, `File` menu, or timeline header (`✏ Draw`).
- **Perspective Guides HUD & Full Tool-Exit Hardening:**
  - Added a bottom-center **Guides HUD** (`✓ Keep & Draw` / `✕ Hide & Exit` / `⌖ Snap`) matching Warp and Free Transform.
  - Re-clicking **Guides** (`D`), **Warp**, or **Free Transform** toggles them off cleanly; tapping **`⌖ Snap`** off on iPad hides guides cleanly; **`Esc`** dismisses all active tools, overlays, selections, and modals; fixed `Shift` straight-line preview release, vector-tool bitmap guard, and iPad `pointercancel` cleanup.

---

## Live Demo / GitHub Pages Setup

Because Sketchwerx Studio is completely self-contained in `index.html`, you can run it anywhere:

1. **Local:** Double-click `index.html` in any modern browser (Chrome, Safari, Edge, Firefox).
2. **GitHub Pages (recommended for iPad):**
   - Upload `index.html` and `README.md` to the root of your GitHub repository.
   - Open your repo → **Settings → Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch** (`main`, `/ (root)`) and click **Save**.
   - Open your published `https://<username>.github.io/<repo>/` URL in Safari on iPad.
   - *(Optional)* Tap **Share → Add to Home Screen** on iPad to launch Sketchwerx full-screen like a native app.

---

## Key Features

### Drawing, Brushes & Color
- **12 Brush & Eraser Engines:** Graphite Pencil (`P`), Graphite-Airbrush (`B`), Tapering Sharpie Ink Pen (`K`), Soft Airbrush (`A`), Chisel Calligrapher (`C`), Technical Ink Pen (`T`), Sable Round Brush (`R`), Sumi Ink Brush (`S`), Fountain Nib Pen (`F`), **Real-Time Wet Smudge / Blender (`U`)**, Hard Block Eraser (`Shift+E`), and Soft Kneaded Eraser (`E`).
- **Full Brush Properties Modal:** Double-click any brush icon (or click `⚙ Edit`) to tune tip shape (`Circle`, `Diamond`, `Square`), pressure curve gamma, roundness/angle, core hardness, spacing, stabilizer, spatter, halo, and save custom presets.
- **Drag-to-Dock Toolbar & Dockable Tabbed Palettes:** Drag the `⋮⋮ TOOLS` rack to any edge (L/R/T/B), or drop **Layers**, **Tool Properties**, and **Color Editor** onto one another to combine them into tabs.
- **1-Inch Teardrop Brush Puck:** Scrub left/right across the floating puck to resize your brush on the fly, or drag its grip dot to reposition it.
- **Color Wheel & Stage-Linked Swatches:** Drawn colors auto-link to your swatch palette with real-time **Hue / Saturation / Lightness** adjustments across linked swatches or active selections, plus Swatch JSON import/export.
- **Live Symmetry & Perspective/Ruler Guides:** Cycle **Off / Vertical / Horizontal / Quad** symmetry (`M`) on both Bitmap and Vector layers, plus **1-, 2-, and 3-Point Perspective**, **Resizable Ellipse**, and **Straight Ruler** guides (`D`) with magnetic snapping and one-click **Keep & Draw** / **Hide & Exit**.

### Hybrid Bitmap + Vector Ink Layers
- **Bitmap & Vector Ink Layers:** Mix raster sketch/color layers with editable variable-width **Vector Ink** layers.
- **Flash / Animate-Style Vector Select & Curve Bow (`J` / `Shift+V`):**
  - Hover any vector line or straight shape edge to reveal the **bowed-curve icon (`⌒`)** and drag to bend curves smoothly (with auto-subdivision for straight lines & rectangles).
  - Hover corners/endpoints for the **corner icon (`∟`)** to move vertices cleanly, or hold **`Alt`** to move an entire stroke.
- **Vector Spine/Node Editor (`V`), Width Sculptor (`Q`), & Overhang Cutter (`X`):** Reshape spine nodes, locally swell/pinch stroke weights, swipe-trim crossing ink tails, and export true variable-width **`.svg`** ink layers.
- **Layer Alpha Lock (`α`) & Non-Destructive Clipping Masks (`↳ Clip Below`):** Lock transparency for clean shading inside flat fills, or clip single/chained layers (including `Multiply` blend mode) to the base layer beneath them.
- **Comic Helpers:** **Vector-Aware Paint Bucket (`G`)** (tucks fills under vector line art), **Blue-Line Rough Tint**, **Auto-Flat Regions Under Ink**, **Light Table Mode (`L`)**, **Horizontal Flip View (`H`)**, and **Import Reference Art (`Ctrl+Shift+I`)**.

### Selection, Transform & Warp
- **Selection Tools:** **Marquee Select (`Shift+R` — Rect / Ellipse)**, **Freehand Lasso (`Shift+L`)**, **Magic Wand (`W`)**, and **Select by Color (`Shift+W`)** with Replace / Add (`Shift`) / Subtract (`Alt`), **Select All (`Ctrl+A`)**, **Invert**, and **Deselect (`Ctrl+D` / `Esc`)**. Painting, smudging, erasing, filling, and `Delete` all respect your active selection.
- **Move / Free Transform (`Shift+T`):** Move, Scale (with aspect lock), Rotate (`Shift` snaps 15°), and Flip H/V on active selections, Bitmap layers, or Vector layers (losslessly transforming vector points & widths).
- **Copy / Cut / Paste (`Ctrl+C` / `Ctrl+X` / `Ctrl+V`):** Pasted artwork drops straight into a live Free Transform box.
- **16-Point Bicubic Warp Lattice (`Ctrl+T`):** 4×4 mesh warp, Perspective, Skew, Flop H/V, and draggable Center Pivot.

### Storyboard Pro–Style Animation Timeline & Audio Scrubbing
- **Timeline Workspace (`🎬 Anim Mode` ↔ `✏ Draw Mode`):**
  - **Timecode Sidebar:** Live `HH:MM:SS:FF` playhead timecode & total duration, `Scene` / `Panel` counters, active duration readout, and quick `‹ + ›` panel controls.
  - **Storyboard Panels (Default `2f` on 2s):** Live thumbnails, `S01·P01` scene/panel numbering, `+ Panel`, `Dup`, `+ Scene`, `Del`, **12 / 24 / 30 fps**, zoomable ruler, and **Red/Green Dual-Tint Onion Skin**.
  - **Tactile Split-Edge Retiming (`◂▸`):** Drag the split between any two panels to roll-retime them **without sliding downstream frames** by default (toggle **`Ripple`** or hold **`Shift`** to push later frames).
  - **Shift Multi-Select & Right-Click Retime:** `Shift+Click` multiple panels and **right-click** any panel or split edge to type an exact frame count or duration in seconds for one or all selected panels at once.
- **Universal Audio Import (`.aiff`, `.aif`, `.wav`, `.mp3`) & Live Scrubbing:**
  - Click **`🎵 Audio`**, click **`+`** on any audio track (`A1`, `A2`, ...), or **drag & drop** audio files directly onto the timeline.
  - Includes a built-in pure-JS **AIFF / AIFC decoder** alongside native WAV/MP3 decoding, live waveform rendering, track mute/lock, and horizontal clip dragging.
  - **Slow & Reverse Audio Scrubbing (`🔊 Scrub`):** Drag the red playhead slowly forward or backward across the ruler—or step frame-by-frame with **`,` / `.`** (`◂1f` / `1f▸`)—to hear stretched slow audio for accurate lip-sync and timing hits.

---

## iPad & Apple Pencil Tips
- **Palm Rejection (`Shift+P`)** is ON by default: single-finger and palm touches are ignored while **Apple Pencil** (and desktop mouse/trackpad) draw normally.
- **Two-finger pinch & drag** pans and zooms the canvas smoothly even with Palm Rejection enabled.
- **Right-click** on the canvas opens the **8-sector Maya-style Radial Marking Menu**; **Right-click** on a timeline panel opens the **Retime** dialog.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `P` / `B` / `K` / `A` / `C` / `T` / `R` / `S` / `F` | Brushes & Pens |
| `U` | Wet Smudge / Blender |
| `E` / `Shift+E` | Soft Eraser / Hard Block Eraser |
| `J` or `Shift+V` | Vector Select & Curve Bow (Flash/Animate) |
| `V` / `Q` / `X` | Vector Node Editor / Width Sculptor / Overhang Cutter |
| `D` / `O` / `Y` | Perspective & Ruler Guides (toggle) / Circle / Square |
| `G` / `I` | Paint Bucket / Eyedropper |
| `Shift+R` / `Shift+L` / `W` / `Shift+W` | Marquee / Lasso / Magic Wand / Select by Color |
| `Shift+T` / `Ctrl+T` | Move & Free Transform / 16-Point Warp |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `Ctrl+A` / `Ctrl+D` / `Del` | Select All / Deselect / Clear Selection or Layer |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `[` / `]` | Decrease / Increase Brush Size |
| `Space + Drag` / `1` / `2` | Pan / Zoom Out / Zoom In |
| `L` / `H` / `M` / `Shift+P` | Light Table / Flip View / Symmetry / Palm Reject |
| `,` / `.` / `Home` | Step Timeline Back 1f / Forward 1f / Jump to Start |
| `Enter` / `Esc` | Apply Active Tool (Warp/Transform/Keep Guides) / Cancel & Hide Active Tool, Selection, or Modal |
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | New Canvas / Open Project / Save PNG |
