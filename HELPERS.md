# What already exists

An index of every shared helper, so the next person does not write one that is already here.

It exists because that kept happening. `clearLiveOverlay` was reimplemented by hand in four
places while the real one sat two hundred lines below them; the timeline gutter width had seven
copies; the current-cut lookup had thirteen, under five names. None of that was carelessness — a
four-thousand-line component does not announce what it already has.

`scripts/helper-index.mjs` runs in `npm run check` and fails when a shared export is missing from
this file, or when a row here names something that no longer exists. A document nobody updates is
worse than none: it teaches you to distrust it, and then you stop looking.

Each row says what the helper is **for** and, where it matters, **what goes wrong without it** —
that second part is usually the reason it exists.

## `src/core/bitmapRefs.ts`

Which stored bitmaps are still reachable, for garbage collection.

| | |
|---|---|
| `collectUsedBitmapIds` | Every bitmap id still referenced by anything that can bring it back: the cuts, the undo history, the cut clipboard, the lasso clipboard and the live selection. Freeing something an undo still needs is not a leak, it is an undo that comes back blank. |
| `unusedBitmapIds` | Ids present in the store that nothing references any more. |

## `src/core/api.ts`

Talking to the local project server. The only thing these add to `fetch` is the check `fetch` does
not do: a 404 or a 500 is a perfectly good response as far as it is concerned, and it rejects only
when the network itself fails. That is not hypothetical tidiness - before the asset path had this
check, a 404 came back as a Blob of `{"error":"not found"}` and was written into a project as a
frame's image data.

| | |
|---|---|
| `apiFetch` | A JSON endpoint, or throw on any status that is not ok. |
| `fetchAsset` | One stored binary asset - a frame, the audio, the reference video - as a Blob, or throw. |
| `putAsset` | Upload one asset as a Blob rather than base64, throwing the caller's own message so it can be localised and numbered. A legacy dataURL is fetched back into a Blob first. |
| `retryDelayMs` | How long to wait before retrying a request the server rate limited. Believes `Retry-After`, falls back to doubling without it, and clamps both ends — never under 200ms, so it cannot busy-loop against the thing that just asked to be left alone, and never over five seconds, so a wild header cannot stall a save. A save costs one write per frame, so any ceiling can be reached by a big enough project; waiting makes that slower rather than impossible. |

## `src/core/brushSize.ts`

How wide a brush may be, and how a keystroke changes it. The range was written twice - once for
typing a size, once for the shortcut - which is the shape the canvas zoom bug had before one copy
was edited and the other was not.

| | |
|---|---|
| `BRUSH_MIN` | One pixel. |
| `BRUSH_MAX` | Two hundred. The slider stops at 80 on purpose and shows `min(80, size)` past that, because a slider spanning the whole range puts every ordinary size in its first fifth. |
| `clampBrush` | A width the app will accept: a whole number inside the range, and never NaN. |
| `brushUp` | A quarter wider, plus one. The plus one is not decoration - 1 x 1.25 rounds back to 1, so without it the shortcut does nothing at the sizes where a single pixel matters most. |
| `brushDown` | The mirror of it, which was missing: 2 / 1.25 rounds back to 2, so the shortcut for a smaller brush did nothing at all at size 2. Takes at least one pixel off, so the key always moves. |

## `src/core/canvasSize.ts`

How large a project's canvas is allowed to be. The custom-size prompt already clamped to these two
numbers as literals; the loader clamped nothing, so the limits applied to what a person can type
and not to what a file can say - and a file is the easier of the two to get a wrong number into.

| | |
|---|---|
| `CANVAS_MIN_EDGE` | 64px. Below this there is nothing to draw on. |
| `CANVAS_MAX_EDGE` | 8192px. A canvas costs width x height x 4 bytes and is held more than once, so 8192 square is already 268MB a copy. |
| `clampCanvasSize` | A size the app can actually allocate, or null when there isn't one here. Half a size counts as none: a width with no height gives a canvas of NaN, which fails far away from here. |
| `DEFAULT_CUT_DURATION` | How long a new cut lasts, in seconds. |
| `CANVAS_W` | The document's pixel size, 1920x1080. The canvas element is scaled by CSS; drawing coordinates are always these. |
| `targetCanvasFor` | Which canvas a video import should land in. A vertical clip dropped into a landscape canvas is mostly empty margin, so the import can match the source instead, or be pinned to one of the two shapes people actually publish. |

## `src/core/camera.ts`

Camera moves: presets, drawn paths, and the transform they resolve to.

| | |
|---|---|
| `applyCamera` | Put the camera onto a 2D context. The caller owns the save/restore. Reads as: move the origin to the middle of the frame, scale and tilt about it, then shift so the camera's centre is the thing sitting there. |
| `CAMERA_DEFAULT` | No camera at all: the default, and what every existing project has. |
| `CAMERA_PRESETS` | The fixed moves. Each returns the same shape a hand-drawn camera produces, so nothing downstream has to know which one it came from. Keyed by id; the label is a translation key resolved by the UI. |
| `computeCamera` | Where the camera is at a normalised time through the cut. |
| `cameraShake` | A handheld wobble: two sine waves per axis at ratios that never line up, so it does not visibly repeat, and the axes out of phase so it is not a diagonal slide. Deterministic — the export repaints the same frames, so anything random would shake differently in the file than on screen. Driven by seconds, not by progress through the cut. |
| `resolveCamera` | Resolve a camera setting into the path and zoom range actually used. A drawn path wins over the preset's own, so somebody can pick "ken burns" for its zoom and then replace the movement without losing the zoom. |
| `zoomForDrift` | The smallest zoom at which a camera may sit that far off centre without the frame running off the artwork. |
| `cameraStart` | Where the move begins — the start of the path, or the middle of the artwork when it has none. What the frame guide is drawn around, so a placed shot shows its own position rather than the canvas centre. |
| `cameraMovedTo` | The camera patch for "put the shot here", from dragging the frame guide. An existing move is **translated**, not replaced: the shape of the move is the part that took effort, where it happens is the part being dragged. A preset's path is not stored, so dragging one pins it at the new centre. |

## `src/core/canvasFrame.ts`

The artwork and the picture that comes out of it, as two sizes rather than one. A document that
never sets a frame has frame == canvas, which is every project today, and every function here is
the identity in that case.

| | |
|---|---|
| `frameGeometry` | A document's `{cw, ch, fw, fh}`, with the frame defaulting to the canvas and junk sizes falling back rather than propagating NaN. Read geometry through this rather than off the document — that is what makes the default free for old projects. |
| `hasRoom` | Whether there is anywhere to go: artwork outside the frame on at least one axis. The question to ask before offering a camera move. |
| `fitZoom` | The zoom at which the whole canvas is visible inside the frame. Below 1 when the canvas is bigger. |
| `windowSize` | How much canvas the frame covers at a zoom. Guards a zero or nonsense zoom, because it divides and the zoom comes from a saved document. |
| `cameraBounds` | Where the camera's centre may sit without the frame running off the artwork. On an axis where the window is wider than the artwork the interval collapses to the middle, so callers need no special case. Agrees with `zoomForDrift` by construction, and a test holds the two together. |
| `clampCameraCentre` | The nearest centre that shows only artwork — a move that overshoots slides along the edge instead of showing blank paper. Not yet applied to drawn paths, which are still followed literally. |
| `restingCentre` | The middle of the artwork: where a camera that has not been told otherwise looks. |
| `frameRect` | Where the frame sits in canvas coordinates, for a camera at a centre and zoom. What a renderer needs to place the window and a UI needs to draw the frame guide. |

## `src/core/clipping.ts`

Clipping: a layer that only shows where the layer beneath it has paint.

| | |
|---|---|
| `canClip` | Whether the clip toggle would do anything. False only for the bottom layer, which has nothing to clip to. |
| `clipGroups` | Which layers clip to which base. A run of clipped layers all attach to the same base, and a clipped layer with nothing below it draws normally rather than vanishing. |

## `src/core/videoCuts.ts`

Turning extracted video frames into cuts: the arithmetic in the middle of the import, with the
file reading and the bitmap storing taken off either end. It was inline in a function that also
picks a canvas size, decodes a video, stores blobs, loads the audio and moves the playhead - so
the part with the actual rules in it was the part nobody could test.

| | |
|---|---|
| `importPlacement` | Which track an import goes on and where it starts: after whatever is already on that track, so a second video does not land on the first. Cuts from the same source are ignored, since a re-import replaces them. |
| `frameDurations` | How long each frame lasts. One frame's worth, except where the extractor collapsed a run of identical frames - a held frame spans its whole run, so a still shot stays still. Never zero: a cut of no length cannot be selected. |
| `partAssigner` | Which part each frame belongs to. Split by count, so the last part is the short one; with a single part there are no part suffixes at all. |
| `buildImportedCuts` | The cuts themselves, laid end to end, each holding one paste stroke of its frame - which is what makes an imported frame drawable over rather than a background. |
| `extractOptionsFor` | The extractor's options from the import dialog's settings: the quality tiers as a table, a range only when its end is after its start, the frame budget off when "whole" is on. |

## `src/core/viewZoom.ts`

How far the canvas view may be zoomed. It was in three places and they disagreed: pinch and the
wheel clamped to 0.25-8 while the buttons clamped to 0.1-16, so a pinch stopped where a button did
not, and one notch of the wheel snapped a 16x view back to 8x.

| | |
|---|---|
| `clampZoom` | Constrain a canvas zoom to the usable range, and turn anything that is not a number into 1 - a pinch divides by the starting finger distance, which can be zero, and a NaN zoom propagates into the view transform and blanks the canvas. |
| `zoomAbout` | The view zoomed by a factor about a point measured from the area's centre, with that point staying put; (0,0) is the buttons, the cursor is the wheel. |
| `pinchedView` | The view under a two-finger pinch: zoomed by the fingers' spread, panned by their midpoint. |
| `ZOOM_MIN` | Below this the artwork is too small to place a stroke on. |
| `ZOOM_MAX` | Above this a single pixel fills a large part of the screen and panning is the only control left. |

## `src/core/windowDrag.ts`

Running a drag on window listeners, so it survives the pointer leaving the element.

| | |
|---|---|
| `dragOnWindow` | Listen for move until pointerup **or pointercancel**, then remove everything. Returns a stop function, which is also what a React effect wants as its cleanup. The cancel case is the one five hand-written copies all missed - a cancelled pointer never sends pointerup, so the move listener stayed for the session. |

## `src/core/catmullRom.ts`

The spline behind the curve ruler, and the one that fills in the fast stretches of a freehand stroke.

| | |
|---|---|
| `centripetalSpan` | One span of a centripetal Catmull-Rom spline, for unevenly spaced points - a hand slowing and speeding up. The uniform form loops where a short span meets a long one (a 4.5px hook past the point of a V); this does not, and on even spacing it is the same curve. Reflects a missing end neighbour instead of dividing by a zero-length knot. Used by the stroke smoothing for every span over 4px. |
| `catmullThrough` | A Catmull-Rom spline through every anchor, not near it — which is why it is this and not a Bezier, since the user taps where the line should go. Carries pressure through, clamps the end neighbours so the line does not hook at each end, and returns fewer than three points unchanged. |

## `src/core/clipInstance.ts`

Animation clips: a part's frames used again as one object. A copy is a cut with `clip` set and no drawing of its own; it shows the part's own cuts (and their cached layers) under its placement and animation. Resolved by engine/evaluateFrame and engine/selectCuts.

| | |
|---|---|
| `isClipCopy` | Whether a cut is a copy of a clip rather than a drawing of its own. |
| `clipSource` | A clip's frames - its part's own cuts, never other copies - and the span they cover. |
| `clipFrameAt` | What a copy shows at a moment: the part's cuts at the matching moment of the part, looping or once, and that moment. |
| `clipPlacement` | A copy's offset and size as a cut transform, at all times; null when it has none. |
| `combineCutAnim` | Two cut transforms nested as one - the copy's placement, then its animation. |
| `freeTrack` | The lowest track at or above a given one with nothing on it over a span. |
| `makeClipCopy` | A new copy of a part: as long as the part, on the first free track above it, nudged off the original. |
| `duplicateClipCopy` | Another copy beside an existing one - same clip and timing, next free track, nudged again. |
| `unpackClipCopy` | A copy turned back into ordinary cuts with drawings of their own, repeated while it loops; its placement and motion stay behind. |

## `src/core/docTabs.ts`

The document tabs' rules that need no React. Each tab keeps a `DocIdentity` - where its document saves to (file, browser record, server project) - so a save in one tab cannot write over another tab's project.

| | |
|---|---|
| `BLANK_IDENTITY` | A document that saves nowhere: a new tab. |
| `hasIdentity` | Whether a document saves anywhere. |
| `isBlankDocument` | One cut, nothing drawn, no text, audio or video - a tab that opening a project reuses instead of adding another. |

## `src/core/pressureInput.ts`

Whether a stroke came in with pressure - a tablet the browser sees as a mouse sends none.

| | |
|---|---|
| `strokeHasPressure` | True when any point carries a pressure other than the neutral 0.5. |
| `missingPressure` | Whether to tell the artist the stroke just drawn had no pressure: pressure on, pointer not a pen, nothing varied. |
| `mapPressure` | A pen's reading mapped into the artist's range (#394) - light and heavy as % of the size, 0-300%, either order - as the pressure to store. The default 0-200% returns the reading unchanged. |
| `PRESSURE_RANGE_DEFAULT` | 0% to 200%: what the pen gives untouched. |

## `src/core/strokePrediction.ts`

Where the pen is about to be, drawn ahead of the samples on the live overlay only.

| | |
|---|---|
| `withPrediction` | A stroke's points with the browser's predicted ones after them, at the last real pressure; at most `PREDICTION_MAX`, none past `PREDICTION_REACH` of the last real point. The real points are not changed. |
| `PREDICTION_MAX` | 3: predicted points drawn at most; past that the guess overshoots on turns. |
| `PREDICTION_REACH` | 40px: how far ahead a predicted point may be before the tail stops there. |
| `lowLatencyOverlay` | Whether the live overlay may take a desynchronized context: Windows only. On a Galaxy Tab it painted the empty overlay black. |

## `src/core/projectFolders.ts`

Project folders as paths ("Songs/Chorus", "" the top), for both browsers: what a folder shows, and how paths move for the browser's own storage. The server keeps its own copies in `server/folders.js`, which runs without the TypeScript loader and cannot import these.

| | |
|---|---|
| `childFolders` | The folders directly inside a folder, sorted by name - not a folder whose name merely starts the same. |
| `projectsIn` | The projects stored in a folder itself, not in folders beneath it. |
| `crumbs` | The trail from the top to a folder, each step with its path; the top is "". |
| `folderName` | The last part of a folder path. |
| `parentFolder` | The folder a folder is in; "" at the top. |
| `joinFolder` | A folder named so inside a parent. |
| `inFolder` | Whether a path is a folder or anywhere beneath it. |
| `canMoveFolder` | Whether a folder may move into a target: not into itself, beneath itself, or where it already is. |
| `normFolder` | A folder path as stored: trimmed segments, no characters a file manager refuses, no dot or empty parts, at most 16 deep. Mirrors the server's. |
| `movePath` | The browser storage's copy of the server's: a path with one folder renamed or moved (`db.ts` moveFolder). |
| `removedPath` | Where a path ends up when a folder is removed - up a level. |
| `withAncestors` | The browser storage's copy of the server's: the folders given and every folder above them (`db.ts` listFolders). |

## `src/canvas/docPreview.ts`

A preview for a saved project that has none, drawn from the document without opening it.

| | |
|---|---|
| `renderDocPreview` | The first cut's visible layers, each on its own canvas, with only the pictures it uses loaded from the server. No texts, effects or animation. |
| `firstCut` | The cut that starts earliest, the lowest track winning a tie. |
| `picturesFor` | A document's assets and embedded bitmaps cut down to the ids given; numeric and string ids match. |

## `src/canvas/thumbnail.ts`

A project's preview for the server browser.

| | |
|---|---|
| `renderThumbnail` | Paint a frame at its own size, scale it down, encode WebP. Painted full size because the frame painter lays out in frame pixels. |
| `thumbSize` | The preview size for a frame: long side at most `THUMB_MAX`, never enlarged. |
| `THUMB_MAX` | The longest side of a preview, 320px. |

## `src/core/simplifyStroke.ts`

Fewer points for the same line - what a freehand stroke stores.

| | |
|---|---|
| `simplifyStroke` | Ramer-Douglas-Peucker that also tests pressure: a point stays if dropping it would move the line by more than the tolerance (0.5px) or bend the pressure by more than 0.04. Iterative, so a long stroke cannot overflow the stack. On real pointer data it keeps about half the points. |
| `lightenStroke` | A freehand stroke as it should be stored: simplified when its tool draws through the smoothing (brush, pencil, marker), otherwise returned as it is - never a ruler shape, the dot pen, the airbrush or the eraser. |
| `SIMPLIFIED_TOOLS` | The tools `lightenStroke` simplifies, and why the rest are left alone. |
| `simplifyWindowed` | `simplifyStroke` a window of samples at a time, so a finished window never changes - the pen's preview redraws the stroke as it will commit each frame, and the line already drawn must not shift as the pen goes on. What `lightenStroke` stores. |
| `SIMPLIFY_WINDOW` | Samples per window of `simplifyWindowed` (64). |

## `src/core/colour.ts`

Putting an alpha on a colour that came from the theme.

| | |
|---|---|
| `withAlpha` | `colour` at `alpha`, in a form a canvas can parse: hex becomes rgba, an hsl/rgb function takes a slash alpha, one that already carries an alpha has it replaced rather than appended. Handling only hsl dropped the alpha silently for the stylesheet's hex defaults. |
| `hexToRgb` | A #rrggbb string as {r, g, b}. |

## `src/core/cutClone.ts`

Copying a cut, including the pixels its strokes point at.

| | |
|---|---|
| `cloneCutContents` | A cut's layers, texts and active layer, copied for a new cut. Takes the bitmap cloner so the pixels come with it, sharing one cache so a bitmap used twice becomes one copy rather than two. |
| `placeCopies` | Copies of several cuts laid end to end from a point on one track, each with fresh contents and "(copy)" on the name; returns the total span so later cuts can be pushed aside by it. |

## `src/core/cutOps.ts`

Dragging and resizing cuts on the timeline, with snapping.

| | |
|---|---|
| `dragCut` | Drag a whole cut to a new start time and track. `dt` is the time delta from where the drag began; `trackOff` the track delta. |
| `resizeCut` | Drag one edge of a cut. `edge` is 'left' or 'right'. `initialStart`/`initialEnd` are the cut's bounds when the resize began. |
| `gapAt` | The empty stretch of a track around a time, for a double-click to fill with a cut: null inside a cut or when too narrow to grab; runs a second past the click when nothing follows. |
| `MIN_GAP` | Narrower than this and a gap is not worth a cut. |

## `src/core/cutsReducer.ts`

Every change the document can undergo, as named actions. Build them with these creators - a mistyped action is then a type error rather than a silent no-op.

| | |
|---|---|
| `addCuts` | Append cuts: a new cut, a tween, an imported video's frames. |
| `assignPartTo` | Action: put these cuts in a part, creating it with this name if it is new. |
| `clearCut` | Empty a cut's drawing and text, keeping its layers. |
| `cutsReducer` | ── the reducer ──────────────────────────────────────────────────────────── |
| `deleteText` | Action: remove one text object from a cut. |
| `deleteTrack` | Delete a track, closing the gap by pulling every track below it up one. |
| `insertCutsShifting` | Insert cuts at a point on a track, pushing everything later on that track along to make room. Duplicating a cut and filling a gap with tweened frames are the same operation. |
| `mergeLayerDown` | Flatten a layer into the one below it. |
| `moveCutGroup` | Move several cuts together, keeping their relative layout and staying in bounds. |
| `moveLayers` | Shift whole layers (and optionally the cut's texts) by a pixel offset. Bumps rev. |
| `moveText` | Move a text to an absolute position. |
| `patchCut` | Escape hatch: run a function over one cut. Prefer a named action. |
| `patchCuts` | Escape hatch: run a function over the whole list. Prefer a named action. |
| `removeBatch` | Action: delete every cut that came from one video import. |
| `renamePart` | Action: rename a part. |
| `replaceBatchCuts` | Replace the cuts imported from one video source with a fresh set. |
| `replaceCuts` | Replace the whole document: opening a file, undo/redo, starting over. |
| `setCutAnim` | Merge into a cut's animation, over the defaults. |
| `setCutCamera` | Merge into a cut's camera move. Passing null clears it, which is not the same as setting every field back to its default: the renderer skips the transform entirely when there is no camera object at all, and that is the state every existing… |
| `setLayerAnim` | Merge into a layer's animation, over the defaults. |
| `setLayerClipped` | Clip a layer to the one below, or stop. No rev bump - it changes how the layer is composited, not what is drawn on it. |
| `toggleTextVisible` | Action: show or hide one text object without deleting it. |
| `ungroupPart` | Action: dissolve a part, leaving its cuts where they are. |
| `updateCut` | Change fields on one cut (name, start/end time, track, activeLayerId). |
| `updateLayer` | Change fields on one layer. |
| `upsertText` | Add a text if it is new, otherwise update it in place. |

## `src/core/decodeBudget.ts`

How many decoded frames to hold, which to let go of, and which cached layers a decode invalidates. Both answers fail quietly when wrong.

| | |
|---|---|
| `DECODED_CAP` | How many decoded frames may be held. **Must stay above the prefetch window (~50)** — below it, the trim evicts what the prefetcher just decoded and the two fight each other, which reads as stutter rather than as a memory problem. |
| `prefetchWindow` | The frame bitmaps to have decoded around a time: the cut under the playhead first, then a window ahead and a few behind; only cuts that carry frames count. |
| `PREFETCH_AHEAD` / `PREFETCH_BEHIND` | How far the window reaches, in cuts, playing and paused. |
| `framesToRelease` | Oldest use first, never the prefetch window or the caller's protected set. A skipped id is not counted against the quota, or the trim stops early and leaves the store over cap. |
| `layerKeysUsingBitmaps` | The layer-canvas keys holding pixels from given frames. Only these are dropped — clearing everything made on-screen frames flicker while playing. |
| `keysWithPhases` | Includes a boiling layer's `cut:layer#phase` variants. Dropping the plain key alone leaves the phases holding the replaced bitmap. |

## `src/core/frameExport.ts`

What a frame export is going to be, before any of it happens — the arithmetic three exports were each working out again from the same constants.

| | |
|---|---|
| `frameExportPlan` | Rates, scale, output size, frame count and whether there is anything to export. A GIF gets 12fps and is fitted to 720 on the long edge (every pixel is a palette index and nothing is inter-frame compressed); a PNG sequence keeps 30fps and full size, because it is going into an editor. |
| `exportFileInfo` | What the finished bytes are and what they are called. The base differs by source, since one project and a queue of pieces land in the same downloads folder. |
| `GIF_MAX_EDGE` | The long edge a GIF is fitted to. |
| `LONG_EXPORT_FRAMES` | Above this the export is worth warning about — a question of time and file size, not of surviving it. |

## `src/core/historyOps.ts`

Undo and redo, and the memory budget that bounds them.

| | |
|---|---|
| `canRedo` | True when there is a step ahead of the current index to move to. |
| `canUndo` | Whether there is anything to step to. Index 0 is the original state, so undo needs 1 or more. |
| `HISTORY_LIMIT` | The old fixed cap, kept as the default when no size is known. |
| `limitFor` | The undo memory budget. Raising it is a deliberate decision, not a tuning knob. |
| `pushSnapshot` | Record a snapshot, returning the new list and position. Entries are kept as JSON with an optional `summarize` result beside them: one stringify per change instead of two stringifies and a parse (89ms -> 32ms per change on a 3.5MB document). The input is never modified, so the caller can keep the old pair if it wants to. |
| `step` | Step one snapshot back or forward. |

## `src/core/cutSelection.ts`

Which cuts are selected after a click on one, and which are copied. The shift-run is in reading order (track, then start time), not creation order.

| | |
|---|---|
| `selectionAfterClick` | Plain → that cut alone; Ctrl → toggled in or out; Shift → the run from the current cut to it, in reading order, either direction. |
| `cutsToCopy` | The whole multi-selection when the copied cut is in it, else just that cut — in reading order so a paste lays them out as they read. |
| `inReadingOrder` | Cuts sorted by track, then start time. |
| `toggled` | A copy of a Set with one id added if absent, removed if present. Three copies of this lived in App. |

## `src/core/document.ts`

Constructors for the pieces of a document. A cut was a literal in four places and they had drifted.

| | |
|---|---|
| `mkCut` | A cut with one blank layer and no text — every field, every time. |
| `firstCut` | The cut a new project opens with; a fresh object each call. |

## `src/core/exportQueue.ts`

Exporting several separately-made pieces as one file (#123). Past a certain number of cuts the app
lags, and that is not really fixable, so the advice is to work in pieces - which is only advice
worth giving if combining them is easy. The rule the design follows: **never hold more than one
piece**, since an exporter that loaded them all would reintroduce the state that made splitting
necessary. Planning is separate from rendering because planning is arithmetic and rendering needs
a browser.

| | |
|---|---|
| `pieceRange` | How much of a piece contributes, using the same range playback and export already use - so a piece exports as its author saw it, and one that starts late does not contribute silence to the front. |
| `planQueue` | Which output frame comes from which piece at what time inside it. One frame rate for the whole output, since a file whose rate changes halfway is not something players honour. Frames sample the start of each interval: sampling the end would land the last frame of a piece past its final cut. |
| `seamTimes` | Where each piece begins in the finished file, for progress or chapter marks. |
| `queueProgress` | How far through, counted in frames rather than pieces - pieces differ in length, and a bar that jumps when a short one finishes reads as broken. |

## `src/core/ids.ts`

Ids for the things a document is made of. These were `Date.now()`, written out nineteen times, and
two of those sites had already worked the collision around by hand with `Date.now() + 1`.

| | |
|---|---|
| `nextId` | The clock, or one past the last id when the clock has not moved. Monotonic within a session, which is all that is needed, and still roughly the clock so ids keep sorting by when they were made. |
| `randomId` | A unique string id, optionally prefixed: the clock in base 36 plus eight random characters. The clock keeps ids sorting by creation; the random tail is what makes them unique, since a video import mints one per frame inside the same millisecond. |
| `resetIds` | Reset the counter. For tests only, so one test's calls cannot change what another sees. |

## `src/core/liquify.ts`

Pushing pixels around with a brush - the liquify tool, on a plain RGBA buffer so the preview and the committed result are the same bytes.

| | |
|---|---|
| `pushAlong` | A drag from one point to the next as a series of pushes short enough not to tear: steps of at most a quarter radius. Returns the union of what was touched. |
| `pushPixels` | One push: inside the circle, each pixel reads from behind itself by its own falloff, from a copy taken before any write. |
| `falloffAt` | Brush strength by distance from the centre: 1 there, 0 at the rim, quartic between so the edge blends instead of ringing. |
| `sampleBilinear` | Fractional read from an RGBA buffer; outside is transparent. |

## `src/core/keyframes.ts`

Editing a part's keyframe list: sorted by position, one key per instant, null when empty.

| | |
|---|---|
| `upsertKey` | A key at a progress, replacing the one already there or adding one with a fresh id; sorted. |
| `patchKey` | One key patched, re-sorted in case its position moved. |
| `removeKey` | One key removed; null once the list is empty. |
| `keysOrNull` | The stored form: sorted, or null for nothing. |
| `snapProgress` | Progress clamped to the cut and rounded to a whole percent. |
| `KEY_SNAP` | Two keys closer than this are the same instant. |
| `sampleKeys` | This is tweening in the original animation sense of the word. |

## `src/core/lassoOps.ts`

Lasso selection: closing the path, bounding it, lifting the pixels.

| | |
|---|---|
| `applyResize` | Resize a selection by dragging one of its handles. The handle names read as compass points, so which edges move falls out of the letters: 'nw' moves the top and left, 'e' moves the right edge alone. |
| `closeLassoPath` | Close a freehand path into a polygon. If the ends are far apart the path is left as drawn and joined back to the start, adding an edge. |
| `cutOutPolygon` | The pixels inside a lasso, and the hole they leave, from one pass — they describe the same set from both sides, and a mask that drifts from its selection leaves a ghost in the layer. Only non-transparent pixels are lifted, and the inside test is at the pixel centre so a boundary on the grid is not a coin toss. | Also returns `painted`: where the taken pixels sit inside the box, tracked in the same pass.
| `cropImageData` | A rectangle of one image as a new image. What the lasso needs after a cut: the loop drawn is looser than the artwork in it, so the floating box is cropped to `painted` (#231). The *hole* is not — that is the full loop, and shrinking it leaves a ring of the original behind. |
| `applyRotateDrag` | Rotation from dragging the knob above a selection: the angle swept about the centre since the drag *began*, so it cannot drift and grabbing the knob off-centre does not make the box jump. Folded into [-pi, pi), the range the slider shows. |
| `lassoBounds` | The pixel rectangle a lasso covers, clamped to the canvas. Returned as integers because it indexes into image data: the left and top round down and the right and bottom round up, so a region is never clipped by a fraction of a pixel. |
| `MIN_SELECTION_SIZE` | Smallest a selection may be dragged to, in pixels. Below this it is impossible to grab again. |
| `selectionStrokes` | The erase-hole and paste strokes that put a floating selection back into a layer. Skew and bend ride on the paste, and only when set, so an unadjusted paste is byte-identical to one from before the fields existed. |
| `applyWarpDrag` | Skew and bend from a Ctrl-drag inside the selection, scaled so the picture follows the pointer: half the height sideways is skew 1, half the height up is bend 1. Clamped to the sliders' range. |
| `WARP_LIMIT` | Furthest a drag can push skew or bend — the sliders' range, so the two agree. |
| `paintedBounds` | The tight integer box around every pixel with alpha, or null for an empty buffer. What Ctrl+T selects: the drawing, not the canvas. |

## `src/core/recordBitrate.ts`

How many bits a second to ask the recorder for.

| | |
|---|---|
| `videoBitrate` | Bits per second from the canvas size, frame rate and codec. Per pixel per frame rather than a constant, because the canvas is a setting here and runs from 720p to 4K — a fixed figure would starve one end and waste the other. Clamped at both ends. |
| `codecFamily` | Which of h264 / vp8 / vp9 a mimeType names. An unset type is assumed to be the *weaker* codec, since guessing VP9 would under-provision. |
| `AUDIO_BITRATE` | 192k. The video dwarfs it either way. |

## `src/core/recordClock.ts`

Which frame a recording should take next (#156).

| | |
|---|---|
| `nextRecordFrame` | Quantise the playback clock to the export grid: the next frame index and the exact time to paint for it, or null while the grid has not advanced. Falling behind skips to the latest step rather than replaying missed ones, because audio is the master clock and drift is worse than a flicker. |
| `EXPORT_FPS` | Frames per second of a recorded video, and the grid the paint is quantised to. |

## `src/core/shapeStroke.ts`

Ruler shapes as points, so a rectangle or an ellipse is an ordinary stroke.

| | |
|---|---|
| `rectPoints` | A rectangle through the two dragged corners, as a closed polyline. Five points, not four — the last repeats the first, or a thick brush leaves a notch at the corner it started from. |
| `ellipsePoints` | An ellipse inscribed in the two dragged corners, so it fills the same box the rectangle would. The segment count is solved from how far a chord may sag away from the curve (`c² / 8r`), not from a fixed segment length: the same chord on a bigger circle sags less, and holding the length constant put a thousand points into a full-canvas circle to fix a hundredth of a pixel. Rounded up to a multiple of four so points land on all four extremes. |
| `shapePoints` | Points for whichever ruler shape is in effect, or null when the tool is not one. The single place that knows which tool names are shapes. |

## `src/core/layerOps.ts`

Layers: moving, merging, resolving which one a stroke lands on.

| | |
|---|---|
| `commitStroke` | Add a stroke to a layer and make sure it will be seen: the layer itself and every folder above it are forced visible. Returns { activeLayerId, layers }, or null if the layer is gone. The reveal is the point. |
| `appendPoints` | The strokes with more points on the one being drawn, as a new last stroke rather than a mutation; a paste or fill at the end is left alone. The eraser's per-move write. |
| `insertFill` | Where a bucket fill belongs in a layer's stroke list. Paint goes *under* the ink. |
| `isDescendantOf` | True when `folderId` is `maybeChildId` itself or an ancestor of it. |
| `mergeDown` | Flatten a layer into the one below it. "Below" means the next drawable layer in UI order — folders are containers, not surfaces, so they are skipped as a target and refused as a source. |
| `mkLayer` | A blank drawable layer — the one shape, so a layer made anywhere has every field. |
| `mkFolder` | A blank folder. |
| `nextLayerId` | The next free layer id within a cut (ids are per cut, not global). Was written out in three places and a fourth used the global counter. |
| `appendLayer` | A new layer at the end of the stack, made active. |
| `insertLayerAbove` | A layer placed directly on top of another — index 0 is the top of the frame, so "on top of" means *before* it. It inherits the reference's parent, or it would jump out of the folder its source lives in. Extracting a lasso selection used to append, which is the bottom of the stack: with a background under the drawing the extracted piece went behind it and the selection appeared to vanish (#339). |
| `appendFolder` | A new folder at the end of the stack; not made active, a folder cannot be drawn on. |
| `removeLayerTree` | Remove a layer, or a folder and everything nested in it at any depth. The cut keeps a drawable layer (a fresh blank if the last went) and the active id still names one that exists. |
| `patchLayer` | Replace one layer with a patched copy, leaving the rest alone. Eight call sites wrote the map out by hand; the guard inside it is not noise, because layer ids are unique within a cut and not across cuts, so it must only ever be handed one cut layer list. |
| `moveLayer` | Move `layerId` relative to `targetId`. `position` is 'before', 'after', or 'inside' (only meaningful when the target is a folder). Returns a new array, or null when the move is refused and the caller should change nothing. |
| `moveLayerToEnd` | A layer moved to the end of the stack at the top level — a drop below every row. Null if it is not there. |
| `dropPositionFor` | Where a dragged row lands relative to the row under the pointer: top half before, bottom half after, a folder's middle band inside. |
| `offsetLayers` | Shift whole layers, and optionally the cut's texts, by a pixel offset. This is what a move-everything drag commits. |
| `resolveDrawLayer` | Which layer a stroke should actually go into. The active layer is not always usable: it can be a folder, or point at something that no longer exists. |

## `src/core/mediaEl.ts`

The DOM side of the media tracks: `mediaReducer` says what the audio and video are, this says what to do to the elements playing them.

| | |
|---|---|
| `detachMedia` | Let go of an `<audio>`/`<video>` element's source. Pause, remove the attribute, then `load()` — without the last one the bytes stay held, and a revoked blob: URL never gives its memory back. |
| `safeMediaSrc` | A URL that may reach a media element, or null. Opening a project assigns a URL read out of a file; only `blob:` and a `data:` of the matching kind get through. Also catches the duller case — an error page in the audio field fails visibly instead of becoming a track that never plays. |

## `src/core/mediaReducer.ts`

The audio and video tracks, as named actions.

| | |
|---|---|
| `clearAudio` | Action: forget the audio track — the file, the url, the clip range, all of it. |
| `setAudioVolume` | Action: the music's volume, 0 to 1. Part of the project - saved, and the export hears it. Clearing the track resets it to full. |
| `clampVolume` | A volume as stored: 0 to 1, full volume when missing or not a number. |
| `clearMedia` | Everything gone: a new project. |
| `clearVideo` | Action: forget the video overlay track. |
| `clearVideoCuts` | Throw away the detected scene markers without touching the video itself. |
| `EMPTY_MEDIA` | Nothing loaded. The duration is a placeholder so an empty timeline still has a length. |
| `loadAudio` | A piece of audio arrived. Its length is not known yet — the element reports that later. |
| `loadVideo` | Action: a video overlay arrived, with its position on the timeline already worked out. |
| `mediaReducer` | The reducer itself. Audio and video were five pieces of state that only ever moved together, and forgetting one left the app in a state it has no name for — a clip range pointing at audio that is gone. |
| `moveTrack` | Drag a track along the timeline, keeping its length. |
| `resizeAudio` | Drag one edge of the audio clip. The left edge also moves into the source. |
| `restoreMedia` | Restore both tracks at once, opening a project. |
| `setAudioClip` | Where the clip sits on the timeline, and which part of the source it plays. |
| `setAudioDuration` | The audio element has read the source and knows how long it is. |
| `setVideoCuts` | Scene-cut markers found by the detector, in video time. |
| `setVideoOpacity` | How strongly the overlay shows through, 0..1. A reference layer is usually wanted faint. |

## `src/core/numInput.ts`

Typing into a number field without the value fighting the cursor.

| | |
|---|---|
| `clampNum` | Constrain n to the range, ignoring bounds that were not given. |
| `commitNumber` | The value to settle on when the field is left: unreadable text falls back to the old value. |
| `liveNumber` | The value to report while typing; null means "not a number yet, hold on". Intermediate states like "", "-", "." and "1e" hold rather than snapping to zero. |

## `src/core/pressPlan.ts`

What a press on the canvas starts - the decision half of App's startDraw, whose early-return order was the behaviour and was recorded only in comments.

| | |
|---|---|
| `planPress` | From plain values (panning, pointer type, eyedropper, path recording, a layer to draw on, text editing, a selection, the tool), the press's fate: stopped and why, or which route it takes and whether a selection is offered it first. One test per rule of the order. |

## `src/core/playRange.ts`

Where the content starts and where it ends. Answered in three places with three different answers
before this: playback counted cuts, audio and the reference video; the screen recording left out
the reference video it was capturing; the frame and GIF export counted only the cuts and always
began at zero.

| | |
|---|---|
| `playRange` | The time range to play, or export. A selected part wins outright; otherwise the range spans everything that occupies time. An empty project gives 0..0, so callers read that as nothing to do rather than testing for emptiness themselves. |
| `exportRange` | The play range with its start moved up to the first cut (within the selected part, if any): an intro on the music plays while working but is not exported. End untouched. |

## `src/core/partOps.ts`

Parts: groups of cuts made from an import or a selection.

| | |
|---|---|
| `assignPart` | Put the given cuts in a part, taking them out of whichever one they were in. |
| `derivePartsFrom` | Group cuts into parts, in timeline order. |
| `deriveVideoBatches` | The same grouping for imported frame sets, which predate parts and are keyed separately. Kept apart from derivePartsFrom because an old project can have batches and no parts. |
| `removeVideoBatch` | Remove every cut of an imported frame set. This one really does delete. |
| `renamePartIn` | Rename a part, which means renaming it on every cut that belongs to it. |
| `ungroupPartIn` | Ungroup a part. The cuts stay exactly where they are and only lose their membership - this is not a delete, and confusing the two would be expensive. |

## `src/core/persist.ts`

The small preferences that live in localStorage: which panels are open, the theme, recent colours.

| | |
|---|---|
| `readStored` | A stored preference, or the fallback. Returns the fallback for a key never written, for one that will not parse, and for a decoder that rejects what it found - so bad stored data cannot take the app down. |
| `writeStored` | Write a preference, or quietly do nothing. Failing to save which panel was open is not worth interrupting anybody over, and localStorage throws for reasons the user chose. |
| `jsonCodec` | JSON, for preferences that are objects or arrays. |
| `arrayCodec` | JSON that must decode to an array. A stored value of the wrong shape is treated as absent rather than handed to code that will index into it. |
| `onOffCodec` | A flag that defaults to on: only the literal `off` turns it off. |
| `oneZeroCodec` | A flag that defaults to off: only the literal `1` turns it on. Kept separate from onOffCodec because migrating either spelling would silently reset the preference for everyone who had set it. |
| `numberCodec` | A number, treating anything unparseable as absent. |

## `src/hooks/useStored.ts`

| | |
|---|---|
| `useStored` | State that remembers itself in localStorage: reads once on first render, writes when it changes. Replaces nine hand-written read/write pairs, one of which had no try/catch at all. |

## `src/core/pathMotion.ts`

Turning a drawn line into something that can be moved along smoothly.

| | |
|---|---|
| `pathLength` | Total length along a polyline. @param {{x:number,y:number}[]} pts @returns {number} |
| `preparePath` | Even out a drawn path before storing it. Pen points bunch up where the hand slowed, so animating along raw capture data replays the drawing speed instead of the drawn shape. |
| `resampleByLength` | Re-space a polyline so consecutive points are an equal distance apart. This is the whole trick. Afterwards, walking the array at a constant rate moves at a constant speed, which is what the animation loop already does. |
| `smoothPath` | Chaikin corner cutting: replace each point with two points a quarter in from its neighbours. |
| `spacingRatio` | How evenly spaced a path is: the longest gap between consecutive points divided by the mean. 1 is perfect. A raw hand-drawn path is usually somewhere past 5, which is the same thing as saying it would stutter. |

## `src/core/playbackRate.ts`

How fast preview playback runs, and the fact that the choice is remembered between sessions.

| | |
|---|---|
| `PLAYBACK_RATES` | The speeds the selector offers, slowest first. The low end goes below what audio can follow on purpose — at 0.1x the point is to watch the drawing. |
| `RATE_DEFAULT` | Normal speed, and what an unusable stored value comes back as. |
| `RATE_MIN` / `RATE_MAX` | The bounds of a usable rate. Outside them is a frozen clock or a film run backwards, not a speed. |
| `safePlaybackRate` | A usable rate, or the default. Falls back rather than clamping: a rate nobody chose should not be one they have to notice and undo. |
| `playbackRateCodec` | For `useStored`. A stored `0` would freeze the playhead with nothing on screen to explain why. |

## `src/core/playbackStart.ts`

Where playback begins when play is pressed.

| | |
|---|---|
| `playbackStartFrom` | Where pressing play should start from: the playhead if it is inside the range, otherwise the start of the range. The anchor lets a part play from its own beginning rather than the timeline's. |

## `src/core/probeBackoff.ts`

How often to re-check whether the API server is up.

| | |
|---|---|
| `nextProbeDelay` | Delay before the next probe, given how many have failed in a row. |
| `PROBE_BASE_MS` | The delay between the first few probes, before the backoff starts doubling. Exported so the tests and the caller agree on the schedule. |
| `PROBE_MAX_MS` | The ceiling the doubling stops at, so a long outage does not become a probe an hour. |
| `PROBE_QUICK_TRIES` | How many probes go out at the base delay before doubling begins — a server restarting should be noticed quickly. |

## `src/core/projectAssets.ts`

How each piece of a project is stored, and how it comes back.

| | |
|---|---|
| `audioExt` | The file extension for the audio track, from its dataURL. |
| `frameLoad` | How a bitmap read back from a saved project has to be loaded. Only drawing layers are decoded to ImageData up front, because those are the ones the user can still edit pixel by pixel. |
| `frameStorage` | Which of the three ways a frame is saved. A legacy entry with no Blob still embeds rather than being dropped. |
| `packMedia` | How the audio or video track is written: an asset for a server save, a Blob for the browser store (made from the dataURL if needed, dataURL fallback), a dataURL for a self-contained file. Both tracks had made this choice inline. |
| `unpackMedia` | The reverse: whichever shape the file holds for a track — a Blob, or a dataURL — with a missing count when a server asset could not be fetched. Audio and video read the three shapes their own way before. |
| `loadBitmapStore` | Rebuild a bitmap store from a saved project's bitmaps, the reverse of `collectBitmaps`. Written inline in App's restore before, which meant the only way to read a project's pixels was to open the project and replace whatever was on screen. An entry that will not load is skipped and counted, so one bad frame costs that frame rather than the file. |
| `fillBitmapStore` | A document's pixels into the live store: the store cleared, server assets fetched one at a time as undecoded Blobs, then the embedded bitmaps through loadBitmapStore; returns how many could not be loaded. What restore did inline. |
| `bitmapLoadCount` | How many assets and bitmaps a document will load, for the progress bar before it starts. |
| `blobToDataURL` | A Blob as a base64 dataURL — the conversion the "a local .emv must stand alone" rule rests on, and the way back for bytes that have to reach a media element and then be saved again. |
| `collectBitmaps` | Every bitmap the cuts reference, packed the way this kind of save wants them. The loop around frameStorage, which used to live in App.jsx where it could be read but never run. Encoders are injected because one needs FileReader and the other a canvas. |
| `imageExt` | The file extension for a frame bitmap. |
| `imageExtFromType` | The file extension for an image, from a Blob MIME type. |
| `STORE_ASSET` | A frame or media item goes out as a separate binary asset alongside a small JSON. |
| `STORE_BLOB` | Stored as a Blob in the object itself - only IndexedDB can persist that. |
| `STORE_DATAURL` | Embedded as a base64 dataURL, so the JSON is self-contained. |
| `videoExt` | The file extension for the video overlay, from its Blob MIME type. |

## `src/core/projectFormat.ts`

Reading a saved project, including ones written by older versions.

| | |
|---|---|
| `makeLoadProgress` | Throttled progress for a load: no bar for a small project, at most a hundred repaints for a large one. |
| `migrateCuts` | Bring saved cuts up to the current shape. Written as spread-then-override so a field the file already has always wins, and adding a new default here can never overwrite real data in an existing project. |
| `MAX_TRACKS` | The most timeline tracks a project may claim. Every track is a rendered row, so this is a rendering budget rather than a rule about music videos - nothing in the app creates this many, but a file can still say so. |
| `projectSettings` | What the app should look like after opening this project, with defaults for anything absent. |

## `src/core/shortcuts.ts`

Key bindings, and what a key event means.

| | |
|---|---|
| `DEFAULT_KEYS` | Bindings a user has not changed. Single keys, no modifiers: the other hand is on the pen. |
| `findConflicts` | Actions sharing a key, as { key: [action, ...] } — only the keys with more than one. With a binding per tool this stopped being hypothetical. |
| `KEY_LABELS` | What each binding is called in the settings panel. |
| `keyOf` | Render a key event as a string such as "ctrl+shift+k". |
| `keymapFrom` | A stored keymap with anything missing filled in from the defaults: a binding the user removed stays removed, one that never existed comes from the defaults or it would be unreachable. It no longer reads storage itself - that is readStored's job, and a second reader meant a second try/catch to keep in step. |
| `matchShortcut` | Which binding, if any, a combo triggers. Compared case-insensitively so a binding stored as "Ctrl+[" still matches; they are written lowercase now, but a shortcut saved by an older version is not going to be rewritten. |
| `shortcutFor` | What a key press does, given the bindings and what the app is in the middle of: Ctrl+S even in a field, nothing else in a field, plain Tab, the bindings (tools by prefix), then Ctrl+Z/Y/C/V/D, Escape/Enter for a selection, Delete for the cut. Pure; every rule has a test. |
| `TOOL_PREFIX` | Selecting a tool is a binding like any other, distinguished by this prefix so the handler can route it without a list of tool ids to keep in step with the toolbar. |
| `toolFromAction` | The tool a binding selects, or null if it is not a tool binding. |

## `src/core/splitProject.ts`

Cutting one long project into pieces that can be worked on separately - the other half of #123,
where the export queue is the combining. Advice to work in pieces is only followable if both
halves exist, and until this the pieces had to be made by hand.

| | |
|---|---|
| `splitProject` | One piece per part, each carrying only the pixels its own cuts reference - which is the whole point, since a piece that dragged every frame along would be the size of the project it came from. Times are left alone, so a split and a recombine come back to the same film. **No cut may be lost:** cuts belonging to no part become a piece rather than being dropped. |
| `piecesAreSequential` | Whether the pieces lie end to end or overlap in time. A part is any group of cuts, adjacent or not, so grouping every other cut gives two pieces that both span the whole stretch - laying those end to end afterwards makes a longer film with the gaps blank. True of the grouping, not a fault, and worth asking about before the files are written. |
| `pieceFileName` | `01_Chorus.emv` - padded so a directory listing is the running order, and stripped of the characters a file name cannot hold. |

## `src/core/textEdit.ts`

A text object's twenty-odd fields, in one place instead of three. The app moved them across by
hand twice - opening a text into the editor, writing the editor back out - with a third, shorter
list for a new one. Adding a property meant editing all three, and forgetting one is silent: the
property simply does not survive being edited, which reads as the editor losing it.

| | |
|---|---|
| `textFromEdit` | The text to store, from what the editor holds. Rounds the position, and clamps the size on the way out because Ctrl+Enter commits without the size field ever losing focus. |
| `editFromText` | What the editor should hold, from a stored text. A text missing a colour opens in the colour being drawn with, which is what someone editing it expects. |
| `blankTextEdit` | A text that does not exist yet. Short on purpose - what it leaves out, `textFromEdit` fills in, and listing them here would be the third copy this file exists to stop. |

Having both directions in one place is what lets the round trip be tested: open a text, write it
straight back, and it must be the text you started with.

## `src/core/timeScale.ts`

Making a preview speed the film's real speed — the other half of the playback selector.

| | |
|---|---|
| `bakeFactor` | How much longer everything gets. Returns 1 for an unusable rate, because `1/0` is Infinity and every cut would end there. |
| `scaleProjectTimes` | The cuts stretched about time zero, **and every per-second rate slowed to match** — cut/text in-out durations, `typeSpeed`, `emSpeed`, `swaySpeed`, `roughSpeed`. Rates measured against the cut (`speed`, `deformSpeed`, `moveSpeed`, keyframes, paths) are deliberately untouched. |
| `bakePlan` | What baking will do — the factor, the running time before and after, and which media tracks will be left behind, since a sound cannot be stretched. |

## `src/core/timeCode.ts`

Formatting and parsing times.

| | |
|---|---|
| `fmt` | Seconds as mm:ss.cc, which is what the timeline shows and what parseClock reads back. |
| `parseClock` | Read a typed time back into seconds. Accepts what a person is likely to type: "1:30", "1:02:03", or a plain number of seconds. |

## `src/core/timelineZoom.ts`

Timeline pixels to time, and zooming without the content sliding.

| | |
|---|---|
| `clampPps` | Pixels per second, clamped to the usable range. Not a number field: an unclamped value from a pinch is a timeline nobody can grab. |
| `pinchZoom` | The same thing for a pinch, which scales from where the fingers started rather than from the current value - accumulating a factor per move event would drift. |
| `PPS_MAX` | Above three hundred pixels a second a few seconds fill the screen and scrolling is the only way to see anything. |
| `PPS_MIN` | Below ten pixels a second the cuts are too small to grab. |
| `scrollToHold` | Scroll position that puts a time back under a point on screen. Never negative: scrolling before the start is not a place the timeline can be, and asking for it once left the first track label overlapping the ruler. |
| `timeAtX` | The time under a point, given where the timeline is scrolled to. |
| `TRACK_GUTTER` | Width of the sticky track-label column. Time zero is one of these in from the left edge, so every screen-x-to-time conversion needs it. Must match `.tl-track-label` in App.css. |
| `xAtTime` | Where a time sits, as a content x - what the playhead's `left` is set to. |
| `zoomAnchored` | Zoom about a point. Returns null at the scale limits, so the caller leaves the scroll alone rather than recomputing from an unchanged scale. |

## `src/canvas/bitmapStore.ts`

The pixels strokes point at - fills, pastes, video frames - and the rules for decoding and releasing them.

| | |
|---|---|
| `createBitmapStore` | The store: `store` (drawn pixels, bitmap follows), `storeBlob` (a frame kept compressed, decoded lazily), `decodeFrame` (no larger than the canvas), `touch`/`trim`/`setHot` (the LRU over decoded frames, via decodeBudget), `clone` (a copy under a fresh id, shared within one operation). Takes createImageBitmap and ImageData as arguments so it is tested in Node. |

## `src/canvas/editChrome.ts`

What is drawn over the frame while editing and never while playing.

| | |
|---|---|
| `drawFloatingSelection` | A floating selection's pixels exactly as the paste will draw them, warp included, with the marquee and handles following the warp. |
| `drawTextSelection` | The rectangle around a selected text, as the same marquee the selection uses. |
| `drawMotionPath` | A part's recorded motion path, dashed with a dot at its start; brighter for the part being edited. |
| `drawMosaicRegion` | The rectangle a mosaic effect is confined to, drawn only while that layer's panel is open — it is a setting, not part of the picture. |
| `drawMosaicMarquee` | The rectangle the mosaic tool is dragging out: a tint (colour passed in, so the function stays testable) with the same screen-sized marquee round it. |
| `drawFrameGuide` | The frame — what the camera sees and what the exported file will be — outlined over the artwork, with everything outside it dimmed. Drawn only when the canvas and the frame differ, since otherwise it would trace the canvas edge and say nothing. The artwork outside is dimmed rather than hidden: it is still there, still editable, and still what the camera travels onto (#327). |
| `drawCurveAnchors` | The curve ruler's anchors, screen-sized, the first one marked as the end the curve is drawn from. |
| `accentSoft` | That keeps on-canvas furniture such as selection outlines and paths on the theme colour. |

## `src/canvas/layerBake.ts`

Drawing a layer's strokes into its cache canvas - one rule, called from both cache paths.

| | |
|---|---|
| `bakeLayer` | Bring a cache canvas up to date with a layer: only the new strokes when the layer has just grown (`appendedAfter`), the whole layer for anything else, a resize or a boiling layer. There were two copies of this; only one had been made incremental, and it was not the one baking what is on screen. |

## `src/canvas/layerComposite.ts`

Putting one layer onto the frame: where it sits, and how a floating selection is cut out of it. Both came out of the composite loop, which runs for every layer of every visible cut, sixty times a second.

| | |
|---|---|
| `partMatrix` | A part's placement as a 2x3 affine. A matrix rather than context calls, because the whole of the reasoning is the composition order — rotate and scale about the pivot, and a shear that pivots at `py` — and that can then be checked without a canvas. |
| `applyPartTransform` | The same, applied to a context, with keyframe opacity multiplied rather than replaced (a part inside a fading cut has to fade with it). |
| `drawMaskedLayer` | Layer minus the lifted region. `destination-out` on a **shared scratch**, never on the frame — erasing on the frame would take the artwork already there, and a fresh canvas per masked layer per frame is 8MB sixty times a second. |
| `applyCutAnim` | Put a cut animation onto a context; the caller owns the save/restore. Written out at both places that draw a cut - the artwork and the text over it - and if the two disagreed about the pivot, an animation would slide a text off its own drawing. |

## `src/canvas/swayRender.ts`

Bending a layer along an axis - hair swinging from its roots, a ribbon trailing from where it is held.

| | |
|---|---|
| `drawSwayed` | Draw a layer canvas bent by its profile, in slices, respecting the caller's transform. |
| `swaySlices` | The shear each slice gets, as `offset(a) = k*a + m`. Separate from the drawing because this is where the correctness lives: a slice that translates rigidly instead of shearing tears the image into visible bands. |
| `SWAY_SLICES` | How many slices. More only fits the curve better — it is the shear, not the count, that removes the seams. |

## `src/canvas/marquee.ts`

The selection chrome, drawn so it can be seen on anything and sized for the screen.

| | |
|---|---|
| `drawMarquee` | A dark solid line with a light dashed one on top, widths divided by the zoom; open or closed. |
| `drawHandle` | A white square with a dark border, `HANDLE_PX` half-size on screen. |
| `HANDLE_PX` | A handle's half-size on screen. |
| `HANDLE_GRAB_PX` | The wider radius within which a press still takes a handle. |

## `src/canvas/pixelEffects.ts`

The two tools that change pixels already on the canvas: the mosaic and the blur brush.

| | |
|---|---|
| `regionBounds` | The part of the canvas a brush path can affect, clipped to it, or `null` when the result is too small to process. |
| `rectBounds` | The same for a dragged rectangle, whichever corner it was dragged from. |
| `mosaic` | Averages each block of pixels over itself, in place. Alpha is averaged with the colour, so a partly transparent block fades rather than stamping a hard square onto nothing. |
| `blurMaskedRegion` | A blurred copy of one region with everything the brush missed erased. Several light passes rather than one heavy one, and the mask is blurred too — a hard mask leaves a seam that reads as a second stroke. |
| `grainTile` | A square of monochrome noise centred on mid grey, already blown up to screen scale, built once and laid as a pattern for the snow. |
| `staticCanvas` | A copy of a layer with broken-signal static on it, alpha preserved: the ink split into red-only and cyan-only halves and put back as `lighter` with a sideways offset, band tears on bad frames, snow on the strokes only (`source-atop`). Each half is masked back to the layer's alpha with `destination-in`, or the transparent area would come out solid red — and that is also what lets it run on a transparent background. Deterministic in time. |
| `pixelateCanvas` | A pixelated copy of a canvas in two blits — shrink with smoothing on (which averages each block), then the caller blows it back up with smoothing off. The per-pixel `mosaic` above is for a one-off stamp; this is what the renderer can afford every frame. |
| `pixelateSize` | The shrunk size for a block, never below 1×1 — a zero-sized canvas makes the draw throw. `null` when the block is too small to change anything. |
| `pixelateRegion` | A copy of a layer with one rectangle pixelated and the rest untouched. Composed to a full-size canvas because everything downstream — sway, mask, part transform — takes one image; handing them a patch would mean teaching each about the region. |
| `clampRegion` | A hand-dragged rectangle clipped to the canvas and rounded, or `null` when it is too small. Dragged backwards or off the edge are both routine, and a negative width silently draws nothing. |

## `src/canvas/framePaint.ts`

Painting one frame of the film onto the main canvas - the passes in the order things are seen - with the scratch it keeps between frames in one object.

| | |
|---|---|
| `createFrameScratch` | The scratch a frame painter keeps between frames: the mask, mosaic and static slots (plain `{current}` refs, as scratchCanvas insists), the snow tile built on first use, a canvas per noisy text, and the painted-once flag. One per canvas. |
| `paintFrameOnto` | Paint the film at time t onto a context: white or nothing, then under the camera the reference video, the onion skin, the artwork with its effects, the texts. Holds the last frame during playback when a bitmap is still decoding. Editing chrome is not here. |
| `BOIL_FPS` | How many times a second the boiling-line motion advances; ten, like a traditional boil. |

## `src/canvas/sceneRender.ts`

Compositing the evaluated scene onto the frame - what was the middle of paintFrame.

| | |
|---|---|
| `drawScene` | Every cut's layers, bottom to top, under the cut's and the part's transform, with a floating selection's hole cut out of the layer it came from. Takes the cache's clip-group flattener and the gesture-hidden test as arguments. |
| `drawSceneTexts` | Every cut's texts under the cut's transform; a text multiplies its own opacity with the cut's. |
| `textStaticGate` | Whether a text's static is on at this moment and how strong: full strength inside its start/end window of the cut, null outside - the layer's gate, for a text. |
| `drawVideoOverlay` | The reference video fitted to the canvas and faded by its track opacity, alpha restored after. |
| `drawOnionCut` | A neighbouring cut's visible layers, faint, bottom to top. |
| `ONION_ALPHA` | How faint. |

## `src/canvas/shearSlices.ts`

One slice rule, shared by every warp that displaces pixels along an axis.

| | |
|---|---|
| `shearSlices` | Cut a span into slices, each with the shear that matches a displacement function exactly at both of its boundaries — so neighbours agree where they meet, at any slice count. Sway and the selection bend both call it. |

## `src/canvas/warpRender.ts`

Skew and bend for a pasted bitmap — the two adjustments a lasso selection carries beyond where it sits and how big it is.

| | |
|---|---|
| `drawWarped` | Draw a bitmap into a box, skewed about its middle row and bent in vertical slices. Neither set means one plain `drawImage`. |
| `isWarped` | Whether a paste carries a skew or bend at all — false for every paste made before the fields existed. |
| `bendOffsetAt` | The vertical displacement of the bend at an x across the box: a parabola that is zero at both ends, so the corners stay where the handles are. |
| `bendSlices` | The sheared slices that draw a bent box, in canvas coordinates. |
| `bendSliceCount` | How many slices a bent box needs so no boundary kinks by more than a fixed small angle. Wide, tall and strongly bent all ask for more; a fixed thirty-two read as segmented on a large selection. |
| `warpPoint` | Where a point of the unwarped box lands once bend, skew and rotation are applied — the same order as `drawWarped`, so an outline computed here sits on the picture. |
| `warpedOutline` | The outline of a warped box as a closed polygon, sampled along the top and bottom so the bend shows as a curve. |
| `warpedHandles` | The eight resize handles on the warped box, named by compass point. |
| `rotateKnob` | Where the rotate knob sits, taken through `warpPoint` so it orbits with the box instead of hovering above it. `ROTATE_STEM_PX` is how far above the top edge, in screen pixels — in canvas pixels it would drift off screen as the view zoomed in. |

## `src/core/textLayout.ts`

Where each character of a line goes, for curving and for animating characters separately.

| | |
|---|---|
| `layoutLine` | Per-character position and angle along an arc. The straight path is left alone on purpose: drawing character by character gives up the font's kerning and shaping, so this is the cost of curving rather than something every text pays. |
| `charProgress` | One character's own 0..1 when they are staggered. `spread` is capped below 1, because spending the whole duration on starts leaves the last character no time to move. |

## `src/core/fonts.ts`

The fonts offered for text objects, grouped by script.

| | |
|---|---|
| `FONT_PRESETS` | The fonts offered for text objects, grouped by script. The CJK families cost less than their size suggests: the CDN serves unicode-range subsets, so a project with no Japanese on screen downloads none. |
| `fontGroups` | The presets in the order they should appear, as [group, fonts] pairs. |

## `src/core/geometry.ts`

Small geometry, and the one array helper everything reaches for.

| | |
|---|---|
| `pointInPolygon` | Whether a point is inside a polygon, by ray casting. What decides if a lasso caught something. |
| `dist` | Distance between two points. |
| `safeArray` | Anything-to-array, for fields that older projects may not have at all. |
| `inkBounds` | The pixel box a stroke's ink can occupy: its points grown by a pad, clamped to the canvas, rounded outward so nothing is cut by a fraction of a pixel. Null when there is nothing to draw, so the caller skips the work rather than allocating a zero-sized scratch. The pencil and the marker size their scratch from it instead of taking the whole canvas. |

## `src/core/layerTree.ts`

Reading a cut's layer tree: order, cache keys and change signatures.

| | |
|---|---|
| `layerKey` | The cache key for one baked layer. Keyed per (cut, layer) because layer ids are **not** unique across cuts - each cut numbers from 1 - and keying by layer id alone caused cross-cut collisions and an infinite cache-rebuild loop. |
| `flattenForCanvas` | The layers to draw, bottom first, with folders resolved and hidden branches dropped. |
| `strokeSig` | A cheap change signature for a layer's strokes, used to invalidate the layer canvas cache without stringifying the whole array. Sound because strokes here are only ever appended or replaced. |
| `layerSig` | The cache key for one baked layer canvas. Two caches use it and compare their keys against each other, so for a layer that is not boiling both forms must come out byte-identical - otherwise every such layer misses the cache and is redrawn every frame, with no visible symptom. |
| `appendedAfter` | How many of a layer's strokes a canvas baked under a given signature already holds, when the strokes are that same list with more on the end — so a commit draws only the new ones instead of redrawing the layer. `null` when anything else changed. Leans on the same `rev` invariant the cache already needs. |
| `flattenLayersInUiOrder` | The layer tree flattened the way the panel shows it, so an index in the list means the same thing to the UI and to the renderer. |

## `src/core/cutAnim.ts`

A cut's entrance and exit: the transform at a moment, from its animation settings.

| | |
|---|---|
| `ANIM_DEFAULT` | A cut animation with nothing turned on. Every field is present, so a stored animation never has to be merged against a shape that might be missing keys. |
| `computeCutAnim` | A cut's animation at a given absolute time. Returns null when the cut is at rest, so callers can skip the save/transform entirely rather than applying an identity one. |

## `src/core/cutTime.ts`

How long a cut lasts, and how far through it a moment is.

| | |
|---|---|
| `cutDuration` | A cut's length in seconds, never zero - a cut can be dragged to zero length and everything that animates divides by it. |
| `cutProgress` | How far through a cut a moment is, 0 to 1, clamped. Animations are evaluated for cuts merely near the playhead, so times outside the cut are routine and extrapolating would overshoot. |
| `partSpan` | The span a part covers: earliest start to latest end of the cuts carrying that id. A part is not a record anywhere — it is whichever cuts share a `partId` — so its span is worked out each time. Null when the id names nothing, so the caller falls back to the cut it already had rather than dividing by zero. |
| `spanProgress` | `cutProgress` with the span handed in rather than read off a cut, for a camera that travels across a whole part (#349). Same floor under the length, so a part whose cuts all sit at one instant cannot divide by zero. |

## `src/core/easing.ts`

Easing, the return-trip shapes, and the effect envelope the layer effects share.

| | |
|---|---|
| `applyEase` | The easing curves. Everything animated should go through this rather than its own. |
| `triwave` | Triangle wave 0->1->0 (period 2); used for ping-pong path following. |
| `SWING` | The three shapes a return animation can take. `through` passes the resting position and goes out the other side, which is what the layer presets are made of - 둥실둥실 bobs above and below. `there` and `along` go out to the target and back and never past the start. One cycle is one whole trip in all three, so speed means the same thing to each. |
| `swing` | A return animation's progress for one of those shapes, or 0 once it has run out of repeats. Settling at 0 rather than mid-wave is where a whole trip would have ended anyway. |
| `effectAt` | An effect that runs between two values over part of a cut: a `from..to` window, a `speed` within it, and a `min..max` range. The mosaic and the film grain were asked the same three questions, so they share one answer. Outside the window it *holds* rather than snapping back — coming back is what `mode: 'return'` is for. |
| `samplePath` | Sample a polyline path at normalized position s in [0,1]. |

## `src/core/layerAnim.ts`

A layer's (part's) animation at a moment: move, rotate, scale, path, keys, sway, effects.

| | |
|---|---|
| `LAYER_ANIM_DEFAULT` | A part animation with nothing turned on, every field present for the same reason ANIM_DEFAULT has them. |
| `mosaicBlockAt` | The block size at a moment, over `effectAt`. `mode: 'return'` keeps using the shared swing, so the control that already means "come back" goes on meaning it. |
| `computeLayerAnim` | A layer (part) animation resolved to one instant: the offset, rotation, scale, alpha and sway to draw it with. |

## `src/core/sway.ts`

Sway: a drawn curve as a waveform, the profile along the part, and the lagged displacement.

| | |
|---|---|
| `curveToWave` | The returned amp (px) is how far that curve actually swung, and is used as the default strength. |
| `swayWaveAt` | The sway waveform at a moment: a sine, or the curve the user drew. One place that says what the waveform is. |
| `swayDispAt` | How far the sway has pushed the drawing at one position along its axis, including the lag — the tip doing what the root did `lag` seconds ago. Analytic, not simulated: every frame here is a pure function of its time, and a spring chain would answer scrubbing and export differently from playback. |
| `swayWeightAt` | How much a point along the axis sways, interpolated smoothly between the control weights. Zero holds a point still; a negative weight bends it the other way, so one stretch can bend one direction while the next bends back. |
| `swayPointAt` | How to read one entry of a sway profile, whichever shape it is in. Weights used to be spaced evenly - three meant top, middle, bottom, which suits hair and is useless for an arm where the point that matters is wherever the elbow is. A point may carry its own position now; both shapes are read rather than one migrated, so a project saved before this still moves exactly as it did. |
| `sortSwayProfile` | A profile as positioned points, in order. Always the positioned shape, because that is what an edit produces. Sorted because dragging a point past its neighbour is a thing people do, and the alternative is an interpolation that runs backwards through the middle of the drag. |
| `sampleWave` | Samples the waveform cyclically over 0..1 with linear interpolation. |

## `src/core/textAnim.ts`

Text animation for subtitles: entrance, exit, typing, emphasis, per-character effects.

| | |
|---|---|
| `TEXT_ANIM_DEFAULT` | - emphasis: a looping accent (pulse/shake/wave) |
| `charNoise` | A stable pseudo-random value for one character. Stable is the point: Math.random would give a character a new direction every frame and the text would boil. |
| `charFxAt` | Where one character is coming from, on top of whatever entrance is playing: scatter, drop, zigzag, spin, pop. This is what makes typing read as characters arriving separately rather than a line sliding in as one, and it is an entrance in its own right - no block entrance need be chosen. |
| `textAnimStep` | What one entrance or exit contributes at eased presence `e`. Shared so a staggered character cannot move differently from the block it belongs to. `dir` is +1 entering, -1 leaving, and only the vertical motions read it. |
| `charAnimAt` | One character's share of a staggered entrance. The whole of that character's entrance, not something added on top of the block's - `computeTextAnim` leaves the block at rest when a stagger is set. |
| `computeTextAnim` | A text animation resolved to one instant. Returns the entrance, exit and emphasis values, how much of the string is revealed, and — when the characters own the entrance — the progress they divide between them. |

## `src/canvas/textRender.ts`

Measuring and drawing text objects.

| | |
|---|---|
| `clampFontSize` | Font size, clamped to what the editor allows. Three call sites relied on the same clamp. |
| `drawTextObject` | Draw one text object. The order matters and is not arbitrary: the animation transform has to be established before the static rotation so the two compose about the same centre; the background box is painted before the glyphs so it sits behi… |
| `measureTextBox` | The rectangle a text occupies, in canvas coordinates. |
| `revealLines` | Split text into the lines to draw, revealing only the first `chars` characters. `chars` of null means no typing effect and the whole string is drawn. |
| `textFontOf` | The CSS font string, in the order the canvas shorthand requires: style, weight, size, family. |
| `textLineHeight` | Baseline-to-baseline distance for stacked lines. |
| `textNeedsBox` | Whether this text has to be measured before it can be drawn. Measuring costs a measureText per line, so it is skipped for plain text. |

## `src/canvas/morph.ts`

Shape morphing for tweening: distance fields of two drawings, and an in-between frame at any t.

| | |
|---|---|
| `morphPrepare` | Morph the pixel distribution of one frame into another by interpolating signed distance fields, so the shape moves and grows rather than one crossfading into the other. Computes the fields once and returns a function that makes a single in-between frame, which is what lets the tweening dialog show progress and yield between frames. |

## `src/canvas/fill.ts`

The bucket fill: flood a region of an ImageData, and the mask around it.

| | |
|---|---|
| `dilateMask` | Grow a bitmask outwards by r pixels (square structuring element, done separably so it stays O(w*h) whatever r is). Used to bleed a bucket fill under the line that bounds it. |
| `bucketFillTransparentRegion` | Flood fill across the transparent region under a point, with a tolerance and an optional spread so the fill creeps under the anti-aliased edge of a line instead of leaving a halo. |

## `src/canvas/imageCodec.ts`

ImageData to and from a data URL, for persistence.

| | |
|---|---|
| `imageDataToDataURL` | Encode pixels as a dataURL, through a reused canvas — allocating one per call is the trap sizeCanvas exists for. |
| `dataURLToImageData` | Decode a dataURL back to pixels. The synchronous counterpart of imageDataToDataURL, for the stored bitmaps a project restores. |

## `src/canvas/strokes.ts`

Strokes become pixels here: smoothing a hand path, the boiling line, and every brush onto a context.

| | |
|---|---|
| `smoothPoints` | A raw hand stroke resampled to 2px and corner-cut three times, ready to render as a Catmull-Rom; sparse input (zoomed-out or fast strokes) is interpolated through a Catmull-Rom first so the corner-cutting works at the stroke's scale, not the resample's. |
| `OUTPUT_SPACING` | How far apart a v2 stroke's smoothed points come out (1px). Three corner-cutting passes leave them 0.25px apart, which made the pen, pencil and marker cost a stroke() call per quarter pixel. |
| `STROKE_RENDER_V2` | The renderer version new strokes record as `v`. Version 2 draws from 1px points and applies the pen's opacity once; strokes without `v` are drawn exactly as before, so a drawing never changes under its author. |
| `isV2` | Whether a stroke was drawn with renderer v2 - its `v`, or the dot pen's earlier `curved` flag. |
| `STROKE_RENDER_V3` | Renderer version 3: the pen drawn as one filled outline rather than a stroke() per pixel of length - one call whatever the length, and the opacity applied once. |
| `STROKE_RENDER_V4` | Renderer version 4: a pencil whose darkness varies with pressure filled as runs of equal darkness that meet edge to edge, instead of stroked per pixel with stacking caps - 40ms to 7ms at 200 samples, and a light touch draws light. |
| `STROKE_RENDER_V5` | Renderer version 5: the pencil's width answers pressure over 0.3x - 1.7x of its size instead of 0.65x - 1.35x, still 1x at neutral, so a pressed pencil reads as pressed on a tablet. |
| `STROKE_RENDER` | The renderer version new strokes record (currently 3). |
| `fillOutline` | Fill a variable-width line as its outline - the centre line offset by half its width along the local normal, half-circle caps at each end - with the nonzero rule, so a turn tighter than the width folds over itself instead of leaving a hole. |
| `fillOutlineRange` | The stretch of a line's outline between two points, rounded only at the line's own ends; normals come from the whole line, so ranges sharing a point meet edge to edge. |
| `dotPath` | The path a dot-pen stroke stamps along: its fast, sparse stretches interpolated as curves (centripetal, through every sample), dense pixel work left exactly as drawn. Only for strokes marked `curved` - older dot strokes keep their straight chords. |
| `dotPathRange` | The interpolated path over a range of a stroke's spans, each span's neighbours taken from the whole stroke - so the live preview can draw a curved stroke in pieces that join into exactly `dotPath` of the whole, to the pixel. |
| `drawStrokesOnCtx` | Draw a list of strokes onto a context: the one place that knows what each tool looks like. Clears first unless told not to, and takes the boiling options so a roughened layer draws its own phase. |

## `src/canvas/canvasFactory.ts`

Where the canvas modules get a canvas from - the browser's document, or whatever a test hands in.

| | |
|---|---|
| `makeCanvas` | A fresh canvas from the current factory, sized when a size is given. Every canvas module makes its canvases through this, which is what lets them run on @napi-rs/canvas in the unit tests. |
| `setCanvasFactory` | Swap the source of canvases. The tests call it once; the browser never does. |

## `src/canvas/scratch.ts`

Scratch canvases: sizing, one-per-ref reuse, and drawing an ImageData through a canvas.

| | |
|---|---|
| `sizeCanvas` | Resizes only when the size differs. Assigning `canvas.width` reallocates the backing store even when the value is unchanged - 8MB at 1920x1080, and the measured 79MB/s that ran the tab out of memory. |
| `scratchCanvas` | A full-size scratch canvas kept in a ref: allocated once, then sized and cleared for reuse. Three places in the composite path did this by hand and disagreed about the clear - two cleared after a resize, which the resize had already done. Reuse is not a micro-optimisation here: a fresh canvas is 8MB per masked layer per frame. |
| `imageDataCanvas` | A canvas holding an ImageData, ready to draw. `putImageData` ignores the transform, composite mode and alpha, so anything that scales or blends ImageData needs this. Reused - valid until the next call. |
| `resetCtx` | A shared canvas's context put back to its default state — a resize resets these, a reuse does not, and the last user leaves them dirty. |

## `src/canvas/videoFrames.ts`

Decoding a video file into frames, and finding its scene cuts.

| | |
|---|---|
| `signatureDiff` | Mean absolute difference per pixel, 0–255, between two 32×32 frame signatures — what the dedupe threshold is measured against. 0 is identical at signature resolution; about 2 tolerates codec noise on a still shot. Mismatched or missing signatures give `Infinity`, never a small number, so an unusable comparison cannot read as a match. |
| `framesIdentical` | Byte-exact equality of two full-resolution frames, early-exiting on the first difference. The confirmation behind the signature prefilter: a signature match is cheap and approximate, and only this decides two frames really are the same picture. |
| `fitRect` | Letterbox rect: fit source into destination preserving aspect ratio. |
| `seekTarget` | Where a seek should land. Never the very last frame: seeking to exactly the duration fires no `seeked` event in some browsers, so the promise waiting for one never settles and the import stops halfway with no error. |
| `openVideoFile` | Open a video file for frame-by-frame reading: the element, its duration, a clamped seek and a release. Both readers set one up the same way and tore it down the same way, and two copies of an object URL's lifetime is two chances to leak one. |
| `extractVideoFrames` | Pull frames out of a video file at a given rate, optionally over a range, scaled, encoded as WebP or PNG, with near-duplicate frames merged. Reports progress and can be stopped part way. |
| `detectSceneCuts` | Find where a video changes scene, by stepping through it and comparing frames. Refines each hit to the exact boundary, reports progress, and can be stopped part way. |

## `src/hooks/useCanvasView.ts`

How the canvas is looked at - zoom and offset - and every gesture that changes them.

| | |
|---|---|
| `useCanvasView` | Owns the view, space-to-pan, middle-button pan, wheel zoom about the cursor, one-finger pan and two-finger pinch, and `lastInteractRef` (the paint loop holds the boiling preview still for a moment after a zoom or pan). The maths is `viewZoom`. |

## `src/hooks/useDropdown.ts`

A menu that opens from a button and closes on a press anywhere outside it.

| | |
|---|---|
| `useDropdown` | `[open, setOpen, ref]` — the ref marks what counts as inside; a document mousedown elsewhere closes it, only listened for while open. |

## `src/hooks/useLayerCache.ts`

The layer canvases the frame is composited from, and everything that keeps them current.

| | |
|---|---|
| `useLayerCache` | Owns the state cache (rebuilt for the cuts that can be on screen), the on-demand LRU `ensureLayerCanvas` fills during playback, clip-group flattening, lazy frame decoding ahead of the playhead, and invalidation when a frame lands. Returns the cache, `clearLayerCache`, `ensureLayerCanvas`, `flattenClipGroup`, `invalidateCutsUsing`, `requestFrameDecode`, `frameDecodeTick` and `requestRepaint`. |
| `BOIL_PHASES` | How many distinct wobbles the boiling line cycles through — a few drawings alternating, each rasterised once. |

## `src/hooks/useLayerDnD.ts`

Dragging a layer row to reorder it, or into a folder.

| | |
|---|---|
| `useLayerDnD` | Owns which row is in flight and where it would land; the moves are `moveLayer`/`moveLayerToEnd`. Returns the drag state and the row and list drop handlers. |

## `src/hooks/useGesture.ts`

What is happening between the pen going down and coming back up.

| | |
|---|---|
| `useGesture` | Owns the scratch state of one pointer gesture — the stroke, the lasso loop, the layers or selection being dragged, the path being recorded, the layer the stroke will commit to — plus `begin`/`end`, which take and give back pointer capture. All refs: a pointer move arrives far more often than a frame. The returned object is stable, so an effect can list it. |
| `pointerIsOwner` | Whether a pointer event belongs to the gesture in flight — on a touchscreen the palm is a second pointer, and its moves and its lift were being taken for the pen's (#338). Passes everything through when nothing is in flight, and when the call has no event to name. |

## `src/hooks/useHistory.ts`

Undo and redo: the wiring around `historyOps`, kept out of App.

| | |
|---|---|
| `useHistory` | Records the document when it changes, unless `shouldSkip()` says a gesture is in progress. Returns `undo`, `redo`, a stable `record` for callers that choose their own moment, and `kept()` - what `summarize` took from each entry when it was recorded. The app keeps each entry's bitmap ids that way, so the bitmap GC never has to parse the history, whose entries are JSON. |

## `src/hooks/useCurveTool.ts`

The curve ruler: tap out anchors, and a smooth line is fitted through them.

| | |
|---|---|
| `useCurveTool` | Owns the anchors, whether one is being fine-tuned by dragging, and the count the mode bar shows. What it commits is an ordinary brush stroke, so nothing downstream has to learn that a curve exists. |

## `src/hooks/useCutListUi.ts`

What is picked in the cut list, and how much of it is unfolded.

| | |
|---|---|
| `useCutListUi` | Picked: `selectedCutIds`, the `marquee` selecting them, and the `activePartId` that scopes playback. Unfolded: `expandedCuts`, `collapsedCutIds`, `renamingCutId`, with `toggleCutSettings`/`toggleCutCollapse`. None of it is saved with the document — it is where the user is looking, not what they made. |

## `src/hooks/useDialogs.ts`

Which dialog is open, and the state one of them owns.

| | |
|---|---|
| `useDialogs` | Settings, the tool-key list and help, plus the settings tab and the action waiting to be rebound. `openSettings(tab)` opens it on a tab; `closeSettings` and `closeToolKeys` also abandon a rebinding in progress — leaving one armed means the next key pressed anywhere is swallowed. That pair of lines was written out twice before. |

## `src/hooks/useExport.ts`

Getting the movie out: a recorded video, a GIF or PNG sequence, or several `.emv` files painted into one file.

| | |
|---|---|
| `useExport` | Returns the three export handlers. All of them paint through the app's own paint path rather than a second renderer, so nothing can drift from what the user watched. The refs that say an export is running stay in App, because usePlayback reads them every frame. |

## `src/hooks/useMosaicTool.ts`

The mosaic's drag rectangle and its dashed outline.

| | |
|---|---|
| `useMosaicTool` | Owns only the rectangle. What the mosaic is applied *to* stays with the caller, because it reads the composited canvas but writes to a resolved drawing layer — two different things. Takes its colour as a function, since a canvas cannot read a CSS variable and ignores an unparseable one without a word (#218). |

## `src/hooks/usePanelVisibility.ts`

Which panels are on screen, and the Tab that folds them all away.

| | |
|---|---|
| `usePanelVisibility` | The three panel flags and the left dock's choice, plus `toggleAllPanels` — which remembers exactly what was open, and where the timeline was scrolled to, since its container is unmounted while folded and comes back at zero. Exposes `panelOpen` for the dock and a ref for the key handler, which subscribes once. |

## `src/hooks/usePlayback.ts`

The playback clock: one rAF loop driving canvas, playhead, audio, video and the prefetcher.

| | |
|---|---|
| `usePlayback` | Owns `isPlaying`, `currentTime` and the four refs the loop reads instead of state. Returns those plus `playPause` and `stop`. Export runs through the same loop, at real time whatever speed is selected. |

## `src/engine/evaluateFrame.ts`

What the frame looks like at time t, before anything is drawn.

| | |
|---|---|
| `evaluateFrame` | Resolves the document to a scene: which cuts, their animation, their layer groups, their texts, and the camera. Pure and canvas-free. The renderer walks the result instead of working it out mid-draw, which is what removed `computeCutAnim` being called twice per cut per frame. |

## `src/engine/pendingBitmaps.ts`

Which pasted bitmaps a frame needs but does not have decoded yet.

| | |
|---|---|
| `bitmapPending` | Whether a bitmap is known but not yet drawable. The four-term predicate four places wrote out separately; the cost of them disagreeing is a blank layer cached under a signature that says it is complete. |
| `scanLayerBitmaps` | One layer split into what it can and cannot draw yet. The decoded half is only the ImageBitmaps, because that is the form the LRU evicts and so the only one worth touching. |
| `pendingBitmapIds` | Playback asks so it can hold the last frame instead of flashing a half-drawn one; the frame exporter asks so it can wait for the decode. Both used to be the same nested loop written twice. |

## `src/engine/selectCuts.ts`

Which cuts a frame is made of. The first piece of the scene engine: playback, scrubbing, export,
thumbnails and onion skin should all describe a frame the same way.

| | |
|---|---|
| `cutsAt` | The cuts playing at a moment, bottom track first. Half-open, so two cuts that touch never both claim the instant between them. |
| `visibleCutsAt` | What to draw, which is not the same question: while paused it also includes the cut being edited, or clicking a cut and finding a blank canvas becomes normal. |
| `onionNeighbours` | The cuts either side on the **same** track. `next` starts at `endTime`, because cuts abut and a strict comparison would find nothing in the common case. |
| `cutsToCache` | The cuts whose layers are worth caching: under the playhead, the current cut, and its shown onion neighbours. Caching every cut stalled the app. |
| `topCutAt` | The cut the playhead selects: topmost of those it is over, since the upper tracks are what a click would land on. |

## `src/hooks/useAudioTrack.ts`

The music track: the element that plays it, the copies of it a save needs, and the four ways one gets loaded or dropped.

| | |
|---|---|
| `useAudioTrack` | Owns `audioRef` and the AudioContext the export recorder taps, plus the two extra shapes of the same sound — a base64 dataURL so an `.emv` is self-contained, and a Blob (cached by the dataURL it came from) because IndexedDB can hold one and autosave cannot afford base64. Also `restoreAudio`, which puts a saved track back from any of its three stored shapes. |

## `src/hooks/useAppearance.ts`

What the app looks like: the accent colour, the chrome's saturation, and the colours picked recently.

| | |
|---|---|
| `useAppearance` | The three stored values and the two effects over them — applying the theme, and recording a colour as used only once the picker has settled, so a drag through the wheel does not fill the recent list. `applyTheme` is passed in, so the hook says nothing about the DOM. |

## `src/hooks/useAutosave.ts`

Debounced background saving, so a refresh or a crash never costs work.

| | |
|---|---|
| `useAutosave` | Saves `doc` after a quiet period. Waits for `ready()` - crash recovery has to decide first, or a new empty document overwrites the autosave the user is about to be offered - and skips while `busy()`. Failures come back as `error` rather than being swallowed. |

## `src/hooks/useServerStorage.ts`

Keeping projects on the local API server, and the rotating backups of them. Two hundred lines that
never touch cuts, layers, strokes, the canvas or the timeline - which is what made this the first
thing worth cutting out of App: not that it was the biggest concern in there, but that the cut was
the narrowest.

| | |
|---|---|
| `useServerStorage` | Save, open and delete server projects; snapshot every five minutes and rotate. Takes `buildData` and `restore` as functions rather than reaching for the document itself, because building one reads most of App's state and restoring one writes most of it - threading either in would make the seam wider than the thing it separates. |

## `src/hooks/useSelectionGesture.ts`

Dragging a floating selection: what is under the pointer, and what a drag from there does.

| | |
|---|---|
| `useSelectionGesture` | `hitTest` (knob, handle, inside, nothing - also used for the cursor), `begin` (starts a move / resize / rotate drag, or a warp with Ctrl), `move`, `end`. |

## `src/hooks/useLayerDrag.ts`

The move tool on a layer: a shifted copy on the overlay while the original is hidden, the offset committed on lift.

| | |
|---|---|
| `useLayerDrag` | `begin(e, pos, cutId, layerIds)`, `move`, `end` (dispatches moveLayers), `renderPreview`. |

## `src/hooks/usePathCapture.ts`

Recording a path with the pen - a camera move, a part's path, its sway curve, or the mosaic rectangle - and turning the points into whichever it was.

| | |
|---|---|
| `usePathCapture` | Holds `cameraCapture` / `pathCapture`; `active`, `begin`, `move`, `end`. |

## `src/hooks/useLiquifyTool.ts`

The liquify brush: the layer's pixels are pushed around in a copy and stamped back when the pen lifts.

| | |
|---|---|
| `useLiquifyTool` | Owns the buffer being pushed and the rectangle that has been touched. Commits an erase-hole plus a paste, not a plain paste — pixels that flowed away leave transparency, and painting over would let the original show through there. Calls `onHiddenChanged` so the composite can hide the real layer while the copy is on the overlay. |

## `src/hooks/useLiveOverlay.ts`

The canvas the current gesture is drawn on, over the document canvas.

| | |
|---|---|
| `useLiveOverlay` | Owns the overlay ref and the bookkeeping for drawing a stroke incrementally — only the new tail each frame, because redrawing a long stroke from the start on every move is what makes a pen feel heavy. Returns `clear` (stable, an effect depends on it), `renderStroke`, `schedule` (one draw per frame) and `restart` for a tool that rewrites what it has already drawn. |

## `src/hooks/useLocalDocuments.ts`

The document on this machine: `.emv` files, IndexedDB projects, the autosave crash recovery offers,
and the tabs that hold several documents at once. The mirror of `useServerStorage`, split along the
same line - three things that look separate and are one concern, because all three are "a document
that lives here rather than on a server" and all three go through `buildData` and `restore`.

| | |
|---|---|
| `useLocalDocuments` | Owns the local pickers, the tab list and their in-memory snapshots. Takes `buildData`, `restore` and `resetToEmpty` as functions: the first two because building a document reads most of App's state and restoring one writes most of it, the third for the same reason from the other end - emptying the document is App's business. |

## `src/hooks/useNotices.ts`

What the app is telling the user: a running job, a passing message, a failure that stays.

| | |
|---|---|
| `useNotices` | `progress`, `toast`, `error` and the YouTube `linkPrompt`, with the toast's three-second timer — re-armed when it is replaced, so a second toast gets its own three seconds. The error stays until dismissed because it used to be an alert, and a blocked alert looked exactly like nothing having happened. |

## `src/hooks/useAsk.ts`

What the app is asking the user, as against telling them - the other half of useNotices.

| | |
|---|---|
| `useAsk` | `ask.confirm(question, {okLabel})` and `ask.prompt(question, {value, okLabel})`, each returning a promise that settles when the user answers, so a question can be raised from a hook that renders nothing. `request` and `answer` go to `AskModal`, which draws it. Replaces `window.confirm`/`window.prompt`, which return false and null for ever once a browser is told to prevent additional dialogs - see `scripts/native-dialogs.mjs`. A prompt returns null rather than an empty string, and a second question declines the first rather than leaving it unsettled. |

## `src/hooks/usePanelLayout.ts`

Where the panels are and how wide they are: three panels that each dock left, dock right or float,
the drags that move and resize them, and the timeline's height. Pure geometry - it reads nothing
about the document, which is what made it separable whole.

| | |
|---|---|
| `usePanelLayout` | Owns the widths, the dock assignments, the floating positions and both drags. Returns the numbers to lay out with and three gesture starters. The panels themselves stay in App: a hook that returned them would need every prop each one takes, which is most of App. |

## `src/hooks/useServerProbe.ts`

Whether the project-storage API is reachable, re-checked with a backoff.

| | |
|---|---|
| `useServerProbe` | Polls with `nextProbeDelay` backoff and resets on window focus. Checking only once was the original bug: a server that was down at load stayed "down" all session, so the menus never rendered and clicking did nothing. |

## `src/hooks/useVideoImportState.ts`

What bringing a video into the project remembers.

| | |
|---|---|
| `useVideoImportState` | The hidden `<video>` and its bytes, the import dialog, extraction progress and whether it went to a background chip, the list of videos already fetched, the scene detector's progress and settings, and the two stop flags. The *logic* stays in App — it reads the document, the bitmap store and the paint path. The two stop flags are refs, because they are read inside loops that are already running. | Also `restore(field, deps)`: a stored video track back onto the element, the blob ref and the media state, like useAudioTrack's restoreAudio; and `run(deps)`: the import itself - extract as the dialog asked, store the frames, lay them out as cuts - taking the document at call time.

## `src/hooks/useTimelineView.ts`

How the timeline is being looked at.

| | |
|---|---|
| `useTimelineView` | The zoom (`pps`, plus `ppsRef` for handlers that must not close over a stale one), the visible pixel `win` that drives virtualisation, and `scrubbing` / `snapLinePos`. The window is the load-bearing part: rendering every cut block and ruler tick of a long film is tens of thousands of DOM nodes and stalls the whole app, so only one screen either side is rendered, recomputed on a frame rather than per scroll event. |

## `src/hooks/useToolSettings.ts`

What the pen is set to: which tool, what colour, how wide, how hard.

| | |
|---|---|
| `useToolSettings` | Twenty-eight names that are read everywhere and written almost nowhere — the opposite shape from the drawing code that consumes them. Owns `etool` (Ruler and Air are each two tools behind one button) and `toolSize` (the eraser keeps its own width), so no caller has to work either out again. |

## `src/hooks/useShortcuts.ts`

The document keydown listener, wired to what each shortcut does.

| | |
|---|---|
| `useShortcuts` | Reads the event, asks `shortcutFor`, calls the named action. Actions are read through a ref at event time, so the listener attaches once per keymap instead of on every render. |

## `src/hooks/useTextDrag.ts`

Grabbing a text object on the canvas and dragging it, and the measuring that hit-testing needs.

| | |
|---|---|
| `useTextDrag` | Owns the drag (which text, where it started, one document write per frame — a pen reports over a hundred moves a second and each write is a render plus a repaint) and the scratch context text is measured with. Returns `measureTextBox`, `hitTestText`, `startTextDrag`, `moveTextDrag` (true if it consumed the move) and `endTextDrag` (flushes the queued move, returns what ended so App can open the editor on a press that never moved). |

## `src/hooks/useTimelineGestures.ts`

Every way the timeline can be pointed at, in one place.

| | |
|---|---|
| `useTimelineGestures` | Pointer handling for the timeline: dragging cuts, resizing them, panning, and pinch zoom. One place, because seven copies of the gutter maths is where the dead wheel zoom came from. |

## `server/paths.js`

Where things live on disk and what they are called - the one place a path is built, so no route can forget to sanitise an id.

| | |
|---|---|
| `DATA_DIR` | `server/data/`, beside the server. |
| `safeId` | An id reduced to `[A-Za-z0-9_-]`, at most 64 characters: the server's only defence against a path in a project id, applied by every path builder. |
| `fileFor` | A project's JSON file. |
| `assetsDirFor` | A project's binary-asset directory, shared with its backups. |
| `newId` | A fresh project id: time in base 36 plus six random characters. |
| `ASSET_MIME` | Content type by extension for a stored asset. |
| `AUDIO_MIME` | The same for the extensions webm / mp4 / ogg share between audio and video - the asset id says which, and this is the audio answer. |
| `BACKUP_KEEP` | How many snapshots a project keeps: twelve. |
| `backupDirFor` | A project's backup directory. |
| `safeStamp` | A snapshot stamp reduced to `[0-9A-Za-z_-]`, at most 40 characters. |
| `audioType` | Content type for an extracted audio file, by extension. |
| `videoType` | Content type for a downloaded video file, by extension. |
| `thumbFor` | A project's preview image, beside its file: the frame open when it was saved. |
| `FOLDERS_FILE` | The folder list. Not `.json`, so the project listing never takes it for a project. |

## `server/folders.js`

Folders for saved projects: a path on each project, not a directory on disk, so moving is a metadata write. Removing a folder moves its contents up; nothing here deletes a project.

| | |
|---|---|
| `normFolder` | A folder path as stored: segments trimmed, characters a file manager refuses removed, `..` and empty parts dropped, at most 16 deep. Never refuses - "" at worst. |
| `parentOf` | The folder a folder is in; "" at the top. Mirrors `parentFolder` in `src/core/projectFolders.ts`. |
| `isInside` | Whether a path is a folder or beneath it. Mirrors `inFolder`. |
| `movePath` | A path with one folder renamed or moved; other paths unchanged. |
| `removedPath` | Where a path ends up when a folder is removed: up one level. |
| `withAncestors` | Every folder given plus the folders above each, sorted. |
| `readFolders` | The stored folder list - what keeps an empty folder in existence. |
| `writeFolders` | Store the folder list, temp file then rename. |

## `server/errors.js`

What a failed request is told. Nine handlers used to send `String(e)`, which carries filesystem paths to whoever called the API - through the dev server's LAN proxy, anyone on the network.

| | |
|---|---|
| `publicMessage` | The part of an error safe to send: a Korean sentence for a known code (a full disk, a permission, a missing file), otherwise `GENERIC`. Never the message, which is where paths live. |
| `sendError` | Logs the whole error with the route that failed, and sends `publicMessage` as a 500 - unless the response has already started streaming, when the log line is all that is possible. |
| `GENERIC` | The sentence sent for an error with no known code. |

## `server/projects.js`

The project routes: list, fetch, create, overwrite, delete, and the binary assets beside each project.

| | |
|---|---|
| `listJsonDir` | The `.json` files in a directory, summarised, newest first; a file that will not parse is left out rather than failing the whole listing. Backups list through it too. |
| `projectRoutes` | Mounts `/api/projects` and `/api/projects/:id(/asset/:assetId|/assets)` on an Express app. |

## `server/backups.js`

Rotating snapshots of a project's JSON, and the pruning of assets no retained snapshot names.

| | |
|---|---|
| `backupRoutes` | Mounts `/api/backups/:key(/:stamp)` on an Express app. |

## `server/youtube.js`

Local-only: audio and video from a URL through yt-dlp, with ffmpeg for merged formats.

| | |
|---|---|
| `youtubeRoutes` | Mounts `/api/youtube-audio` and `/api/youtube-video` on an Express app. |

## `server/rateLimit.js`

A token bucket, so one caller cannot use the whole server.

| | |
|---|---|
| `createRateLimiter` | Bucket rather than fixed window - a window lets a caller spend the whole allowance at the end of one and again at the start of the next. Evicts least-recently-seen callers, so the table is not itself a way to exhaust memory. |
| `rateLimit` | Express middleware around a limiter. Keyed by IP, which is a brake on accidents and casual abuse, not access control. |

## `server/youtubeUrl.js`

Which addresses the importer will hand to yt-dlp.

| | |
|---|---|
| `isYouTubeUrl` | Parses rather than pattern-matches, because both obvious string checks are wrong in opposite directions. |
| `YOUTUBE_HOSTS` | Hosts yt-dlp is allowed to be pointed at. |

## `src/tools/canvasTools.ts`

What each tool does when the pen goes down, and when it moves.

| | |
|---|---|
| `TOOLS` | One entry per tool, keyed by the effective tool name, each `{down, move}` over the same context object (`toolCtx` in App). The value is that a tool's two halves sit together — they used to be 150 lines apart in two switches. The *end* of a gesture is deliberately not here: it is decided by which gesture is in flight, not by which tool is selected now, and the two can differ. |

## `src/export/byteWriter.ts`

A growable byte buffer, little-endian. Both export formats want one for the same reason: a JS array
holds each byte as a number - eight bytes of heap per byte of output - so a handful of full-size
frames becomes hundreds of megabytes before anything is written.

| | |
|---|---|
| `ByteWriter` | Doubles a Uint8Array instead of collecting bytes in an array. `u32` uses `>>>` so a CRC or an offset with its top bit set does not come out negative and write the wrong bytes. |

## `src/export/download.ts`

Handing a finished file to the browser. Written three times over - the project save's fallback,
the frame/GIF export and the screen recording - and two of the three never revoked the object URL,
which pins the whole Blob for the life of the page.

| | |
|---|---|
| `downloadBlob` | Save a Blob to the user's downloads under a given name. Revokes the URL on a delay, because the click only starts the download and revoking mid-read cancels it. |

## `src/export/gif.ts`

A GIF89a encoder, because a transparent animation is what was asked for and no browser API makes
one: MediaRecorder loses the alpha channel above about 480p, and WebCodecs reports `alpha: 'keep'`
unsupported for every codec it offers.

| | |
|---|---|
| `GifWriter` | A GIF being written one frame at a time; `encodeGif` is this with every frame handed over at once. Streaming is easy for this format because every frame already carries its own local colour table - nothing is shared, so a frame written after the next piece is loaded encodes identically. Refuses to finish with no frames, since a GIF of a header and a trailer is something a viewer opens and shows nothing for. |
| `encodeGif` | Assemble an animated GIF. Each frame carries its own palette, and disposal 2 is what stops a transparent animation smearing the previous frame through the gaps. |
| `buildPalette` | Colours actually used, exact while they fit in 255. Past that the least-used fold into their nearest neighbour, which suits a drawing of flat colour plus anti-aliasing. |
| `toIndices` | One frame as palette indices, with slot 0 for anything under the alpha cutoff. |
| `lzwEncode` | GIF's variable-width LZW, including the clear code when the table fills - a decoder that did not expect it would read garbage from the first full table on. |
| `paletteBits` | The bit width for a colour table of a given size, never below the 2 GIF requires. |

## `src/export/recorder.ts`

The pieces of recording the canvas to a video that do not depend on the app.

| | |
|---|---|
| `pickRecordingType` | The best container/codec this browser records (mp4 h264 first, then webm), and the file extension; empty means "let MediaRecorder choose". `isTypeSupported` is injected so it is testable. |
| `frameSource` | A canvas stream that takes a frame only when asked, so the recording is painted on a fixed grid (#156); falls back to self-sampling at the given fps where requestFrame is missing. |
| `startRecorder` | A started MediaRecorder over the tracks, retried without the type if the browser refuses it, handing the finished Blob to a callback. |

## `src/export/zip.ts`

A store-only ZIP writer, for the PNG frame sequence a transparent project exports as.

| | |
|---|---|
| `ZipWriter` | A ZIP being written one entry at a time. `makeZip` is this with every entry handed over at once. The whole-archive version had to know all of them first, to allocate one exact buffer - fine for one project, wrong for a queue of them (#123), which works by never holding more than one piece. Entry bytes are copied in, so a caller may reuse one buffer per frame. |
| `makeZip` | Builds the archive in memory. Store-only because PNGs are already deflated, which keeps this pure arithmetic that unit tests can check without a browser. Refuses zip64-sized input rather than writing a wrong header. |
| `crc32` | The checksum ZIP entries carry. Table built on first use. |
| `dosDateTime` | Packs a `Date` into the two 16-bit fields the format stores. Clamps below 1980 instead of writing a negative year. |
| `frameName` | `frame_0007.png`, padded so alphabetical order is also frame order - which is how editors import a sequence. |
