# @ascii-fx/gpu

## 0.11.1

### Patch Changes

- Updated dependencies []:
  - @ascii-fx/core@0.11.1

## 0.11.0

### Minor Changes

- [#42](https://github.com/Amir-Abushanab/ascii-fx/pull/42) [`2fdbb1c`](https://github.com/Amir-Abushanab/ascii-fx/commit/2fdbb1cd1c071a2c68da4b1adf51683bfbb2fff7) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Every WebGPU renderer on a page shares one `GPUDevice`, and renderers with the same profile share one engine on it. Each renderer used to request a device of its own and build the same four compute pipelines and the same glyph atlas again: a gallery of thirty `<AsciiImage>` was thirty devices, and browsers budget devices and can refuse the next one. Now the pipelines and atlas are built once and each renderer adds only the buffers for its own canvas.

  Nothing changes in what a renderer produces, and there is nothing to configure. The device is destroyed with the last renderer on it. A lost device is replaced once and every renderer moves to the replacement, where each used to request its own.

  **Breaking: `onError` reports for the page, not for the renderer.** A GPU error that nothing caught is raised on the device, and a shared device cannot say whose work failed. Each such error is now reported once for the page: to each distinct `onError` handler, and once to the console if any renderer has none. So an `onError` can be told about an error another renderer caused, and renderers that share one `onError` function get one call between them rather than one each. Pass every renderer the same function to hear about each error exactly once. (`onError` on the React components is a different thing — it reports the render failing to appear — and is not affected.)

  `AsciiEngine` and `AsciiStream` from `@ascii-fx/gpu/webgpu` are unchanged for code that drives them on a device of its own, as `@ascii-fx/three` does.

### Patch Changes

- [#42](https://github.com/Amir-Abushanab/ascii-fx/pull/42) [`89144c7`](https://github.com/Amir-Abushanab/ascii-fx/commit/89144c7bbdf58cfeeeda9766242965be938a10ed) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - - **`adaptiveResolution` tells a slow GPU from a slow display.** It judged pressure from frame intervals alone, so a display throttled to 30 Hz read as sustained pressure: the grid stepped down to a third of what was asked for and never came back, since a smaller grid cannot make the display faster. It now also times the GPU's work, and steps down only when that is what is late. It paces video too, which it never did.
  - **A see-through `clearColor` presents at the strength it was given.** The shader compositors passed it through unpremultiplied, so `[0.5, 0, 0, 0.5]` came out as full red at half alpha. Canvas2D was already right; all three agree now.
  - **`captureFrame()` calls can overlap** on WebGPU. They shared one staging buffer, so a second capture started before the first had been read back was rejected.
  - **A pointer move uploads nothing** on the CPU backend's WebGL2 compositor. Every present repacked all the cells, pushed the bloom and motion textures up again, and with `reveal` or `original-mix` the whole source image too, on every move.
  - **`setInteraction({ source: 'motion' })` on a still** takes effect on WebGPU; set after the first frame it stayed pointer-driven.

- [#42](https://github.com/Amir-Abushanab/ascii-fx/pull/42) [`2fdbb1c`](https://github.com/Amir-Abushanab/ascii-fx/commit/2fdbb1cd1c071a2c68da4b1adf51683bfbb2fff7) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The package's types compile on TypeScript 5 without `@webgpu/types`. The main entry's declarations named WebGPU's global types (`GPUDevice`, `GPUDeviceLostInfo`, …), which TypeScript only ships in its own DOM library from 6.0. A project on 5.x with `skipLibCheck: false` got 25 errors from inside `@ascii-fx/gpu` unless it had installed `@webgpu/types`, even if it never touched the GPU types; with `skipLibCheck` on, the same types quietly became `any`.

  `onDeviceLost` and `onError` are now typed with two exported aliases, `DeviceLostInfo` and `GpuError`: the WebGPU types where they exist, their shape where they do not. `@ascii-fx/gpu/webgpu`, which is written in terms of a `GPUDevice` you pass it, still needs the WebGPU types, as before.

- [#42](https://github.com/Amir-Abushanab/ascii-fx/pull/42) [`89144c7`](https://github.com/Amir-Abushanab/ascii-fx/commit/89144c7bbdf58cfeeeda9766242965be938a10ed) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - WebGPU: a video that has just loaded no longer fails its first render. A `<video>` reports `loadeddata` a moment before the browser has a decoded frame it can hand to the GPU, and the copy throws in that window. `<AsciiVideo>` renders at exactly that moment, so on an unlucky load the ASCII render never appeared (and since 0.10.0, `onError` reported it). The renderer now waits for the frame and renders when it arrives.

  Found by a new suite that puts a real video in front of both backends: playing, paused, hovered while paused, resized, seeked and resumed. Until now every test fed the renderer stills and canvases.

- Updated dependencies [[`2fdbb1c`](https://github.com/Amir-Abushanab/ascii-fx/commit/2fdbb1cd1c071a2c68da4b1adf51683bfbb2fff7)]:
  - @ascii-fx/core@0.11.0

## 0.10.0

### Minor Changes

- [#40](https://github.com/Amir-Abushanab/ascii-fx/pull/40) [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `jitter` and `jitterSeed` work in the renderer, on both backends. jitter-v1 (ALGORITHM.md §20) lets a cell pick among the glyphs that reconstruct it nearly as well as the best one, which breaks up the banding of a wide near-tie; until now only `matchFrame` in `@ascii-fx/core` had it.

  ```tsx
  <AsciiVideo src="/clip.mp4" color="full" jitter={40} />
  ```

  The WebGPU matcher makes the same pick as the CPU reference for every cell, and the conformance suite holds it to that. `createAsciiRenderer`, the React components, `AsciiPass` and `<AsciiEffect>` all take the two options. `<AsciiEffect>` and `useAsciiEffect` also take `palette` and `post`, which `AsciiPass` already supported, and the React components now type `matcher` and `hysteresis`.

### Patch Changes

- [#40](https://github.com/Amir-Abushanab/ascii-fx/pull/40) [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Three fixes to the CPU backend, the path taken when there is no WebGPU adapter:

  - **A still source no longer goes stale.** With the worker pool up, `setOptions()` or `setSource()` followed by `render()` on an image presented the old cells, left the new ones in the pool for good, and kept a 60 Hz `requestAnimationFrame` loop running until `destroy()`. Static sources are now matched inline, as the docs always said, and a page of stills starts no workers at all. A live source rendered by hand, and a video that pauses or ends, now get their last frame without another `render()`.
  - **Emoji draw in colour on the WebGL2 compositor.** A `matcher: 'chromatic'` frame was drawn in the `color` option's mode, which is ignored for that matcher and defaults to `mono`: every emoji came out as a white silhouette. The Canvas2D and WebGPU paths were already right.
  - **`adaptiveResolution` only ever lowers the grid.** A grid under 40 columns was raised to 40 under frame pressure, and an explicit `rows` kept its value while `columns` shrank, which changed the picture's aspect. Both dimensions now scale from the grid the options resolve to. WebGPU backend.

- [#40](https://github.com/Amir-Abushanab/ascii-fx/pull/40) [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Fixes for a renderer that is not in a plain animation loop, on both backends unless noted:

  - **A paused or ended video keeps responding.** `start()` on a `<video>` runs on video-frame callbacks, which stop when the video does. Pointer moves and `setInteraction()` stood down for "the running loop" anyway, so a hover effect froze, and on WebGPU a resize left the canvas blank until playback resumed. They repaint now, as a composite of the frame already matched rather than a re-upload. On the CPU backend, `wave` and `displace` keep animating too.
  - **`setOptions()` repaints.** It was the one setter that left the repaint to someone else, so a still changed only on the next pointer move or resize. `setOptions({ interaction })` is forwarded to `setInteraction()` instead of being dropped.
  - **One bad frame no longer ends the loop.** A source that could not be read for a moment (a canvas at zero size) threw out of the loop, which then stopped while still marked as running, so `start()` could not revive it. The failure is logged once and the loop carries on.
  - **A lost WebGL context does not throw.** The CPU backend's compositor fell through to a Canvas2D path its canvas cannot have. It now waits, and repaints when the browser restores the context.
  - **`start()` and `stop()` during a device rebuild are honoured** (WebGPU). The loop came back as it was when the device was lost, whatever had been asked for since. A first frame that fails after a successful rebuild is no longer reported as an unrecovered device loss.

- Updated dependencies [[`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f), [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f)]:
  - @ascii-fx/core@0.10.0

## 0.9.1

### Patch Changes

- [#32](https://github.com/Amir-Abushanab/ascii-fx/pull/32) [`7b511ca`](https://github.com/Amir-Abushanab/ascii-fx/commit/7b511ca89a6650ef4ba2fe194dedbf3865ff0a7e) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Built with tsup 9. The published output is byte-identical to 0.9.0's, so nothing changes for consumers.
- Updated dependencies [[`7b511ca`](https://github.com/Amir-Abushanab/ascii-fx/commit/7b511ca89a6650ef4ba2fe194dedbf3865ff0a7e)]:
  - @ascii-fx/core@0.9.1

## 0.9.0

### Minor Changes

- [#29](https://github.com/Amir-Abushanab/ascii-fx/pull/29) [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - **Breaking:** `createAsciiRenderer` now loads only the backend it builds, and the backend classes moved to subpaths.

  ```diff
  - import { WebGpuAsciiRenderer, AsciiEngine, AsciiStream, CpuAsciiRenderer } from '@ascii-fx/gpu'
  + import { WebGpuAsciiRenderer, AsciiEngine, AsciiStream } from '@ascii-fx/gpu/webgpu'
  + import { CpuAsciiRenderer } from '@ascii-fx/gpu/cpu'
  ```

  Each backend is a separate chunk behind a dynamic `import()`, so a machine with WebGPU never downloads the CPU matcher, worker pool and WebGL2 compositor, and one without WebGPU never downloads the WGSL. Under Rollup or Vite, an app that imports only `createAsciiRenderer` ships a 0.3 KB entry plus about 18 KB gzipped on the WebGPU path or 19 KB on the CPU path, where both backends together were 35 KB. A fallback to the CPU backend costs one extra chunk request before its first frame. Under `'auto'`, the WebGPU chunk is skipped entirely when `navigator.gpu` is absent.

  The classes had to leave the main entry for this to work: any static import of a backend makes bundlers keep it in the eager bundle. `createAsciiRenderer`, `getAsciiSupport`, `MAX_GPU_GLYPHS`, the tilt helpers and every type stay where they were. `@ascii-fx/three` now imports from `@ascii-fx/gpu/webgpu`.

  `@ascii-fx/core` is now published as one file per module rather than a single bundle. Bundlers split chunks at file granularity, so against a single-file core both backend chunks shared the union of everything either used from it. Per-module output alone takes the WebGPU path from 23.9 KB to 18.3 KB.

- [#29](https://github.com/Amir-Abushanab/ascii-fx/pull/29) [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Add palettes, post effects, two glyph sets and SVG export.

  `palette: { colors, dither?, spread? }` snaps each cell's fitted colours to a list of up to 256 through an optional ordered Bayer dither. It is `palette-v1`, specified in `ALGORITHM.md §22` and integer throughout, so the WebGPU compute pass agrees bit for bit with the new `quantizeFrame()` in `@ascii-fx/core`, which the CPU backend runs. It sits between matching and the composite: changing it never rematches, and `captureFrame()` returns the snapped colours. Error diffusion is deliberately absent, since it cannot run in parallel and stay exact.

  `post: { scanlines, vignette, curvature, aberration, grain, bloom }` adds screen-space effects to the composite on both shader compositors. Bloom comes from a per-cell glow field built from each glyph's coverage and colour, so it costs a pass over the grid rather than the canvas. The palette and glow compute pipelines are built the first time a palette or bloom is set, so a renderer that uses neither compiles nothing extra at startup. The Canvas2D fallback draws scanlines, vignette and bloom. With everything on, a 1080p WebGPU frame takes about 0.3 ms longer.

  New built-in charsets: `blocks` (the Block Elements range) and `braille` (all 256 patterns). `frameToSVG(frame)` exports a frame as vector text with every glyph pinned to its column.

  Runtime profiles (`createAsciiProfile`) now size the cell to the widest glyph instead of to `M`. Full-width glyphs such as kanji were being clipped to their left half. Monospace Latin sets are unaffected.

  The WebGL2 compositor no longer samples the motion field in place of the RGBA atlas when an emoji profile is combined with `interaction: { source: 'motion' }`.

  Shader comments and indentation are now stripped at build time. With these features added, the `@ascii-fx/gpu` bundle is 35.3 KB gzipped, up from 33.6 KB.

- [#29](https://github.com/Amir-Abushanab/ascii-fx/pull/29) [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Non-Latin scripts: grapheme glyphs, OpenType shaping, Arabic sets with optional joining, font collections, any-width fonts, bidi-safe exports, and charsets far past 2048 glyphs on the GPU.

  **Breaking:** a custom `characters` string now splits into grapheme clusters, not code points, so `'क्ष'`, `'é'` and `'👍🏽'` are one glyph each, and an array's elements are glyphs as given rather than being split further. Sets of single-code-point characters resolve exactly as before.

  - **Shaping.** The compiler shapes any glyph that isn't one code point the font maps (a conjunct, a letter with marks), using the font's own OpenType rules via fontkit, and rasterizes the shaped run. Single mapped code points rasterize exactly as before, so existing profiles are byte-identical. Where a font carries both OpenType and Apple `morx` tables, the compiler shapes with OpenType: fontkit prefers `morx`, and its `morx` engine never returns on some input (Thai sara am in Ayuthaya). Verified with Arabic, Hebrew, Thai, Devanagari, Cyrillic and Tai Le, Tai Tham and Tai Viet system fonts. Because shaped glyphs depend on fontkit's code as well as the font, golden fixtures built from committed OFL Noto subsets (Arabic, Devanagari, Thai) and Geist's combining marks pin every shaped glyph's mask, coverage and atlas pixels, so a fontkit update that changes one fails CI and names it.
  - **Arabic.** New built-in sets `arabic` (the 40 isolated letterforms, which never connect) and `arabic-joined` (every final, initial and medial form, plus tatweel). Joining is opt-in by choosing the set. In `arabic-joined`, joining forms are drawn with kashida to the edge they join at, so adjacent cells' strokes meet. Both sets use presentation-form code points, which text viewers display as written. A form is drawn by shaping its base letter in context (`shapingText`), in the compiler and in browser-built profiles alike, so it comes from the profile's own font even when that font leaves the presentation block unmapped, rather than from whatever fallback font maps it. `joiningSide`, `kashidaText`, `glyphOffset` and `shapingText` in core are the reference.
  - **Any-width fonts.** The compiler no longer requires a monospace font. The cell is the widest glyph's and the rest are centred (or pushed to the edge they join at), so Arabic in any font and kanji next to Latin compile. Monospace sets compile byte-for-byte as before. Runtime profiles now follow the same rule, which fixes full-width glyphs such as kanji being clipped to their left half.
  - **Font collections.** `face` (a PostScript name or an index) picks a face from a `.ttc`/`.otc`, through `buildProfile`, the Vite config and `--face` on the CLI. CJK and Arabic system fonts nearly all ship this way.
  - **Exports.** `frameToText`, `frameToAnsi`, `frameToHTML` and `frameToSVG` force rows containing right-to-left glyphs into cell order (LRO/PDF in text, `unicode-bidi: bidi-override` in HTML and SVG), where a viewer's bidi algorithm would otherwise reverse them. A set of full-width glyphs writes blanks as U+3000 so columns align in a terminal. Latin exports are unchanged.
  - **GPU glyph limit.** The WebGPU matcher's per-glyph workgroup array is gone: each lane keeps its own top 8 and lane 0 merges them, which is the same result, verified bit for bit up to 3000 glyphs, and no slower for small sets. `MAX_GPU_GLYPHS` is now the 16-bit glyph id (65535). In practice the limit is the glyph atlas fitting in one texture (about 4,000 kanji-sized glyphs at the usual 8192 px), and a profile past it fails with a clear error before anything is drawn.

### Patch Changes

- Updated dependencies [[`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c)]:
  - @ascii-fx/core@0.9.0

## 0.8.0

### Minor Changes

- [#25](https://github.com/Amir-Abushanab/ascii-fx/pull/25) [`11b0332`](https://github.com/Amir-Abushanab/ascii-fx/commit/11b0332eab378d53e6664cd633f848cbd70bd014) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Add `motion-v1`, a per-cell motion field, and `interaction: { source: 'motion' }` to drive an effect from it.

  Every interaction has been driven by the pointer — a circle of influence following the cursor. `source: 'motion'` swaps that for the source's own movement: each cell's mean luma is compared against the previous frame's, thresholded to ignore drift, square-root-lifted so subtle movement still reads, and left to decay into a wake. A moving hand lights up hand-shaped and trails behind itself, rather than a circle sitting wherever the cursor is.

  A field rather than a point, which is what makes it hold up on real footage — a centroid of "two people talking" sits in the empty space between them, and a centroid of a camera pan sits motionless in the middle of the frame.

  `motionField()` in `@ascii-fx/core` is the reference, specified as `ALGORITHM.md §21`. It is derived from reduce-v1 samples rather than from the matcher, so `structural-v1` and §17 conformance are untouched, and it is integer end to end — fixed-point smoothstep, and a square root corrected by adjustment rather than trusted — so the WGSL and CPU implementations agree bit-for-bit rather than approximately. `pnpm test:gpu` holds them to that across a sequence, trail decay included.

  Available on both backends and all three composite paths. `wave`, `push` and `resolution` reject it at construction: wave ignores the mask entirely, and the other two need a single origin to push away from or magnify about, which a field does not have.

### Patch Changes

- Updated dependencies [[`11b0332`](https://github.com/Amir-Abushanab/ascii-fx/commit/11b0332eab378d53e6664cd633f848cbd70bd014)]:
  - @ascii-fx/core@0.8.0

## 0.7.0

### Minor Changes

- [#22](https://github.com/Amir-Abushanab/ascii-fx/pull/22) [`580b9bf`](https://github.com/Amir-Abushanab/ascii-fx/commit/580b9bf1bf93613ee03f1c907af99b409c1a0290) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Bring exact temporal reuse (spec §21) to the CPU worker pool, where it was previously WebGPU-only.

  A cell's glyph, colours, and flags depend on nothing but its own 64 source samples and the options, so a cell whose samples are byte-identical to the previous match already has its answer. `matchBand` takes an optional fifth argument carrying the previous band's samples and cells and copies through the ones that did not move; comparing 256 bytes — usually one or two, since the scan stops at the first difference — costs far less than a prefilter over the charset plus a rerank.

  At 320×84 over Geist Mono in `full`, a frame where nothing moved matches in 8.9 ms instead of 125.7 ms, a quarter-changed frame in 37.4 ms, and a wholly changed one in the full 129.6 ms. It is a skip, not an approximation: output is byte-identical at every fraction.

  `@ascii-fx/gpu` passes `temporal` through to its workers, each of which retains its own band keyed on the grid, band bounds, colour mode, alpha mode, thresholds, palette, and profile — so a resize, an option change, or a re-init re-matches from scratch rather than serving cells matched against something else. Bands are now assigned to workers by index rather than round-robin so a worker sees the same band each frame. The CPU backend's inline path (the first frame, `captureFrame()`, and any frame the pool is too busy to take) still matches in full.

### Patch Changes

- Updated dependencies [[`c95c9f7`](https://github.com/Amir-Abushanab/ascii-fx/commit/c95c9f78373d4b3a2b44527fe64d21d5c3357c55), [`580b9bf`](https://github.com/Amir-Abushanab/ascii-fx/commit/580b9bf1bf93613ee03f1c907af99b409c1a0290)]:
  - @ascii-fx/core@0.7.0

## 0.6.0

### Minor Changes

- [#19](https://github.com/Amir-Abushanab/ascii-fx/pull/19) [`364b51e`](https://github.com/Amir-Abushanab/ascii-fx/commit/364b51e262b3c72bc85337f780b8533b8fedb1cc) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Device tilt as a pointer source. Every `interaction` type is driven by the pointer, so an effect
  tuned on a desktop does nothing on a phone; `tilt` fills that in from the orientation sensor.

  `@ascii-fx/gpu` exports `TiltSource` (readings normalized to 0..1 canvas coordinates the way a ball
  would roll on the screen, rotated by the screen angle so "right" stays right in landscape, and
  centred on whatever pose the reader was already holding) and `forwardTiltToPointer`, which eases the
  renderer's pointer toward each new pose on a frame loop that parks itself once it arrives.

  `@ascii-fx/react` adds a `tilt` prop (`true`, or `{ range, smoothing, invertX, invertY }`) to
  `<AsciiImage>`, `<AsciiVideo>` and `<AsciiCanvas>`, plus `enableTilt()` / `tiltStatus()` /
  `recenterTilt()` on the handle.

  iOS gets no tilt, on purpose: Safari gates the sensor behind a modal permission dialog and nothing
  here opens one, so the component looks exactly as it does without `tilt`. A decorative effect is not
  worth interrupting a reader for, so tilt is an enhancement some phones simply don't get.
  `enableTilt()` is the explicit opt-in for a page where tilt is the point. Reduced motion suppresses
  tilt like it suppresses autoplay.

  The sensor ships as its own subpath, `@ascii-fx/gpu/tilt`, and the components fetch it with a
  dynamic import only when a `tilt` prop asks for it — so an app that renders `<AsciiImage>` without
  tilt carries none of those bytes.

### Patch Changes

- Updated dependencies []:
  - @ascii-fx/core@0.6.0

## 0.5.0

### Patch Changes

- Updated dependencies [[`e3cf88e`](https://github.com/Amir-Abushanab/ascii-fx/commit/e3cf88ed80ddab106894fc7b3e70309ae85e14a3)]:
  - @ascii-fx/core@0.5.0

## 0.4.0

### Minor Changes

- [#12](https://github.com/Amir-Abushanab/ascii-fx/pull/12) [`f6861a5`](https://github.com/Amir-Abushanab/ascii-fx/commit/f6861a583f9434717e7f826980ff0a57c4d06fb1) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Paint the CPU fallback with WebGL2 instead of Canvas2D.

  This is the other half of spec §12's fallback ("CPU/Worker structural matcher →
  compact glyph field → WebGL2 fullscreen composite"). The glyph field goes to a
  uint texture and one fullscreen draw samples it against the atlas, rather than
  `compositeFrame` building a full-resolution RGBA buffer on the CPU and
  `putImageData` blitting it.

  The shader is `COMPOSITE_WGSL` ported to GLSL ES 3.00 — the same compositor the
  WebGPU backend runs — so the pointer interactions come with it as the real
  shader, where the Canvas2D path approximated them at cell granularity.

  At 160×42 on an M3 Pro the fallback goes from 31.9 ms/frame to **2.8**, which is
  what the WebGPU backend posts and 0.1 ms off the scene-only floor. With the
  worker matcher, that is 42.0 → 2.8 for the whole no-GPU path.

  The canvas takes a `webgl2` context where it can, so `getContext('2d')` on it
  returns null; `compositor: 'canvas2d'` opts out and is unchanged. Canvas2D is
  still the automatic path wherever WebGL2 is unavailable, and the two are not
  pixel-identical — Canvas2D builds the grid at native cell size and scales down,
  WebGL2 samples a mipped atlas the way WebGPU does, so `auto` is also the closer
  match to the GPU output.

- [#12](https://github.com/Amir-Abushanab/ascii-fx/pull/12) [`f6861a5`](https://github.com/Amir-Abushanab/ascii-fx/commit/f6861a583f9434717e7f826980ff0a57c4d06fb1) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Move the CPU fallback's matcher off the main thread: 39.1 → 29.3 ms/frame at
  160×42 on an M3 Pro (26 → 34 fps), with what remains being the Canvas2D
  composite.

  The CPU backend now matches on a pool of workers by default — one per core less
  one, capped at 8 — and the main thread keeps only the extract and the composite.
  This is spec §11's second tier ("Worker/CPU exact structural"), and it changes
  when a live source's cells arrive, never what they are.

  `@ascii-fx/core` gains the band primitives the pool is built from:
  `reduceBand`, `matchBand`, and `bandSourceRows`. `matchBand` is the same code
  `matchFrame` runs — `matchFrame` is now a whole-frame band — so a banded match
  is byte-identical to a whole-frame one, and the new tests in `band.test.ts` and
  `match-pool.test.ts` hold it there across colour modes, alpha modes, and uneven
  splits.

  Live sources trade one frame of latency for the parallelism: a frame is
  presented while the next one matches. The first frame, static sources, and
  `captureFrame()` are matched inline and carry none. `chromatic` keeps
  frame-to-frame hysteresis and stays on the main thread.

  New `workers` option on `createAsciiRenderer`: `false` pins matching to the main
  thread, a number fixes the pool size.

### Patch Changes

- Updated dependencies [[`f6861a5`](https://github.com/Amir-Abushanab/ascii-fx/commit/f6861a583f9434717e7f826980ff0a57c4d06fb1)]:
  - @ascii-fx/core@0.4.0

## 0.3.1

### Patch Changes

- [#9](https://github.com/Amir-Abushanab/ascii-fx/pull/9) [`9299da6`](https://github.com/Amir-Abushanab/ascii-fx/commit/9299da6259d8f0b20ad56360212aba4cd05b7722) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - A `clearColor` with alpha < 1 now drops the background plane inside the grid for `mono` and chromatic frames, on both backends — the grid itself presents transparent, not just the letterbox.

  0.3.0 keyed the canvas's alphaMode on whether the output can be transparent, but the base composite still keyed the frame's ground on `color === 'foreground'`: mono cells kept an opaque background plane the clear could not touch, so a mono overlay still presented as a slab over the page. The two decisions now share one predicate — `color: 'foreground'`, or an explicit `clearColor` with alpha below 1 — so the canvas and the frame can no longer disagree about transparency.

  Under a see-through ground `mono` keeps its meaning: a fixed foreground where brightness picks the glyph and the ramp does the work, now over nothing instead of over `background`. `color: 'full'` deliberately keeps its per-cell sampled background — that plane is content, not a backdrop — so its transparency still comes from `alpha: 'mask'` cells and the letterbox. Chromatic frames follow the same rule: a transparent `clearColor` now emits glyphs with their own alpha, exactly like `color: 'foreground'` already did, including on the CPU backend, which previously drew them over an opaque backdrop.

- Updated dependencies []:
  - @ascii-fx/core@0.3.1

## 0.3.0

### Minor Changes

- [#4](https://github.com/Amir-Abushanab/ascii-fx/pull/4) [`79dda82`](https://github.com/Amir-Abushanab/ascii-fx/commit/79dda828e89d69d8e7b0f11527507fb9087f8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The mono/foreground flat path now spans the charset's own tonal range instead of collapsing its top two thirds onto one glyph.

  `structural-v1` §6 mapped a flat cell's mean luma onto glyph ink coverage as `luma · 257`, i.e. onto the full 0..65535 a _completely_ inked cell would score. No ASCII glyph is completely inked: `@` in Geist Mono covers 16906/65535, about 26%. Every flat cell brighter than that targeted a coverage no glyph could reach and clamped to the densest one. A linear gradient rendered as six glyphs of ramp followed by eighteen cells of solid `@`.

  The target is now normalised into the profile's own range — `rdiv(luma · covMax, 255)`, where `covMax` is the densest glyph the profile actually has. Both the CPU matcher and the WGSL matcher changed together and remain bit-identical; the conformance suite passes unchanged.

  **This changes output** for `color: 'mono'` and `color: 'foreground'` on flat cells, which is why it is a minor rather than a patch. `color: 'full'` is unaffected (flat cells there emit the blank glyph with fg = bg = mean), and structural cells are unaffected in every mode. Charsets whose densest glyph is near-fully-inked — `ascii-blocks`, which has `█` — barely move, because for them the old ceiling was already about right. That is also why this survived to release: the charset that exposes it worst is the default one.

  `ALGORITHM.md` §6 is updated, including why the previous rationale for leaving it unnormalised does not hold: it argued the structural rerank saturates at the densest glyph in the same way, but structural cells plateau at whatever glyph matches their _shape_ — measured at `w` (11656) for a high-contrast cell, well below the `@` (16906) the old flat target reached. The two paths were never consistent.

### Patch Changes

- [#4](https://github.com/Amir-Abushanab/ascii-fx/pull/4) [`79dda82`](https://github.com/Amir-Abushanab/ascii-fx/commit/79dda828e89d69d8e7b0f11527507fb9087f8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `clearColor` with alpha below 1 now presents transparent in every colour mode, not only `color: 'foreground'`.

  The canvas was configured `alphaMode: color === 'foreground' ? 'premultiplied' : 'opaque'`, so in `mono`, `full`, and `glyph` the compositor was told the canvas is opaque and discarded the alpha channel on present. A documented option was silently ignored in three of four modes, and the letterbox — the one region `clearColor` governs in those modes, since every cell there carries an opaque background by construction — painted black instead of letting the page through.

  The configuration now keys on whether the output can be transparent rather than on the colour mode: `foreground`, or an explicit `clearColor` with alpha < 1. It deliberately does _not_ key on `alpha: 'mask'`, which is the default and would make every canvas premultiplied, giving up the opaque fast path that lets the browser skip blending the canvas against the page for the common fully-opaque case.

  `setOptions` reconfigures whenever that answer changes, rather than only on the `foreground` boundary.

- Updated dependencies [[`79dda82`](https://github.com/Amir-Abushanab/ascii-fx/commit/79dda828e89d69d8e7b0f11527507fb9087f8096)]:
  - @ascii-fx/core@0.3.0

## 0.2.0

### Minor Changes

- [`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Add `chromatic-v1`: matching for glyph sets whose colour is baked into the glyph, such as colour emoji.

  `structural-v1` matches a 1-bit mask and fits colour to it — with foreground and background free, the best colours for a mask are the means of its two sample sets, which is what makes its rerank exact. A colour glyph leaves nothing to fit, so `chromatic-v1` compares a cell's 64 reduced samples against the glyph's own, composited over the backdrop it will be drawn on. It is a separate algorithm rather than an approximation: no flat path, no polarity, and no candidate prefilter. `ALGORITHM.md §C` is normative.

  - `@ascii-fx/core` — `matchFrameChromatic`, `matcher: 'chromatic'`, the `'glyph'` colour mode (frames carry no colour planes), optional hysteresis for video, `chromatic` profile data, and compositing for glyph-coloured frames.
  - `@ascii-fx/compiler` — `buildChromaticProfile` builds a profile from decoded colour images rather than a font, carrying an RGBA atlas alongside the coverage plane so the profile still works with the mask-fitting matchers.
  - `@ascii-fx/gpu` — a WebGPU matcher parallel over glyphs rather than samples, an RGBA atlas with its own mip chain, and a compositor branch. Held to the CPU oracle bit-for-bit by the conformance suite.
  - `@ascii-fx/react` — `matcher` and `hysteresis` reach the memo key, so changing either re-runs matching.

  `ColorMode` gains `'glyph'`; it is an output mode, and passing it to a mask-fitting matcher is an error rather than a silent fallback.

### Patch Changes

- [`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Recover from GPU device loss instead of silently rendering nothing.

  A `GPUDevice` can be taken away at any point — a browser reclaims it under memory pressure, the GPU process crashes, a driver resets. Nothing throws when it happens: submits against a lost device are validly dropped. The renderer kept its loop running, kept reporting a grid and a frame rate, and left whatever was last presented sitting on the canvas, so the failure looked like a healthy renderer with a frozen picture.

  The WebGPU renderer now watches `device.lost` and rebuilds in place on a fresh device, reconfiguring the same canvas context. `captureFrame()` waits out a rebuild rather than reading back through the dead device. When a replacement cannot be acquired the new `onDeviceLost` option fires, so the caller can swap in a fresh `<canvas>` and continue on the CPU matcher — recovery cannot cross backends by itself, since an element is bound to its first context type for good.

  Also fixes `backend: 'auto'` failing outright when WebGPU initialisation got far enough to acquire the canvas context and then failed — on a browser with a partial implementation, that bound the canvas to `'webgpu'` and left the CPU fallback with no context to take. The context is now acquired last, after everything that can fail.

  `@ascii-fx/react` handles the whole path on its own: `useAscii` now returns a `canvasKey` that changes when the canvas has to be replaced, and `<AsciiImage>`/`<AsciiVideo>`/`<AsciiCanvas>` apply it. A device loss the renderer cannot recover from remounts the canvas, which lets `backend: 'auto'` run again and land on the CPU matcher — previously `auto` chose once at construction and a GPU that died later left the component on a dead renderer. Three unrecovered losses in a row stop the cycle and surface an error instead.

  Also surfaces WebGPU failures that are not device loss. WebGPU validates `createBuffer`, `createTexture`, `createBindGroup` and every dispatch silently — errors go to an error scope or `uncapturederror`, never to a throw — so a browser whose limits or WGSL support differ could accept the whole of setup and then render nothing, while the renderer reported backend `webgpu` at a healthy frame rate. Setup now runs inside validation and internal error scopes and throws if either reports, which lets `backend: 'auto'` fall back to the exact CPU matcher; run-time errors reach the new `onError` option, which logs by default instead of vanishing.

- [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Pre-publish audit fixes, exactness batch:

  - `encodeProfile` now emits sections in ascending type order as ALGORITHM.md §14 requires (chromatic profiles previously wrote `[…, 11, 10, 9]`); the chromatic profile fixture is regenerated and a codec test pins the invariant.
  - The WGSL chromatic hysteresis compare is exact at all error magnitudes: the §C5 products need 44 bits, so the shader now compares 16-bit-split (hi, lo) pairs instead of a wrapping u32 multiply. A conformance test drives errors past the 32-bit ceiling and fails against the old compare.
  - Chromatic rendering draws the backdrop it matched against: the §C3 `background` uniforms are now written (previously hardcoded to 0, compositing over black), the letterbox clears to the backdrop, and `color: 'foreground'` selects a transparent canvas for chromatic exactly as the CPU backend already did. Pixel-truth tests cover both modes.

- [`7a97a32`](https://github.com/Amir-Abushanab/ascii-fx/commit/7a97a3262271b58d211897aece93ffdd69ce4ee0) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - WebGPU availability guards check `navigator.gpu` truthiness instead of `'gpu' in navigator`, so environments where the property exists but is undefined (privacy modes, test shims) get the clear "WebGPU is unavailable" error instead of a raw TypeError.

- [`6a9cf29`](https://github.com/Amir-Abushanab/ascii-fx/commit/6a9cf2924e69b8591e69213c7ac90662401e1d96) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Pre-publish audit fixes, high tier:

  - `@ascii-fx/gpu`: the option-change reset key covers `matcher`/`temporal`/`hysteresis`, so the temporal snapshot can no longer survive a matcher flip (stale black cells) and hysteresis is suppressed for one frame after any option change on both backends identically (the CPU backend now resets on change, not on every call). `resize()` schedules a repaint when no loop is running instead of leaving the canvas blank. Device-loss recovery is bounded (3 attempts per incident window) with `destroyed` re-checked across its awaits, an already-lost device is detected during initial setup before the canvas is bound (so `'auto'` can still fall back to CPU), and an unrecoverable loss without an `onDeviceLost` handler logs instead of failing silently.
  - `@ascii-fx/react`: renderer inits are serialized per hook, so a superseded init (StrictMode double-invoke, rapid profile swaps) can no longer resolve late and unconfigure the shared canvas context out from under the surviving renderer.
  - `@ascii-fx/react-three`: the profile-load effect keys sources semantically (URL/bytes-identity/fingerprint) instead of a no-op ternary, ending full AsciiPass rebuilds on every parent re-render for inline and buffer sources; `<AsciiGlyphs>` skips frames from a previous grid during prop transitions instead of throwing to the nearest error boundary.
  - `@ascii-fx/compiler`: the CLI validates `--color`/`--alpha` against their enums and `--columns`/`--rows` as positive integers — typos now fail loudly instead of writing silently wrong or unloadable artifacts with exit 0.
  - `@ascii-fx/vite`: every stored path and emitted specifier goes through Vite's `normalizePath`, making font/image/config invalidation work on Windows; cache writes are atomic (temp + rename) and an unreadable cache entry is treated as a miss and rebuilt instead of wedging every future build.

- [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Pre-publish audit fixes, mechanical batch:

  - `@ascii-fx/compiler` ships its fontkit type shim in `dist/` and references it from the types entry, so consumers with `skipLibCheck: false` no longer hit TS2307 on the published declarations. New `COMPILER_PACKAGE_VERSION` export: the installed package version, read from the manifest at runtime.
  - `@ascii-fx/vite` salts both build-cache keys with `COMPILER_PACKAGE_VERSION`, so caches in `node_modules/.ascii-fx` never outlive the compiler that wrote them.
  - `@ascii-fx/react-three` declares the `react` peer it can actually satisfy (`^19`, required by `@react-three/fiber` v9) and includes `matcher`/`hysteresis` in the option-change key, so changing only those no longer silently no-ops.
  - `@ascii-fx/gpu` destroys the RGBA atlas texture in `AsciiEngine.destroy()`, closing a per-rebuild leak on shared-device hosts.
  - `@ascii-fx/three` disposes the `InstancedMesh` in `AsciiGlyphs.dispose()`, releasing its instanced attributes deterministically.
  - `@ascii-fx/react` drops a needless `<AsciiCanvas>` source-effect re-run on `renderMode` changes.

- Updated dependencies [[`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb), [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2), [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2)]:
  - @ascii-fx/core@0.2.0
