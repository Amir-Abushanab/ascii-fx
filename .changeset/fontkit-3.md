---
'@ascii-fx/compiler': patch
'@ascii-fx/react': patch
---

`@ascii-fx/compiler` now depends on fontkit 3 (was 2), so shaped glyphs come out the way HarfBuzz shapes them in more cases. In the Thai fixtures one cluster changes: `ก่ำ` (a tone mark over sara am) now places the nikhahit and the tone mark where HarfBuzz does; fontkit 2 stacked them in the wrong order and lifted the nikhahit. Fonts that set `useTypoMetrics` now take their ascent, descent and line gap from the typo metrics, as HarfBuzz and browsers do. Profiles built before still load; rebuild one to pick up the corrected glyphs.

`useAscii` keeps its latest options in a ref written from an effect rather than during render. Nothing observable changes.
