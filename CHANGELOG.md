# Changelog — Eper fork

This is the copy of [foliate-js](https://github.com/johnfactotum/foliate-js) used
by Eper. Its `eper` branch is based on upstream `main` at `78914ae`; upstream
`main` in this fork stays untouched, and entries here describe only what the
`eper` branch adds on top.

Newest first.

## 2026-12-11 — section safety and media-overlay highlighting

- **`view.js`: media overlay highlights the right section (#167).** The
  `highlight` handler used `.find(x => x.index = resolved.index)`, an
  assignment instead of a comparison. With `resolved.index === 0` the predicate
  was always falsy, so `find()` returned `undefined` and destructuring `{ doc }`
  threw; for other indices it returned the first rendered document and
  overwrote its `index`. It now uses `===`. Verified with a synthetic media
  overlay spanning sections 1, 0 and 2.
- **`paginator.js`: never lay out a document without a `<body>` (#170, #150).**
  `Paginator.render()` only checked that a view existed. A `ResizeObserver`
  callback or an attribute change (`flow`, `max-inline-size`, …) can land while
  a new section is still parsing, or after the view was detached, and
  `columnize()` / `scrolled()` / `setImageSize()` then dereference
  `doc.body`. `render()` now returns early unless
  `this.#view?.document?.body` exists. The load handler already calls
  `render(layout)` once the document is ready, so no layout is lost.
- **`paginator.js`: guard the other body dereferences on the same path.**
  `View.expand()` and `View.destroy()` now tolerate a missing document or
  body, and the two background lookups (`matchMedia` listener and the
  `requestAnimationFrame` in `setStyles()`) skip a bodyless document. These are
  the remaining uncaught `TypeError`s from the same race.

## 2026-12-10 — vendored bundles

- pdf.js 5.5.207 → **6.5.438**, including `pdf.mjs`, the worker, source maps,
  cmaps, standard fonts, and the text/annotation-layer CSS from the matching
  release tag.
- zip.js 2.8.22 → **2.25.1**.
- fflate 0.8.2 → **0.8.4**.
- `package.json` / `package-lock.json` pins updated to match.

Rebuild with `tools/update-foliate-js-deps.sh` in the Eper checkout, and verify
with `tools/format-check/` (PDF, CBZ, fflate) and `tools/foliate-js-check/`
(section layout and media overlay).
