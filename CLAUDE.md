# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

Art Helper: a small desktop tool for preparing drawings, with three modes in
one window. (It began as "Raster Lines" when grid mode was all there was, hence the
old name in commits before the rename.)

- **Grid mode** — load a photo, overlay a regular grid ("raster") of coloured
  lines, save a copy with the grid baked in. Replaces doing the same job by
  hand in GIMP before drawing a subject.
- **Compose mode** — plan a new picture: pick the final frame size, place a
  photo in it, block areas out with hollow rectangles and circles, and move /
  scale everything until the composition works.
- **Scan mode** — take a hand-held photo of a finished drawing and turn it
  into a clean image for the website: find the sheet, fix the perspective,
  crop, even out paper white and ink black. It began as the stand-alone
  OpenCV script `wobbly_fix.py` and was ported into the package.

Single user, single developer. Keep it simple — no packaging, no plugin system,
no config files.

## Layout

- [art_helper.py](art_helper.py) — launcher, nothing else. Keeps
  `python art_helper.py` and [run.bat](run.bat) working.
- [arthelper/](arthelper/) — the program, split so the maths can be
  imported without a display:
  - [common.py](arthelper/common.py) — file types, colours, the backdrop,
    `script_dir()`, `load_image()`.
  - [grid.py](arthelper/grid.py) — pure grid maths: `spacing_options`,
    `default_spacing`, `grid_positions`, `cell_at`, `subdivision_lines`,
    `draw_grid`.
  - [compose.py](arthelper/compose.py) — pure composition maths and data:
    `parse_frame_size`, `fit_scale`, `Item` with its `Placement` / `Shape` /
    `Background` subclasses, `shape_mask`, `render_composition`, `flatten`.
  - [scan.py](arthelper/scan.py) — pure scan clean-up (Pillow + numpy):
    `min_filter` / `max_filter`, `detect_corners`, `straighten`,
    `measure_paper` / `measure_black` / `correct_tones`, and the
    `clean_scan` / `clean_folder` drivers taking a `ScanSettings`.
  - [view.py](arthelper/view.py) — `CanvasView(ttk.Frame)`, the shared
    sidebar + canvas: zoom, pan, the throttled redraw, the coordinate helpers
    and the deferred fit, plus `show_image()`, which draws the visible crop
    of an image. Subclasses supply `content_size()` (the world they live in) and
    `render()` — `draw()` belongs to the base, which uses it to honour a
    pending fit first.
  - [grid_mode.py](arthelper/grid_mode.py) /
    [compose_mode.py](arthelper/compose_mode.py) /
    [scan_mode.py](arthelper/scan_mode.py) — one `CanvasView` subclass
    each: the sidebar, the event handling and the drawing for that mode.
  - [logo.py](arthelper/logo.py) — pure logo drawing (Pillow + numpy, no
    tkinter): `LogoAnimation.frame(t)`, `render_logo`, `render_icon`, the
    timeline constants and the `Layout` dataclass holding every position.
  - [splash.py](arthelper/splash.py) — `Splash(tk.Toplevel)` /
    `play_splash()`, the borderless start-up window that plays the
    animation and returns the mode button the user picks, and `set_app_icon()`.
  - [assets/](arthelper/assets/) — the two bundled OFL fonts (Pinyon Script
    for "Art", VT323 for "helper") with their licence texts.
  - [app.py](arthelper/app.py) — `ArtHelperApp(tk.Tk)`, the shell: the mode
    switch across the top (driven by the `MODES` table), every mode frame
    built up front and `pack`/`pack_forget`-ed as the mode changes, the
    shared "open a photo" action that hands the image to all of them, and
    `main()`.
  - [smoke.py](arthelper/smoke.py) — the release check: with
    `ART_HELPER_SMOKE_TEST=<seconds>` set, `main()` skips the splash and the
    photo dialog and runs this instead (every mode on a made-up photo, a
    scan clean-up, then quit; any error means exit 1).
- [build_tools/Release/](build_tools/Release/) — `build_release.py <version>`
  builds `release/ArtHelper-<version>-windows.zip` (PyInstaller one-folder,
  windowed, in its own `.venv` there) and smoke-tests the exe.
  [.github/workflows/release.yml](.github/workflows/release.yml) runs it when a
  tag `v*` is pushed and publishes the zip as a GitHub release. The
  `make-release` skill has the steps; only the latest release is kept.
- [requirements.txt](requirements.txt) — Pillow and numpy; tkinter ships with
  Python. numpy came in with scan mode; OpenCV was deliberately left out.
- `.venv/` — local virtual environment (git-ignored).
- `examples/screenshot.png` — the README screenshot. `.gitignore` excludes
  `*.png` but re-includes `examples/*.png`; regenerate it by driving
  `ArtHelperApp` and grabbing `winfo_rootx/rooty/width/height` with
  `PIL.ImageGrab`.

## Running

```powershell
.venv\Scripts\python.exe art_helper.py
```

Or double-click [run.bat](run.bat).

## Key design decisions

- **The preview draws the grid as Tk canvas line items, not baked pixels.**
  Baking a 2 px line into a downscaled preview makes it disappear; canvas lines
  are clamped to a minimum width of 1 px so the grid stays visible at any zoom.
  Saving uses `draw_grid()` on the full-resolution image instead, so the output
  is exact even though it is not pixel-identical to a zoomed-out preview.
- **Grid lines are `ImageDraw.rectangle`, not `line`.** Rectangles give exact
  pixel thickness; `line` width rounding is unreliable.
- **Only interior lines are drawn** (`grid_positions` starts at `spacing`, not
  0) — the image border is already an edge.
- **Spacing choices are the divisors of `gcd(width, height)`**, so every
  suggestion tiles the image with no partial cells. Round fallbacks
  (`ROUND_SPACINGS`) are used *only* when the dimensions are coprime and the
  exact set would be empty. The combobox stays editable, so any integer is
  allowed; the status line then warns about partial edge cells.
- **Per-cell refinement** (`subdivisions`: `(col, row) -> factor`) splits single
  cells further for hands and faces. Line positions are *rounded* fractions of
  the spacing, so a spacing not divisible by the factor still works, and lines
  falling outside a partial edge cell are dropped. Because cell indices only
  mean something for one spacing, `redraw` clears the dict when the spacing
  changes. Picking a cell reuses button 1: `on_release` treats a release within
  3 px of the press as a click and anything further as a pan, so dragging is
  unaffected.
- **Paper formats (A4 / A3, both ways round) live in `PAPER_FORMATS`** in
  `common.py`, in mm. Grid mode does not resize the photo for them: the
  photo is assumed scaled up until it fits the sheet (`mm_per_px`), and the
  spacing list, the status line and a typed "3 cm" spacing are translated
  through that. Compose mode turns them into frame presets at `PAPER_DPI`
  (300), and `PAPER_FRAMES` names them in the dropdown and the ratio thumbnail.
- **Compose mode keeps one list of `Item`s**: `Placement` (a photo) and `Shape`
  (a hollow rectangle or ellipse) side by side, ordered back to front. Position
  and size live on the item in frame pixels. `Item.resize` does the anchored
  grow/shrink for both; a subclass only says how far it may go (`_limit`) and
  how to apply it (`_apply`), so the move and the resize stay in step at the
  stops. Loading a photo replaces the `Placement`s and keeps the shapes.
- **Reshaping is handle-only, moving is everything else.** `handle_at()` is
  checked before the item hit test, but only for the shape that is already
  active and only within `handle_px` of one of the eight points, so an ordinary
  drag on the outline still moves the shape — the press position alone decides
  which it is. `resize_box()` moves only the edges the handle names, leaving
  the opposite one anchored, which is what makes a drag read as a reshape; it
  also stops an edge folding through its opposite. The handles are canvas items
  (chrome, not content), so they stay the same size on screen at any zoom.
- **A shape is grabbed by its outline, never through its middle** (`Shape.
  contains`), so a shape laid over the photo does not make the photo
  unclickable. Hit tests take a tolerance, which the view passes as
  `grab_px / zoom` — a few screen pixels' worth of frame units, so a thin
  outline stays catchable when zoomed out.
- **`shape_mask()` is the single drawing path for a shape**: the saved file
  calls it at scale 1, the preview at the view's zoom and origin. Its
  `min_width` keeps a thin outline one screen pixel wide when zoomed out — the
  same problem the grid solves by drawing canvas lines, which is why shapes
  were canvas items until the eraser needed real holes in them. The stroke runs
  *inwards* from the box, so a thick enough one closes over the middle.
- **The background is a `Shape`, not a special case.** It is a filled
  rectangle pinned to the frame (`fit_frame`, re-run by the `frame_size`
  setter), so colour, the eraser and `shape_mask` all work on it unchanged. It
  lives outside `items` — `item_at` falls through to it, which is how bare
  frame selects it — and the `movable` / `removable` class flags on `Item` are
  what stop it being dragged, resized or deleted.
- **`render_composition` returns RGBA.** Erasing the background has to leave
  something, and the honest answer is nothing: the hole is transparent. Formats
  that cannot hold alpha go through `flatten()` on the way out.
- **Erased bites are stored on the shape, normalised to its box** (`u`, `v`,
  `r` as fractions), so they travel and scale with it instead of being burnt
  into a bitmap. `r` is measured against `w` alone, which keeps a bite round on
  a shape that is not square. Undo is therefore just clearing the list.
- **Ctrl+wheel is overloaded**: outline thickness over an active shape, view
  zoom otherwise. Thickness steps proportionally (`step_thickness`), because
  1 px at a time is useless on a 4000 px frame, and stops at the shape's own
  `max_thickness` — the stroke that just closes the middle, i.e. a solid shape.
  Thickening past that would change nothing, so the wheel goes quiet there.
- **The spill outside the frame is faded in the preview only.** The visible
  part of each photo is resized once per frame, pasted into a full-canvas
  layer, and split by a frame mask: inside goes down untouched, outside goes
  down desaturated and washed most of the way to a mid grey (`MUTE_RGB`).
  Blending towards the dark backdrop instead buries dark photos entirely.
  Saving uses `render_composition()`, which simply crops at the frame edge.
- **Button 1 in compose mode means "grab what is under it"**: a press on a
  photo selects and moves it, a press on the backdrop pans the view, and a
  release within 3 px of the press counts as a click — on the backdrop, or on
  the already-active photo, that clears the selection. Dragging the active
  photo has to keep moving it, hence the `_toggle_off` flag set at press time
  and acted on only at release. The wheel scales the active photo (anchored at
  the cursor) and falls back to view zoom with Ctrl, or when nothing is active.
- **`fit_to_window` centres the view explicitly.** Grid mode's clamp pins the
  photo to the canvas, but compose mode deliberately allows panning far outside
  its frame (`clamp_margin`), so a zoom-only fit would leave the frame
  off-centre. It works on `fit_bounds()`, which compose widens to the frame
  *plus* any photo hanging over its edges; the pan clamp uses the same box.
- **Fitting on load goes through `request_fit`, never a direct call.** The mode
  that is not on screen has an unmapped 1x1 canvas, so fitting immediately
  produces a meaningless zoom that survives until the user presses Fit. The
  request is honoured in `draw` once the canvas has a size, and repeated until
  two draws agree on it, because the first sized draw can still arrive
  mid-layout. `set_zoom` and panning cancel a pending fit.
- **Delete is bound on the toplevel, not just the canvas.** Bound to the
  canvas alone it did nothing once a sidebar control had the focus. The
  handler bails out when the mode is not on screen, or when an `Entry` /
  `Spinbox` (which includes the comboboxes) has the focus, where the key
  means "delete a character". Right-click offers the same action on whatever
  is under the cursor, selecting it first.
- **The frame size says which number is which, three ways over**: the label
  spells out "width x height", `describe_size()` tags each preset landscape /
  portrait / square in the dropdown, and `draw_ratio_symbol()` draws a
  proportional thumbnail with `ratio_label()` under the box. The annotations
  ride along harmlessly because `parse_frame_size()` only reads the first two
  numbers, and a chosen preset normalises back to a plain "w x h" in the field.
  The symbol is redrawn by the `frame_size` setter, which is also called before
  the sidebar exists, hence the guard in `draw_ratio_symbol`.
- **The sidebar scrolls when the window is too short for it.** The controls
  sit in a frame inside a canvas window; the canvas is pinned to the frame's
  requested width so nothing reflows, and the scrollbar is packed only while
  the content overflows (and unpacked, scrolled back to the top, once it fits
  again). The wheel is caught with `bind_all` because a binding on the sidebar
  frame never sees a wheel over a button inside it; the handler walks up from
  the widget under the pointer and does nothing unless it reaches *that*
  view's canvas, which keeps the two modes' handlers and the drawing canvas's
  own zoom out of each other's way.
- **Scan mode is a port, not a wrapper.** `wobbly_fix.py` used OpenCV; the
  user chose numpy-only, so its few OpenCV calls are rebuilt: erode / dilate
  as van Herk min / max filters (O(n) at any window size, and pixel-identical
  to `cv2.erode` / `cv2.dilate`), contours as a run-length union-find on the
  saturation mask, `approxPolyDP` as Douglas-Peucker on the convex hull, and
  the warp as Pillow's `PERSPECTIVE` transform. Pillow puts pixel centres at
  +0.5, so `straighten` shifts both sides of the mapping; without that the
  output sits half a pixel off OpenCV's. The tone steps no longer follow the
  script (see the next point).
- **Tones are corrected on brightness only.** The script's steps (divide by
  the paper, subtract a black level per channel, stretch) bleached mid-tones
  and over-saturated colours: on the sample drawing a grey wash went 136 ->
  183 and the red ring (186, 70, 69) -> (234, 52, 52). `correct_tones` now
  works out a new luminance per pixel and scales R, G and B by one common
  factor, so hue and saturation are the photo's; a pixel pushed past 255 is
  pulled towards its own grey, not clipped per channel. White balance is one
  global gain per channel from the paper's tint (`neutral` blends it in).
  Between black and paper white the curve is `rel ** gamma`, and
  `midtone_gamma` picks gamma so that, at `midtones = 1`, half the paper
  brightness stays as bright as in the photo. The default is 0.5: at 1 the
  colours are right in value but read as dull against the new white paper.
- **Black is measured on the brightest channel, not luminance**, and capped
  at `max_black` (0.35 of the paper). On luminance a strong red passes for
  greyed-out ink and gets darkened. The local black surface is a plane by
  default and clipped to what it fits at the ink samples: a curved fit to
  scattered ink bent up to 0.45 over blank paper and greyed the red ring.
  Local black ("even out glare") is therefore off by default; the global
  level is safe and almost always enough.
- **Scan presets are just values for the controls** (`PRESETS` in
  `scan_mode.py`, in the units the spinboxes show). Picking one fills them in;
  editing one by hand renames the preset to whichever it now matches, or
  *Custom*, with `_applying_preset` keeping the two traces from feeding each
  other. "Straighten only" is `tones=False`, which also greys out the controls.
- **Corners are found on a copy at most `DETECT_SIZE` px**, with the opening
  kernel scaled to match, so detection costs ~0.1 s even on a 5000 px photo;
  the warp and tone steps run at full resolution. The filter windows (41, 25,
  61 px) are in full-resolution pixels, as in the script.
- **Detection is a starting point.** The corners are draggable handles in the
  photo view (grabbed with an offset, so they never jump to the pointer), and
  a failed detection falls back to the photo's own edges with the reason in
  the sidebar rather than an error box.
- **The scan result is lazy and cached** on (image, corners, `ScanSettings`):
  it is computed only in the Result view, by the loupe or on save, and
  settings changes are settled for `SETTLE_MS` before re-processing, since a
  large photo takes a second or so. While a change is settling the loupe
  keeps showing the previous result rather than re-processing on every move.
- **The loupe maps through the clean-up's own geometry.** `photo_to_result()`
  is the homography `straighten` warps by plus the trim (both share `_trim`,
  so they cannot drift apart); the tone steps move nothing. The cached result
  carries its matrix in `_result_map`. The loupe is canvas chrome tagged
  `loupe`: pointer motion redraws only it, `render` puts it back after wiping
  the canvas, and `_loupe_wanted` hides it during drags and over a corner
  handle, which it would otherwise cover just as the user reaches for it. Its
  zoom is relative to the view (`zoom * loupe_zoom`); the default 1x makes it a
  before / after window at the view's own scale, and higher values magnify; crops come from `Image.transform(EXTENT)` with the backdrop as
  fill, so the edge of the paper needs no special case.
- **The logo is drawn, not shipped as images.** `.gitignore` drops `*.png`, and
  a drawn logo scales cleanly, so `logo.py` renders it from the two bundled
  fonts at start-up. The fonts are bundled (not Windows' Segoe Script) so the
  logo looks identical everywhere and can be checked headlessly. Each layer
  (ring, "Art", "helper", each mode button) is rendered once, supersampled, as an alpha
  mask; a frame is a few numpy blends limited to each layer's bounding box
  (~12 ms at 640x400). The ring sweep uses a precomputed angle map, the "Art"
  reveal a slanted coordinate matching the script's lean, and the gap in the
  ring is a rectangle that grows with the typed text — the cursor clears the
  ring as it types.
- **The splash follows the wall clock**, not a frame counter, so a slow frame
  is dropped instead of stretching the animation. It plays on the withdrawn
  root in `main()` before the photo dialog.
- **The splash is also the mode picker.** Its grid / compose / scan buttons
  are drawn into the logo picture (`Layout.buttons`, `button_at()`,
  `frame(t, hover)`), not Tk widgets, so the splash stays one image in a
  label and they fade in with the rest. After the animation the logo stays up
  until a button is clicked (or 1 / 2 / 3 pressed); then it fades out in
  `FADE_S` (0.18 s) and `main()` opens the photo dialog and builds
  `ArtHelperApp(..., mode)`. A click elsewhere or another key skips to the
  final frame; Escape quits, since a borderless window has no close button.
  The pending tick / fade job is kept in `_job` and cancelled in `destroy`,
  or closing mid-animation leaves Tk firing it on a dead window.
- **Dialogs start in `script_dir()`**, not the desktop or the last folder used:
  the photos live next to the script. In the released exe (`FROZEN`) that is
  the folder holding `ArtHelper.exe`, not `_internal/`.
- **The released exe has no console**, so `main()` sends any unhandled error,
  including one in a Tk callback, to `crash.log` next to the exe and shows a
  message box. From source, errors still go to the console as before.
- **Zoom is anchored at the cursor**; the view is stored as an image-space
  offset plus a zoom factor, and only the visible crop is resized per frame, so
  large photos stay responsive. `request_redraw` **throttles** (leaves a
  pending job to fire) rather than debouncing — cancelling on every event
  starves the redraw during a continuous drag, so panning would only update
  on mouse release. Downscaling uses BILINEAR while `_drag` is set and
  LANCZOS once released; the resample filter is part of the cache key.

## Testing

There is no test suite. Verify changes headlessly by importing
`arthelper.grid` / `arthelper.compose` / `arthelper.scan` / `arthelper.logo` —
none touches tkinter (render `LogoAnimation().frame(t)` at a few times and look
at the pictures) — and
smoke-test the window by constructing `ArtHelperApp`, calling `app.after(...)` to
drive zoom/pan, then `app.close()`.

The window has to be real for the canvas to report a usable size, but
`app.wm_attributes("-alpha", 0.0)` keeps it off the user's screen — do that,
and always tear the window down in a `finally`, or a failed assertion leaves a
stray window sitting on their desktop. Mouse handlers only read `x`, `y`,
`state` and `delta`, so a tiny stand-in object drives them fine. Compose-mode
rendering can be checked without eyes by calling `_render_preview` and reading
pixels back.

## Conventions

- Python 3.13, `from __future__ import annotations`, type hints on function
  signatures.
- Standard library + Pillow + numpy only. Do not add dependencies without
  asking.
- Note that `.gitignore` excludes `*.png` and `*.jpg`, so sample images are not
  committed.
