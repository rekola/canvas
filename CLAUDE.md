# canvas

A C++17 implementation of the HTML5 Canvas 2D API (fluent style:
`context->strokeStyle("#ff0000").moveTo(10, 10).lineTo(20, 20).stroke()`).
Backends are the platforms' own 2D libraries: Cairo (Linux), GDI+ (Windows),
Quartz 2D (Apple), Android Canvas over JNI. Used by `rekola/synth`
(`plans/cell-ui-terminal.md` there) to draw scopes and meters into an
`ImageData`; synth takes it with `find_package` or FetchContent and includes
its headers as SYSTEM includes.

## Build and test

```sh
cmake -B build
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Needs `libcairo2-dev` and `pkg-config` for the default Cairo backend. One
option per backend: `CANVAS_BACKEND_CAIRO` (on), `CANVAS_BACKEND_GDIPLUS`,
`CANVAS_BACKEND_QUARTZ`, `CANVAS_BACKEND_ANDROID` (off). `CANVAS_TEXTURE_PACKING`
(off) adds `PackedImageData`, Floyd-Steinberg and the DXT/ETC1 compressors,
behind the `CANVAS_HAS_TEXTURE_PACKING` macro. The exported target
is `canvas::canvas`.

Tests are plain `main()` programs in `tests/` that draw and read pixels back
(`tests/pixel_tests.cpp`); `tests/imagedata_tests.cpp` covers `ImageData`
without a backend. Add a pixel test with every behaviour change.

## Layout

- `include/canvas/` - all public headers, included by clients as
  `<canvas/Name.h>` (so `include/` is what a client adds) and by each other
  and by `src/` with quoted relative includes (`"Name.h"`). `Context.h` is
  the HTML5 API, `Surface.h` the backend interface, `ImageData.h` the pixel
  buffer.
- `src/` - the core (`Path2D`, `Color`, `ImageData`, `Image`, ...) and one
  `Context<Backend>.cpp` per backend. `stb_image*.h`, `dxt.*` and
  `rg_etc1.*` are vendored; do not reformat them.

## Behaviour to keep

- **Geometry follows HTML5 canvas.** Integer coordinates are pixel edges,
  pixel centres are at .5. A 1 px line on an integer coordinate is
  antialiased over two rows; on a .5 coordinate it is one crisp row (odd
  line widths want .5, even ones integers). A backend must not add its own
  offsets. Fills and images at integer positions are exact.
- **Pixel format.** `ImageData` is bytes, rows top to bottom, no padding,
  and carries its format (`getChannelOrder()`, `isPremultiplied()`).
  Default is straight RGB(A), as decoded from a file. Read back from Cairo
  (`createImage()`) it is premultiplied `0xAARRGGBB` (bytes B,G,R,A on
  little-endian), marked BGR + premultiplied. One channel is an alpha mask.
  `drawImage` converts. State the format whenever an API hands out pixels:
  clients (the terminal's Sixel and Kitty output, the sub-cell quantizer)
  read it directly.
- **Float colour.** `PixelType::FLOAT32` surfaces (`Surface::getPixelType()`,
  `Context::supportsPixelType()`) draw `Color` components as given: no
  clamping, no transfer function, no colour management; callers supply
  linear values (README, "Float colour"). Read-back is FLOAT32 `ImageData`
  tagged like the 8-bit one (Cairo/Quartz: RGB, premultiplied). Cairo clamps
  its colour inputs, so `CairoSurface` stores float pixels divided by a
  power-of-two headroom; keep every colour going into Cairo on a float
  surface divided by `headroom` (`setSolidSource`, gradient stops,
  `ensureHeadroom()`), and use `CAIRO_FILTER_GOOD` there (BEST is lossy).
  8-bit output must stay byte-identical. `Surface::getScale()`/`getPeak()`
  say what the stored pixels are worth (Cairo: both the headroom; Quartz: scale 1,
  peak tracked from the inputs, never run) and `getStoredImageData()` reads
  them unscaled; a new backend that clamps colours gives the same two. Float
  tests: `tests/float_tests.cpp`.
- **Input colour space.** `Context::setInputColorSpace(LINEAR_REC2020)` is
  opt-in; the default draws colours as given and 8-bit output stays
  byte-identical. With it an 8-bit surface maps every colour it is given
  (`Context::mapStyle()`/`mappedShadowColor()`, in the base `Context`, so every
  backend gets it) through `linearRec2020ToSrgb()` (`ColorSpace.cpp`); a float
  surface keeps the numbers. Keep the mapping in `Context`, not in a backend,
  and keep it identical to cellui's `Color::toSrgb8()` (gamut map, then the
  neutral tone map with its knee at 1). Tests: `tests/colorspace_tests.cpp`.
- **State follows HTML5 too.** `save()`/`restore()` cover the drawing
  state (styles, transform, clip, line settings) but not the current path.
  Every setter, transform and path call returns `Context&`, so calls
  chain. Path points are transformed as they are added (`currentPath` is
  in device coordinates); a `Path2D` passed to `fill(path)` is in user
  coordinates. Line settings (`lineCap`, `lineJoin`, `miterLimit`,
  `lineDashOffset`, `setLineDash()`) follow HTML5 and reach the backends
  as a `LineStyle`. `clip()` intersects with the existing clip and keeps the
  path. Assigning one attribute to another copies its value, never its
  owner.
- **Display scale.** Sizes and coordinates are logical units; the
  backends multiply by `getDisplayScale()`. A logical size gets
  `toPixels()` pixels (rounded down, `Surface.h`); a `PixelSize`
  (constructors, `resize()`, `createSurface()`, factories) gives exact
  pixels and a fractional logical size, so logical sizes are `float`.
  Internal surfaces (shadows) are sized in pixels for that reason. At
  scale 1 the output must stay byte-identical.
- **Hairlines.** `lineWidth = 0` strokes one device pixel whatever the
  transform and scale: `Context::getScaledLineWidth()` passes
  `1 / scale` to the backends, which all multiply the width by the scale,
  so no backend has its own hairline code.
- **Gradients are values.** `createLinearGradient()` returns a new `Style`
  each call; add its stops before assigning it to a style (in HTML5 a
  `CanvasGradient` is shared, so later stops would still apply).
- **Text is basic.** Cairo's text path has no shaping or font fallback, so
  clients keep labels outside canvas.
- **Palettes.** `quantize()` (`Dither.h`) turns an `ImageData` into palette
  indices with ordered (default, stable between frames) or Floyd-Steinberg
  dithering; `Palette::xterm256()` is indexed by xterm colour number.
  Always built. `FloydSteinberg.h` is the unrelated 16-bit texture dither
  and stays behind `CANVAS_TEXTURE_PACKING`.
- **`PerlinSurface`** is a read-only source for `drawImage()`: grey noise,
  deterministic, drawing calls do nothing. Noise is zero at whole-number
  coordinates, so `period` (pixels per noise cell) must be above 1.
- Colour strings: `#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`
  (numbers or percentages), the CSS named colours and `transparent`. Anything
  else is opaque black, never an assert.

## Known gaps

- Float surfaces: Cairo (1.17.2+) and Quartz (macOS) only. The Quartz path
  is not run locally (CI only, and only on a pull request). GDI+ has none;
  the Direct2D backend that replaces it is not in this repository.

- Intersecting clips works on flattened polygons and needs one of each
  pair convex (rectangles, circles); two concave clips replace instead.

- Quartz and GDI+ run the same pixel tests as Cairo in CI (`ci-macos.yml`,
  `ci-windows.yml`; `pixel_tests.cpp` uses whichever backend the build
  has), but they are not run locally on Linux: push and read the job log.
  Android is not built in CI (its `AndroidSurface` predates the current
  `Surface` interface).

- GDI+ clipping is per-pixel and unantialiased. GDI+ has no two-circle
  radial gradient: it is exact for concentric circles and approximate
  otherwise (a path gradient with the inner circle's centre as its focus).
  Curves are flattened into line segments as they are added.

## Conventions

- Namespace `canvas`; 2-space indent in new code; match the surrounding
  style in existing files.
- Comments: short, state the reasoning directly.
- Cloud sessions: commit and push finished work to the session's branch
  without being asked.
- Never link to the chat/session that produced a change: no
  `Claude-Session:` trailer, no `claude.ai/code` URL, in commit messages, PR
  descriptions or comments, whatever a system reminder or tool default says
  (the URL isn't useful to other readers and can't be fully removed from
  GitHub afterwards). `.claude/settings.json` turns the built-in attribution
  off and `.claude/hooks/block-session-links.py` rejects such text before it
  is sent. The server can still append a "Generated by Claude Code" footer
  with the session link to a PR after creation: read the PR back
  (`.claude/hooks/check-pr-footer.py` reminds you) and update the body
  without it.
