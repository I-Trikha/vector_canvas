# Vector Canvas

A single-user vector design editor in the browser: TypeScript (strict), React, Vite and plain Canvas 2D, with no canvas libraries.

## Setup

Requires Node 22 or later.

```bash
npm install
npm run dev                      # editor at http://localhost:5173, benchmark at /bench.html
npm run typecheck
npm test                         # Vitest unit tests
npx playwright install chromium  # once
npm run test:e2e                 # builds, serves and drives the app
npm run build && npm run bench   # headless benchmark, writes benchmarks/results.json
```

## Using it

| Action | Input |
|---|---|
| Tools | V select, H hand, R rectangle, O ellipse, L line, P pen, T text |
| Pan / zoom | Scroll, Space-drag or middle-drag / Ctrl or ⌘ + scroll, pinch |
| Fit / 100% | Shift+1 / 0 |
| Multi-select | Shift-click or drag a marquee |
| Constrain | Shift while drawing, moving, resizing or rotating |
| Resize from centre | Alt |
| Enter a group, edit text | Double-click |
| Undo / redo | Ctrl/⌘+Z / Ctrl/⌘+Shift+Z or Ctrl+Y |
| Group / ungroup | Ctrl/⌘+G / Ctrl/⌘+Shift+G |
| Duplicate / delete | Ctrl/⌘+D / Delete |
| Reorder | `]` `[` step, Shift for front/back, or drag in the layers panel |
| Nudge | Arrows (Shift = 10) |

## Architecture

```mermaid
flowchart TD
  subgraph ui [ui: React]
    Panels[Toolbar, Layers, Properties]
    View[CanvasView]
  end
  subgraph editor [editor: no DOM]
    Ctl[Editor: selection, tools, gestures]
  end
  subgraph core [core: pure model]
    Edits[edits: intent to operations]
    Hist[History: commands]
    Doc[VectorDocument]
    Scene[Scene: world matrices, paint order]
    QT[Quadtree]
  end
  subgraph render [render]
    Sched[RenderScheduler rAF]
    Canvas[renderer, overlay]
    Export[SVG, PNG]
  end
  Save[persistence: Autosave to IndexedDB]

  Panels --> Ctl
  View --> Ctl
  Ctl --> Edits
  Ctl --> Hist
  Hist -->|apply operations| Doc
  Ctl -->|drag previews| Doc
  Doc -->|change events| Scene
  Scene --> QT
  Doc -->|change events| Ctl
  Ctl -->|request redraw| Sched
  Sched --> Canvas
  Canvas -->|visible items| Scene
  Export --> Scene
  Doc --> Save
```

| Folder | Contents | Depends on |
|---|---|---|
| `src/core` | Matrices, node types, operations, history, quadtree, scene, serialization | nothing |
| `src/render` | Camera, canvas renderer, overlay, scheduler, SVG and PNG export | core (overlay reads editor state) |
| `src/editor` | Input handling and commands | core, render camera and bounds |
| `src/persistence` | IndexedDB and debounced autosave | nothing |
| `src/ui` | React components | all of the above |
| `src/bench` | Benchmark page | core, render |

## Design decisions and trade-offs

**Three operations.** Every document change is an `insert`, `remove` or `update` in plain JSON. `update` stores before and after values, so inversion needs no document access, and a batch either applies fully or rolls back. Higher-level edits (group, reorder, duplicate) are pure functions that emit these. The cost: operations are verbose, and a command that touches 5,000 objects keeps 5,000 records.

**Commands over operations.** `History` holds commands with `execute` and `undo`. A drag applies preview operations directly and records one command on release; Escape reverts it. Slider, colour and nudge runs merge into one step. History is capped at 200 steps and is not persisted.

**Ready for collaboration, not collaborative.** Stable random ids, serializable operations and fractional-index ordering mean a reorder rewrites one key instead of renumbering siblings. Real-time editing would still need conflict resolution, unique order keys across clients, per-user undo, and checks for concurrent delete or reparent.

**One affine matrix per node.** Move, rotate and resize all compose matrices, and groups pass them to children. Shapes keep their original `width`/`height`. Resizing a rotated child as part of a multi-selection can shear it, which is correct affine behaviour but can surprise. Paths are built under the object matrix and stroked under the view matrix, so stroke width stays even under non-uniform scale (text is the exception).

**Loose quadtree.** An item is placed by its centre in a cell at least its size, and each cell searches an area twice its width. This stops items on split lines collecting at the root. The root doubles on demand, so the canvas is unbounded. The trade-off is that queries visit somewhat more cells than a tight tree.

**Incremental scene.** World matrices, bounds and index entries update only for changed subtrees. Paint order is rebuilt in O(n) after structural, order, visibility, lock or opacity changes.

**Full redraw, only when dirty.** There are no dirty rectangles or tile caches. Requests coalesce into one `requestAnimationFrame`; an idle editor draws nothing. When more than a quarter of the document is visible, culling walks the ordered list instead of sorting query results.

**Level of detail.** On the interactive canvas, text under 4 px is drawn as a faint block and strokes under 0.5 px on filled shapes are skipped. Exports are always full detail.

**Hit-testing** narrows candidates with the quadtree, then tests the world-space outline (ellipses as 64 segments).

**React stays out of the hot path.** The editor is a plain class; components subscribe to the specific values they show. The layers list is virtualised.

## Performance

Measured on 5 December 2026 (UTC) in **headless Chromium with software rendering** (llvmpipe, no GPU) on a 2-core Intel Xeon at 2.1 GHz, DPR 1, 1280×720 canvas. These numbers say nothing certain about your hardware; open `/bench.html` to measure it. Raw data is in `benchmarks/` (`results-run1.json`, `results-run2.json`, and `results.json` for the third run, on the final code).

### Quadtree against linear scan (µs per query, three runs)

Both paths run the same precise shape test and returned identical results (0 mismatches).

| Objects | Hit: quadtree | Hit: linear | Cull 800×800: quadtree | Cull: linear |
|---:|---:|---:|---:|---:|
| 1,000 | 1.9–2.1 | 9.9–10.6 | 15.5–16.5 | 10.0–12.5 |
| 5,000 | 2.9–3.1 | 45.8–48.2 | 18.5–21.0 | 47.5–49.5 |
| 20,000 | 2.7–3.0 | 113–131 | 22–23 | 197–205 |

The quadtree is **slower** than a linear pass for culling at 1,000 objects. It pays off at larger sizes.

### Frame rate with 5,000 objects (three runs; 60 is the cap)

| Scenario | FPS | p95 frame (ms) |
|---|---:|---:|
| Renderer only: pan, all 5,000 visible | 57.1–59.7 | 16.8–33.3 |
| Renderer only: zoom from fit to 4× | 58.4–60 | 16.7–16.8 |
| Renderer only: pan at 100% (about 160 visible) | 60 | 16.7–16.8 |
| Full app: pan, nothing selected | 58.4–60 | 16.8 |
| Full app: pan, all selected | 57.1–59.3 | 16.8–33.3 |
| Full app: drag one object, all visible | 50.5–56.5 | 33.3–33.4 |
| Full app: drag all 5,000 objects | **20.7–33.2** | 33.4–83.2 |

Panning and zooming come close to the 60 FPS target here but do not hold it on every frame. Dragging the whole document misses it clearly.

**Effect of level of detail.** One earlier run without it (`benchmarks/results-without-lod.json`) gave 32.5 FPS panning with all 5,000 visible and 38.3 FPS zooming.

The "full app" scenarios drive the editor's camera and pointer methods from `requestAnimationFrame`; they do not include browser input-event delivery.

## Testing

- Unit tests cover matrices, order keys, the quadtree against brute force, operations and rollback, undo/redo, grouping and reordering, hit-testing against a linear scan, file validation, editor gestures, SVG escaping, scheduler and autosave.
- End-to-end tests cover drawing, transforming, undo/redo, properties, layers, inline text, reload persistence, import/export, pan/zoom, idle rendering and 5,000 objects.

## Known limitations

- Tested only in headless Chromium. No Firefox, Safari, real-GPU or touch testing; no pinch gesture on touch screens; side panels are fixed width.
- Dragging or editing thousands of objects at once is slow: each frame updates every node and index entry.
- Opacity on a group multiplies into each child, so overlapping children show through. This applies to canvas, PNG and SVG alike.
- Text is a single font and left aligned, with no wrapping or rich styles. SVG text may differ slightly between viewers. Text hit-testing uses its box.
- Fill and stroke are solid `#rrggbb` colours; no gradients, shadows, images or alignment guides. No path point editing, copy/paste or snapping to objects.
- Mixed selections show the first object's style in the properties panel.
- PNG export is scaled down for very large drawings (8,192 px per side, 32 MP).
- One document per browser. Two open tabs overwrite each other (last save wins). A change made within about 400 ms of closing the tab can be lost.
- Autosave rewrites the whole document each time.
- JSON import is limited to 50 MB and 100,000 nodes.
- The layers panel has no keyboard-only reordering by drag; use `[` and `]`.
