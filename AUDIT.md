# Codebase Audit — `hextorus`

**Date:** 2026-05-03
**Scope:** Full repository audit of source, configuration, dependencies, and tests.
**Branch audited:** `claude/codebase-audit-report-MpSM3` (HEAD `5a2b6bf`)

## 1. Project Overview

`hextorus` is a small Vite + Three.js single-page demo that morphs a hexagonal grid through a sequence of geometric transformations (flat sheet → cylinder → twisted cylinder → torus). UI is controlled via `dat.gui` and a single HTML `Restart` button. Postprocessing applies a bloom pass, and `OrbitControls` provides camera interaction. The demo is published via `gh-pages`.

Lines of source (excluding `node_modules`, lockfile): ~1,845 across 18 files.

| Area | Files |
|---|---|
| Entry/scene | `src/main.js` (373 LOC) |
| Tile abstraction | `src/GridTile.js` (391 LOC) |
| Math/geometry helpers | `src/torusUtils.js` (351 LOC) |
| Tests (ad-hoc, unwired) | `src/test-*.js`, `src/test-*.cjs` (8 files, ~325 LOC) |
| Dead/legacy | `src/main_old.js` (230 LOC), `src/counter.js`, `public/vite.svg`, `src/javascript.svg`, `src/style.css` |
| Build | `vite.config.js`, `package.json`, `index.html` |

---

## 2. Severity Summary

| Severity | Count | Topics |
|---|---|---|
| **High** | 4 | Broken test suite (API drift), dead `main_old.js` imports a non-existent symbol, `npm audit` reports 3 high-severity advisories, undefined `clone()` fields will throw on `deepCopy=true` |
| **Medium** | 8 | Misleading `interiorIdx` partition, stale normals on interior/border meshes after morph, fragile `Restart`-button binding, `style.css`/`counter.js`/SVG assets are never loaded, unused dependency `delaunay-triangulate`, `gsap` only used by dead `main_old.js`, leftover `console.log` calls in hot paths, hardcoded `base: '/hextorus/'` Vite path |
| **Low** | 12+ | Unused constants, duplicate import line, missing README/lint/CI, inconsistent comment hygiene, fixed 4:3 aspect with no responsive camera, possible large-`dt` skip on tab-resume, etc. |

---

## 3. High-Severity Findings

### 3.1 Test suite is silently broken (API drift)
The test files in `src/test-*.js` were written against an earlier version of `torusUtils.js` and no longer match the current API. None of them are wired up to a runner (no `test` script in `package.json`, no Jest/Vitest config), so the breakage is invisible in CI.

Examples:

- **`test-F01_morph.js`** (and `test-F12_morph.js`, `test-F23_morph.js`) call the morph functions with an *array of points*:
  ```js
  const tp = [[Math.PI/4, Math.PI/2]];
  const out = F01_morph(tp, 0);
  out[0].forEach(...)            // expects [[x,y,z],...]
  ```
  but the implementation in `torusUtils.js:252` takes a single `[t1, t2]` and returns a single `[x, y, z]`. Destructuring `[t1, t2] = [[π/4, π/2]]` yields `t1 = [π/4, π/2]`, `t2 = undefined`, producing `NaN`.

- **`test-F01_morph.js`** test 1 expects `[nphi, 0, v]` for the flat sheet (p=0), but the implementation returns `[nphi, -1, v]` (`torusUtils.js:262`).

- **`test-gridCellPdf.js`** calls `gridCellPdf(X, Y, [0, 0], 0.1)` with separate X/Y meshgrids (4 args), but the current signature is `gridCellPdf(points, phase, sigma)` with a single array of `[x,y]` pairs (`torusUtils.js:182`).

- **`test-euclidean2torus.cjs`** is a `.cjs` `require()` test importing from an ESM file with `"type": "module"`. Running it under Node will fail with `ERR_REQUIRE_ESM`.

**Recommendation:** Either delete the stale tests or rewrite them against the current API and add a Vitest config + `npm test` script.

### 3.2 `main_old.js` references a non-existent export
`src/main_old.js:12` imports `simulateGridCells` from `./torusUtils.js`, but no such symbol is exported (only `gridCellPdf` exists). The file would throw on first load. It is currently dead because nothing imports it, but it pollutes the source tree, confuses readers, and is the only consumer of the `gsap` dependency.

**Recommendation:** Delete `main_old.js`, then drop `gsap` from `package.json`.

### 3.3 `GridTile.clone({ deepCopy: true })` will throw
`GridTile.js:332` does `c.edgeGeom = c.edgeGeom.clone()`, but `edgeGeom` is never assigned in the constructor (only referenced in commented-out blocks at `:283-290` and `:347-355`). For the default `clone()` call this is a silent `undefined` copy; if anyone passes `deepCopy = true`, it throws `TypeError: Cannot read properties of undefined (reading 'clone')`. The same applies to `edgePos`, `boundaryTP`, `edgeMat`, `edgeMesh`.

**Recommendation:** Remove the dead `edge*`/`boundaryTP` references entirely (they are leftovers from an earlier boundary-edge feature).

### 3.4 `npm audit`: 4 vulnerabilities (3 high, 1 moderate)
```
vite       <=6.4.1     high     (5 advisories – path traversal, FS deny bypass, WebSocket file read)
rollup     4.0.0-4.58  high     (path traversal arbitrary file write)
picomatch  <=2.3.1     high     (ReDoS via extglob, method injection)
postcss    <8.5.10     moderate (XSS via unescaped </style>)
```
All four are transitive (or, for `vite`, direct) dev-dependencies used only at build time, so production exposure is limited — but the dev server itself is vulnerable when developers run `npm run dev`. `npm audit fix` resolves all of them.

**Recommendation:** Run `npm audit fix` and bump `vite` to ≥6.4.2.

---

## 4. Medium-Severity Findings

### 4.1 `interiorIdx` is mis-partitioned (`GridTile.js:130-138`)
```js
for (let i = 0; i < faceIdx.length; i += 3) {
  const a = faceIdx[i], b = faceIdx[i+1], c = faceIdx[i+2];
  if (borderVerts.has(a) || borderVerts.has(b) || borderVerts.has(c)) {
    borderIdx.push(a, b, c);
  }
  interiorIdx.push(a, b, c);   // <-- always runs
}
```
The `interiorIdx.push` is outside the `if`, so `interiorGeom` contains *every* triangle, not just interior ones. The visual output may still be correct (the border mesh overlays a white frill on top of the colored mesh), but the variable name is misleading and the cost of double-rendering border triangles is paid every frame. If this is intentional, rename to `allIdx`/`tileIdx`; if not, add an `else`.

### 4.2 Stale normals on `interiorGeom` / `borderGeom` after morphing
`setTransform()` (`GridTile.js:271`) updates `faceGeom`'s position attribute and recomputes its vertex normals. `interiorGeom` and `borderGeom` *share* the position attribute (same backing buffer) but each has its **own** normal attribute set at construction time (`:144`, `:150`). Those normals are never recomputed after a morph step, so the `MeshPhongMaterial` lighting on the interior mesh is computed against the *flat-tile* normals throughout the entire animation. With the current `AmbientLight(intensity=3)` setup the effect is barely visible, but any future directional lighting will reveal it.

**Fix:** Call `this.interiorGeom.computeVertexNormals()` (and optionally `borderGeom`) at the end of `setTransform`, or share a single normal attribute across all three geometries.

### 4.3 `Restart` button binding is fragile (`main.js:124-128`)
```js
document.querySelectorAll('button').forEach(btn => {
  if (btn.textContent.trim() === 'Restart') btn.addEventListener('click', controls.restart);
});
```
Matches *any* button with text `Restart`, including any future button dat.gui or a downstream embedder may add. Bind by `id` instead: `document.getElementById('resetBtn').addEventListener(...)`.

### 4.4 Vite-template assets are dead weight
`src/style.css`, `src/counter.js`, `src/javascript.svg`, and `public/vite.svg` are scaffolding from `npm create vite`. None are imported by `index.html` or any JS file, but they confuse new readers (e.g. `style.css` looks like the active stylesheet but is never linked). Delete them.

### 4.5 Unused dependency `delaunay-triangulate`
Listed in `package.json` but never imported. Triangulation uses `delaunator`. Remove it.

### 4.6 `gsap` is only used by the dead `main_old.js`
After removing `main_old.js` (see 3.2), drop `gsap` too.

### 4.7 Stray `console.log` in hot paths
`GridTile.js:46-48` logs `'this.seamType'` and `'Overlapping seams...'` on every tile construction (~91 logs per `rebuildTiles()` for `NTILE_RINGS=5`). This noise also shows up in production builds. Remove or gate behind a `DEBUG` flag.

### 4.8 Hardcoded GitHub-Pages base path (`vite.config.js`)
```js
base: '/hextorus/'
```
breaks `vite preview` for forks/local hosts at root and silently 404s assets. Conditionalise:
```js
base: process.env.GITHUB_PAGES ? '/hextorus/' : '/'
```
or set via the `deploy` script env.

---

## 5. Low-Severity Findings & Code-Quality Notes

1. **Unused constants in `main.js`:** `FPS = 60` (line 46) and `POINT_SIZE = 3` (line 51) are declared but never read; the commented `NTILE_I` (line 52) should be removed.
2. **Duplicate import line (`main.js:3-4`):** `import {...} from 'postprocessing'` followed immediately by another `import { KernelSize } from 'postprocessing'`. Collapse into one statement.
3. **`hexPhaseTile` and `wrapToRhombus`** in `torusUtils.js` are exported but only used by tests / nowhere. Either consume them or remove (they have no other call sites in production code).
4. **`gridNodes` for-loop oddity (`torusUtils.js:39-42`):** the conditional `nIndTot === 0 || a !== nRings` is always equivalent to `a !== nRings` (since `nIndTot = 6*nRings`, so `nIndTot === 0 ⇒ nRings === 0 ⇒ outer loop never runs`). Simplify.
5. **`scaleFactor` undefined-when-used path in `GridTile.js`:** if `seamType` is neither `'overlapping'` nor anything else, `scaleFactor` is `undefined` (the `else` is fine, but a typo in `seamType` falls through to `'exact'` silently). Add a default and/or warn.
6. **`shape` branch missing `else`:** if `options.shape` is misspelled (e.g. `'rombus'`), `Pv`, `spacing`, and `this.torusCoords` are never assigned and downstream code throws. Default to `'hexagon'` (already does via `||`) and validate.
7. **`onWindowResize` only sizes the composer, not the camera aspect** (`main.js:262-268`). Camera is fixed to 4:3 — if that is intentional, add a comment; if not, update `camera.aspect` and call `updateProjectionMatrix()`.
8. **Animation can skip stages if the tab is backgrounded** (`main.js:283-372`). When `requestAnimationFrame` resumes after a long pause, `dt` may exceed multiple stage durations, but only one stage advance happens per frame. Loop through `while (dt >= dur)` instead, or compute the new stage from elapsed time.
9. **`renderer.setPixelRatio` called twice** (`main.js:266` and `:281`) with the same value — once is sufficient.
10. **Comment hygiene:** Several large commented-out blocks in `GridTile.js` (lines 21-30, 283-290, 339-347, 355) and `torusUtils.js` (50, 59, 238) accumulate dead code. Delete or convert to JSDoc.
11. **No README, no linter (ESLint), no formatter config (Prettier), no CI.** A 1.8k-LOC visual demo can survive without these, but a project audited and shipped to GitHub Pages benefits from at least an ESLint config and a CI workflow that runs `vite build` on every push.
12. **`document.body.appendChild(renderer.domElement)`** even though `index.html` provides `<div id="container">`. `main_old.js` used the container correctly; `main.js` ignores it. Pick one and align the markup.
13. **`hsv2rgb` returns `undefined` for the unreachable default** (`main.js:11-26`) — fine in practice (`Math.floor(h*6) % 6` ∈ {0..5} when `h ∈ [0,1)`), but a stray `h = 1.0` input returns `undefined` and silently corrupts the color buffer. Add a `default: return [v, t, p]`.

---

## 6. Dependency Inventory

```
dependencies:
  dat.gui              0.7.9     used (main.js)
  delaunator           5.0.1     used (torusUtils.js)
  delaunay-triangulate 1.1.6     UNUSED  ← remove
  gsap                 3.13.0    only used by main_old.js (dead) ← remove
  postprocessing       6.37.3    used (main.js)
  three                0.176.0   used everywhere

devDependencies:
  gh-pages             6.3.0     used (deploy script)
  vite                 6.3.5     used; bump to ≥6.4.2 (security)
```

`dat.gui` itself is unmaintained as of 2024; consider migrating to `lil-gui` (drop-in replacement, same API).

---

## 7. Recommended Action Plan (in priority order)

1. **Run `npm audit fix`** (resolves the 3 high + 1 moderate advisories).
2. **Delete dead files:** `src/main_old.js`, `src/counter.js`, `src/style.css`, `src/javascript.svg`, `public/vite.svg`.
3. **Drop unused deps:** `delaunay-triangulate`, `gsap`.
4. **Clean `GridTile.js`:** remove `edgeGeom`/`boundaryTP`/`edgeMat`/`edgeMesh`/`edgePos` references (constructor + `clone()`); rename `interiorIdx` → `allIdx` (or fix the partition); strip `console.log`s.
5. **Fix `setTransform` normals:** recompute `interiorGeom`/`borderGeom` normals (or share a single attribute).
6. **Replace fragile button binding** with `getElementById('resetBtn')`.
7. **Either delete or rewrite `src/test-*.js`** so the suite reflects the live API; add `"test": "vitest run"` (or similar) to `package.json`.
8. **Make `vite.config.js` base path conditional**, add a minimal `README.md` (purpose, run/build/deploy commands), and a basic ESLint config.
9. **Tidy `main.js`:** remove `FPS`/`POINT_SIZE`/`NTILE_I`, collapse the duplicate `postprocessing` import, drop the duplicate `setPixelRatio` call, and fix the tab-resume stage-skip with a `while (dt >= dur)` loop.

---

## 8. Strengths

- **Clear module boundaries:** geometry helpers (`torusUtils.js`), tile abstraction (`GridTile.js`), and scene/animation logic (`main.js`) are well separated.
- **Sound math:** the morph chain `F01 → F12 → F23` is documented with parameters and anchor options; `gridCellPdf` and `euclidean2torus` are well-commented.
- **Reasonable rendering choices:** disabling `frustumCulled` for morph-driven meshes, using `polygonOffset` on the border overlay, sharing position attributes between face / wire / points geometries — all good Three.js hygiene.
- **Small, dependency-light** for what it does (six runtime deps, all justified after pruning).

The codebase is in good shape overall. The biggest concrete wins are: delete dead scaffolding, fix or delete the test suite, and run `npm audit fix`.
