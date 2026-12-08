# @ascii-fx/react

## 0.11.1

### Patch Changes

- [#45](https://github.com/Amir-Abushanab/ascii-fx/pull/45) [`44448b5`](https://github.com/Amir-Abushanab/ascii-fx/commit/44448b59eb29857c19b18ec33446ce6223d68fab) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `@ascii-fx/compiler` now depends on fontkit 3 (was 2), so shaped glyphs come out the way HarfBuzz shapes them in more cases. In the Thai fixtures one cluster changes: `ก่ำ` (a tone mark over sara am) now places the nikhahit and the tone mark where HarfBuzz does; fontkit 2 stacked them in the wrong order and lifted the nikhahit. Fonts that set `useTypoMetrics` now take their ascent, descent and line gap from the typo metrics, as HarfBuzz and browsers do. Profiles built before still load; rebuild one to pick up the corrected glyphs.

  `useAscii` keeps its latest options in a ref written from an effect rather than during render. Nothing observable changes.

- Updated dependencies []:
  - @ascii-fx/core@0.11.1
  - @ascii-fx/gpu@0.11.1

## 0.11.0

### Minor Changes

- [#42](https://github.com/Amir-Abushanab/ascii-fx/pull/42) [`89144c7`](https://github.com/Amir-Abushanab/ascii-fx/commit/89144c7bbdf58cfeeeda9766242965be938a10ed) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - - **Breaking: props the components do not know go to the wrapper element.** `<AsciiImage>`, `<AsciiVideo>` and `<AsciiCanvas>` now pass anything a `<div>` takes — `id`, `data-*`, `aria-*`, `role`, `title`, `tabIndex`, event handlers — to their wrapper. They used to be handed to the renderer as options, where they did nothing. So a prop that was silently ignored now lands on a `<div>`: an `onClick` starts firing, and a misspelt or made-up prop becomes a DOM attribute (React warns about those it does not recognise). `onError` keeps its meaning (the renderer failing).
  - **`<AsciiImage draw>`:** a second `load` event on the same element (a responsive image choosing another candidate) no longer leaves the first buffer and its animation loop running behind the new one.

### Patch Changes

- Updated dependencies [[`2fdbb1c`](https://github.com/Amir-Abushanab/ascii-fx/commit/2fdbb1cd1c071a2c68da4b1adf51683bfbb2fff7), [`89144c7`](https://github.com/Amir-Abushanab/ascii-fx/commit/89144c7bbdf58cfeeeda9766242965be938a10ed), [`2fdbb1c`](https://github.com/Amir-Abushanab/ascii-fx/commit/2fdbb1cd1c071a2c68da4b1adf51683bfbb2fff7), [`2fdbb1c`](https://github.com/Amir-Abushanab/ascii-fx/commit/2fdbb1cd1c071a2c68da4b1adf51683bfbb2fff7), [`89144c7`](https://github.com/Amir-Abushanab/ascii-fx/commit/89144c7bbdf58cfeeeda9766242965be938a10ed)]:
  - @ascii-fx/core@0.11.0
  - @ascii-fx/gpu@0.11.0

## 0.10.0

### Minor Changes

- [#40](https://github.com/Amir-Abushanab/ascii-fx/pull/40) [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `jitter` and `jitterSeed` work in the renderer, on both backends. jitter-v1 (ALGORITHM.md §20) lets a cell pick among the glyphs that reconstruct it nearly as well as the best one, which breaks up the banding of a wide near-tie; until now only `matchFrame` in `@ascii-fx/core` had it.

  ```tsx
  <AsciiVideo src="/clip.mp4" color="full" jitter={40} />
  ```

  The WebGPU matcher makes the same pick as the CPU reference for every cell, and the conformance suite holds it to that. `createAsciiRenderer`, the React components, `AsciiPass` and `<AsciiEffect>` all take the two options. `<AsciiEffect>` and `useAsciiEffect` also take `palette` and `post`, which `AsciiPass` already supported, and the React components now type `matcher` and `hysteresis`.

- [#40](https://github.com/Amir-Abushanab/ascii-fx/pull/40) [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `onError` hears about every way the ASCII render can fail to appear, and none of them takes the tree down:

  - **A source the renderer cannot read.** An image or video from another origin, loaded without CORS, makes the first render throw. From an effect that unmounted the component tree; from a `load` listener it went to the console and `onError` never fired. It is now reported, and the `<img>`/`<video>` fallback stays on screen.
  - **`<AsciiVideo>` takes `crossOrigin`.** Without it a video from a CDN could not work at all.
  - **A profile that fails to load**, which was only logged, and **an option the renderer refuses** (a chromatic matcher on a profile without chromatic data, `jitter` out of range), which threw from an effect.

  `<AsciiVideo>` and `<AsciiCanvas>` can be named and driven:

  - **`aria-label` / `aria-labelledby`.** A `<video>` has no `alt`, so `<AsciiVideo>` had no accessible name, and an `<AsciiCanvas>` without children exposed nothing at all, since the canvas is hidden from assistive technology. The label goes on the video, or makes the canvas wrapper an image by that name.
  - **`autoPlay={false}` is usable.** The render loop only ran when `autoPlay` was on, so a video you started yourself played underneath an ASCII render stuck on its first frame. `videoRef` hands you the `<video>`; call `play()`, pause or seek on it and the render follows.

  Also: changing `columns`, `palette` or any other option on a still `<AsciiImage>` repaints it straight away rather than on the next pointer move or resize, and switching `compositor`, or a profile swap that moves `backend: 'auto'` from WebGPU to the CPU matcher, gets a fresh canvas instead of failing on one bound to the other context type.

### Patch Changes

- Updated dependencies [[`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f), [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f), [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f), [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f), [`37c5e81`](https://github.com/Amir-Abushanab/ascii-fx/commit/37c5e817d26bae920b12d7462c376ff965bf876f)]:
  - @ascii-fx/gpu@0.10.0
  - @ascii-fx/core@0.10.0

## 0.9.1

### Patch Changes

- [#32](https://github.com/Amir-Abushanab/ascii-fx/pull/32) [`7b511ca`](https://github.com/Amir-Abushanab/ascii-fx/commit/7b511ca89a6650ef4ba2fe194dedbf3865ff0a7e) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Built with tsup 9. The published output is byte-identical to 0.9.0's, so nothing changes for consumers.
- Updated dependencies [[`7b511ca`](https://github.com/Amir-Abushanab/ascii-fx/commit/7b511ca89a6650ef4ba2fe194dedbf3865ff0a7e)]:
  - @ascii-fx/core@0.9.1
  - @ascii-fx/gpu@0.9.1

## 0.9.0

### Minor Changes

- [#29](https://github.com/Amir-Abushanab/ascii-fx/pull/29) [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Add palettes, post effects, two glyph sets and SVG export.

  `palette: { colors, dither?, spread? }` snaps each cell's fitted colours to a list of up to 256 through an optional ordered Bayer dither. It is `palette-v1`, specified in `ALGORITHM.md §22` and integer throughout, so the WebGPU compute pass agrees bit for bit with the new `quantizeFrame()` in `@ascii-fx/core`, which the CPU backend runs. It sits between matching and the composite: changing it never rematches, and `captureFrame()` returns the snapped colours. Error diffusion is deliberately absent, since it cannot run in parallel and stay exact.

  `post: { scanlines, vignette, curvature, aberration, grain, bloom }` adds screen-space effects to the composite on both shader compositors. Bloom comes from a per-cell glow field built from each glyph's coverage and colour, so it costs a pass over the grid rather than the canvas. The palette and glow compute pipelines are built the first time a palette or bloom is set, so a renderer that uses neither compiles nothing extra at startup. The Canvas2D fallback draws scanlines, vignette and bloom. With everything on, a 1080p WebGPU frame takes about 0.3 ms longer.

  New built-in charsets: `blocks` (the Block Elements range) and `braille` (all 256 patterns). `frameToSVG(frame)` exports a frame as vector text with every glyph pinned to its column.

  Runtime profiles (`createAsciiProfile`) now size the cell to the widest glyph instead of to `M`. Full-width glyphs such as kanji were being clipped to their left half. Monospace Latin sets are unaffected.

  The WebGL2 compositor no longer samples the motion field in place of the RGBA atlas when an emoji profile is combined with `interaction: { source: 'motion' }`.

  Shader comments and indentation are now stripped at build time. With these features added, the `@ascii-fx/gpu` bundle is 35.3 KB gzipped, up from 33.6 KB.

### Patch Changes

- Updated dependencies [[`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c), [`1441091`](https://github.com/Amir-Abushanab/ascii-fx/commit/1441091888b36e5ea99b3c6fc85fe7295493e05c)]:
  - @ascii-fx/core@0.9.0
  - @ascii-fx/gpu@0.9.0

## 0.8.0

### Patch Changes

- Updated dependencies [[`11b0332`](https://github.com/Amir-Abushanab/ascii-fx/commit/11b0332eab378d53e6664cd633f848cbd70bd014)]:
  - @ascii-fx/core@0.8.0
  - @ascii-fx/gpu@0.8.0

## 0.7.0

### Patch Changes

- Updated dependencies [[`c95c9f7`](https://github.com/Amir-Abushanab/ascii-fx/commit/c95c9f78373d4b3a2b44527fe64d21d5c3357c55), [`580b9bf`](https://github.com/Amir-Abushanab/ascii-fx/commit/580b9bf1bf93613ee03f1c907af99b409c1a0290)]:
  - @ascii-fx/core@0.7.0
  - @ascii-fx/gpu@0.7.0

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

- Updated dependencies [[`364b51e`](https://github.com/Amir-Abushanab/ascii-fx/commit/364b51e262b3c72bc85337f780b8533b8fedb1cc)]:
  - @ascii-fx/gpu@0.6.0
  - @ascii-fx/core@0.6.0

## 0.5.0

### Minor Changes

- [#17](https://github.com/Amir-Abushanab/ascii-fx/pull/17) [`588c85c`](https://github.com/Amir-Abushanab/ascii-fx/commit/588c85c233088f3aadaed6e8a84eed77f303b379) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Add `draw` to `<AsciiImage>`: paint the source yourself.

  The component set the `<img>` as the source and rendered once, with nothing in between, so there
  was no seam for a pixel effect at all — wanting one changed pixel meant dropping to
  `<AsciiCanvas>` and hand-rolling the image load, the buffer and the loop. That is the wrong bar for
  a contrast curve, which a soft photograph needs before the matcher will separate anything in it.

  `draw(ctx, { image, width, height }, timeMs)` gets a 2D context over a buffer the image's natural
  size, so `fit`, `columns` and the rest behave exactly as they do without it. Nothing is drawn into
  it for you — paint the image first if you want it — which is what lets a `draw` replace the picture
  rather than only decorate it.

  This is deliberately not a renderer option. The matcher is exact about the pixels it is handed and
  owns nothing upstream of them, and a `noise:`-style option would put a PRNG inside that claim and
  owe an identical seeded hash to the WGSL, the GLSL and the TypeScript matcher. Effects belong on
  the source; what was missing was a way to say so from the zero-config path.

  `animate` re-runs `draw` on the component's own loop, throttled to `fps` (default 12) rather than
  `renderer.start()`'s display rate — each frame is a full re-match, and glyph churn above ~15fps
  stops reading as movement in the picture and starts reading as noise in the text. It stops
  off-screen, on a hidden tab and under `prefers-reduced-motion`, in each case leaving the last
  painted frame up: the first paint happens before any of those gates, so a still is never withheld,
  only its movement. Default false, so an image stays matched-once until you ask otherwise.

  The visibility predicate `<AsciiVideo>` already used is now shared with this loop rather than
  copied, so the two cannot disagree about what "should be running" means.

### Patch Changes

- Updated dependencies [[`e3cf88e`](https://github.com/Amir-Abushanab/ascii-fx/commit/e3cf88ed80ddab106894fc7b3e70309ae85e14a3)]:
  - @ascii-fx/core@0.5.0
  - @ascii-fx/gpu@0.5.0

## 0.4.0

### Patch Changes

- Updated dependencies [[`f6861a5`](https://github.com/Amir-Abushanab/ascii-fx/commit/f6861a583f9434717e7f826980ff0a57c4d06fb1), [`f6861a5`](https://github.com/Amir-Abushanab/ascii-fx/commit/f6861a583f9434717e7f826980ff0a57c4d06fb1)]:
  - @ascii-fx/gpu@0.4.0
  - @ascii-fx/core@0.4.0

## 0.3.1

### Patch Changes

- Updated dependencies [[`9299da6`](https://github.com/Amir-Abushanab/ascii-fx/commit/9299da6259d8f0b20ad56360212aba4cd05b7722)]:
  - @ascii-fx/gpu@0.3.1
  - @ascii-fx/core@0.3.1

## 0.3.0

### Patch Changes

- Updated dependencies [[`79dda82`](https://github.com/Amir-Abushanab/ascii-fx/commit/79dda828e89d69d8e7b0f11527507fb9087f8096), [`79dda82`](https://github.com/Amir-Abushanab/ascii-fx/commit/79dda828e89d69d8e7b0f11527507fb9087f8096)]:
  - @ascii-fx/core@0.3.0
  - @ascii-fx/gpu@0.3.0

## 0.2.0

### Minor Changes

- [#1](https://github.com/Amir-Abushanab/ascii-fx/pull/1) [`0a58244`](https://github.com/Amir-Abushanab/ascii-fx/commit/0a58244f4ad2549489e2b9abebba4e59aa7c82ab) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - React: add `onError` to `<AsciiImage>`, `<AsciiVideo>` and `<AsciiCanvas>`.

  The components already degrade correctly when the renderer cannot be built — the `<img>`/`<video>` fallback is on screen and stays there — but they discarded the error `useAscii` had already computed, so an app had no way to tell a silent degrade from a success. Hook users could read `error` off `useAscii`; component users had nothing. `onError` fires once per distinct failure, for both a failed renderer init and a GPU device loss that could not be recovered from.

### Patch Changes

- [`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Add `chromatic-v1`: matching for glyph sets whose colour is baked into the glyph, such as colour emoji.

  `structural-v1` matches a 1-bit mask and fits colour to it — with foreground and background free, the best colours for a mask are the means of its two sample sets, which is what makes its rerank exact. A colour glyph leaves nothing to fit, so `chromatic-v1` compares a cell's 64 reduced samples against the glyph's own, composited over the backdrop it will be drawn on. It is a separate algorithm rather than an approximation: no flat path, no polarity, and no candidate prefilter. `ALGORITHM.md §C` is normative.

  - `@ascii-fx/core` — `matchFrameChromatic`, `matcher: 'chromatic'`, the `'glyph'` colour mode (frames carry no colour planes), optional hysteresis for video, `chromatic` profile data, and compositing for glyph-coloured frames.
  - `@ascii-fx/compiler` — `buildChromaticProfile` builds a profile from decoded colour images rather than a font, carrying an RGBA atlas alongside the coverage plane so the profile still works with the mask-fitting matchers.
  - `@ascii-fx/gpu` — a WebGPU matcher parallel over glyphs rather than samples, an RGBA atlas with its own mip chain, and a compositor branch. Held to the CPU oracle bit-for-bit by the conformance suite.
  - `@ascii-fx/react` — `matcher` and `hysteresis` reach the memo key, so changing either re-runs matching.

  `ColorMode` gains `'glyph'`; it is an output mode, and passing it to a mask-fitting matcher is an error rather than a silent fallback.

- [`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Recover from GPU device loss instead of silently rendering nothing.

  A `GPUDevice` can be taken away at any point — a browser reclaims it under memory pressure, the GPU process crashes, a driver resets. Nothing throws when it happens: submits against a lost device are validly dropped. The renderer kept its loop running, kept reporting a grid and a frame rate, and left whatever was last presented sitting on the canvas, so the failure looked like a healthy renderer with a frozen picture.

  The WebGPU renderer now watches `device.lost` and rebuilds in place on a fresh device, reconfiguring the same canvas context. `captureFrame()` waits out a rebuild rather than reading back through the dead device. When a replacement cannot be acquired the new `onDeviceLost` option fires, so the caller can swap in a fresh `<canvas>` and continue on the CPU matcher — recovery cannot cross backends by itself, since an element is bound to its first context type for good.

  Also fixes `backend: 'auto'` failing outright when WebGPU initialisation got far enough to acquire the canvas context and then failed — on a browser with a partial implementation, that bound the canvas to `'webgpu'` and left the CPU fallback with no context to take. The context is now acquired last, after everything that can fail.

  `@ascii-fx/react` handles the whole path on its own: `useAscii` now returns a `canvasKey` that changes when the canvas has to be replaced, and `<AsciiImage>`/`<AsciiVideo>`/`<AsciiCanvas>` apply it. A device loss the renderer cannot recover from remounts the canvas, which lets `backend: 'auto'` run again and land on the CPU matcher — previously `auto` chose once at construction and a GPU that died later left the component on a dead renderer. Three unrecovered losses in a row stop the cycle and surface an error instead.

  Also surfaces WebGPU failures that are not device loss. WebGPU validates `createBuffer`, `createTexture`, `createBindGroup` and every dispatch silently — errors go to an error scope or `uncapturederror`, never to a throw — so a browser whose limits or WGSL support differ could accept the whole of setup and then render nothing, while the renderer reported backend `webgpu` at a healthy frame rate. Setup now runs inside validation and internal error scopes and throws if either reports, which lets `backend: 'auto'` fall back to the exact CPU matcher; run-time errors reach the new `onError` option, which logs by default instead of vanishing.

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

- [#1](https://github.com/Amir-Abushanab/ascii-fx/pull/1) [`0a58244`](https://github.com/Amir-Abushanab/ascii-fx/commit/0a58244f4ad2549489e2b9abebba4e59aa7c82ab) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - React: reduced-motion reads correctly on the first client render, and `<AsciiVideo>` reliably pauses on unmount.

  `usePrefersReducedMotion` moves from state-plus-effect to `useSyncExternalStore`. It used to render `false`, then set the real value in an effect — so a user who asks for reduced motion got one animated frame and a re-render before the preference took hold. The store form reads the media query on the first client render and declares an explicit `false` server snapshot, so hydration still matches.

  The continuous-playback cleanup captured the media element at effect setup instead of reading `mediaRef.current` at teardown, where React may already have detached the ref and the `pause()` would silently no-op.

- Updated dependencies [[`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb), [`88d73f6`](https://github.com/Amir-Abushanab/ascii-fx/commit/88d73f62a990e9a1fa0cc03a740d81d5bbf774fb), [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2), [`7a97a32`](https://github.com/Amir-Abushanab/ascii-fx/commit/7a97a3262271b58d211897aece93ffdd69ce4ee0), [`6a9cf29`](https://github.com/Amir-Abushanab/ascii-fx/commit/6a9cf2924e69b8591e69213c7ac90662401e1d96), [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2), [`f471dd9`](https://github.com/Amir-Abushanab/ascii-fx/commit/f471dd98f2485e5b2c06c2924da5a8b6ba6f29a2)]:
  - @ascii-fx/core@0.2.0
  - @ascii-fx/gpu@0.2.0
