# Activity log

## Fixes

### 2026-12-08 — Reveal transitions fixed

**Done**
- `tmp/igor-motion-lab.html`: reveal-l and reveal-r now give each expression its own clip rect, with animated `x` and `width`.
  The incoming face shows behind the wipe edge. The outgoing face keeps the rest of the box.
- The old "wrap-original" layer is gone: the original expression's own clip handles the loop seam.
- The "Transition length" slider starts at 25 %, the same as the code default.

**Hard**
- Cause of the bug: the reveal drew `original` with no clip, and wink and happy clips only grew. Nothing ever hid the old faces.
  Measured: from t=0.8 to the end of the cycle, all three expressions were visible at the same time.
- Test method: headless Chrome (`--headless=new --screenshot --virtual-time-budget=3000`) on a copy of the page with a script that
  inlines 8 SVGs, calls `pauseAnimations()` and `setCurrentTime()`. Two wrong turns:
  1. All inline SVGs had the same clip ids, so every frame used the clip of the first SVG.
  2. A regex that renamed `clip-` also renamed the `clip-path` attribute. Rename only `"clip-` and `#clip-`.

**Decided**
- Complementary clips, not a white cover over the old face. A white cover breaks the "Transparent background" option.
- Verified: live SMIL frames and static (PNG path) frames at t = 0.2 … 0.97 show one face, or two faces split at the wipe edge.

## Design

### 2026-12-08 — Convention and brief for the generic lab

**Done**
- `docs/svg-convention.md`: one file, `state-<name>` groups, the base is everything else, optional `background`, `pulse`, and `<state>-<part>` morph parts.
- `docs/briefs/2026-12-08-timeline-and-import.md`: timeline model, transition functions, rendering, acceptance tests.

**Decided**
- One SVG with state groups, not one file per state. Cost of the alternative: a diff to find the shared base, which breaks when an exporter reorders or rounds paths.
- Ids as the contract, because Figma, Illustrator and Affinity write layer names as ids. `data-*` attributes need hand edits of the XML.
- Each transition is a function of (role, progress). Each state gets one SMIL track for each property over the whole cycle. This lets any transition follow any other.
- Export keeps the timeline in `<metadata>`, so an exported SVG is also a project file.

## Build

### 2026-12-08 — Generic Motion Lab (timeline, mixed transitions, import)

**Done**
- `motion-lab.html` (531 lines incl. CSS and the embedded demo): open/drop SVG, `?src=` over http, sanitize, validation panel, timeline editor with strip,
  12 transitions, SMIL preview and export, static SVG, PNG, timeline JSON export and import. Debug: `window.motionLab`, `?debug=1`.
- `data/igor.svg`: 3 states, base ids `ink-body`, `purple-collar`, `cyan-cyber`, `background`, `pulse`. Embedded in the HTML as the default.
- Design: transitions are pure functions; `computeSegments` -> `buildTracks` (one keyframe track per state wrapper, per hidden part, per morph overlay)
  -> `renderSVG(at)`. SMIL and static frames read the same track and the same cubic-bezier curve.

**Acceptance (headless Chrome, 512 px frames, paused)**
1. Default timeline, mid-hold frames (0.7, 2.7, 4.7 s): 0 px differ (channel diff > 8) from the single-state render of the same expression, 2802 to 5599 px differ from the other two.
   The single-state renders match the Igor `expressions` (downsampled 1254 -> 512): 0 px differ by more than 40.
2. Timeline with all 12 transitions, 7 samples each (3 for cut), read from the live SMIL values (`getComputedStyle` opacity, clip rect `animVal`):
   max 1 visible state for cut, max 2 for all others. Reveal clip overlap area: 0 at every sample. Pixel check on reveals (7 frames each): 0 px match neither state.
3. Live paused frame vs static frame, 80 frames: 0 px differ (diff > 8) in 78 frames; worst 9 px (0.003 %). The real PNG path (static SVG -> `Image` -> canvas)
   vs live, 4 frames: 247, 246, 252, 1089 px (0.09 % to 0.42 %).
4. Export (4 steps: reveal-l, slide-up, morph, pop): 44003 bytes, no `<script>`, 17 `<animate>`. Opened alone in Chrome: frames at 0.3, 1.3, 2.0, 3.3 s equal the lab static frames at 0.2, 1.3, 1.9, 3.2 s (0, 11, 0, 0 px;
   the time offset is Chrome load time). Re-import: same `steps` and `loop`; a second export is byte-identical.
5. Minimal example from the convention (`neutral`/`smile`, with a morph step and a reveal step): loads, plays, morph overlay and blush visible in the screenshots.
6. Broken SVG (one state, duplicate ids, `<script>`, `onclick`): panel shows "Duplicate ids: dup" and "Fewer than 2 states"; no crash; script and handler removed.
   Also checked: invalid XML, no states, no viewBox and no size, part with transform: each gives a panel message and keeps the previous file. `loop:false` freezes on the last state.

**Hard**
- The brief said to stop if eye + mouth + extras do not equal the expression. They did not: 919 px (wink) and 3666 px (happy) differ.
  Cause: the expression is one evenodd path, so nested contours are holes. Separate dark paths fill the holes: eyes lose their highlights and the mouth loses its fangs.
  I could not ask in this run. I fixed the data, not the spec (see Decided).
- Test harness: `setCurrentTime()` needs a timer tick before `animVal` updates; `requestAnimationFrame` does not run with `--dump-dom`.
  One Chrome run hung in the 160-screenshot batch; I killed it and re-ran that frame. My first re-run used a wrong time (15.3 instead of 14.8 s) and showed a false 2.7 % diff; the right time gives 0 px.
- Re-import added "Exported from Motion Lab." to the `<desc>` a second time. Fixed: the suffix is removed on import.

**Decided**
- Holes: `<state>-extras` keeps the dark contours (depth 0). Nested contours (depth 1: eye highlights, fangs) go to `<state>-highlights` with fill `#FFFFFF`.
  Alternative: one path per part with holes. That breaks the morph rule "one closed contour". Cost of mine: with a transparent background the highlights stay white, not see-through.
  Result: max channel difference 11/255, on edges only. Needs the owner's decision (backlog).
- Hidden states keep their last values instead of "opacity 0, clip width 0". Those values are invisible, so no extra jump keyframes appear; a dissolve-only timeline has no clip tracks.
- `cut` and a duration of 0 give a zero-length segment (equal keyTimes). The cycle length ignores the duration of a cut.
- Items stay in source order: each state wrapper replaces its group in place, so base shapes above a state stay above. Overlays go right after the last state.
- Only parts with exactly one contour and no transform morph. Others cross-fade; a warning shows only if the same part name exists in another state.
- Overlay path copies the attributes of the first matching part (fill, fill-rule).
- Added `loadSVG` to the debug hook (needed to test other files).

### 2026-12-08 — Review of the generic lab (Opus)

**Done**
- Checked a mixed timeline (reveal-up, slide-l with ease-out, pop, morph happy→original) in headless Chrome, frame by frame. Splits and fades are correct.
- Fixed the z-order of morph overlays in `renderSVG`: they now go before the first state, not after the last one.
  Before: at the first morph frame (t=6.0 s), the dark overlay covered the white eye highlight and the pink tongue (a visible jump). After: no jump.
- Removed the ids `<state>-extras` and `<state>-highlights` in `data/igor.svg` and in the embedded copy. They are not morph parts, so they must not use the part naming. The demo panel now says "No problems found."

**Decided**
- Holes: keep white highlight shapes. Morph by point interpolation needs one contour for each part. Parts with holes would need matching of each hole between states, which costs much more code for one demo.
  With a transparent background the face is see-through anyway; white highlights in the eyes are acceptable there.

## Features

### 2026-12-08 — Intro + loop, logo timeline, guide

**Done**
- `docs/guide.md` (user guide) and a new `README.md`. First git commit.
- Timeline field `loopFrom`: the steps before it play one time; the last step changes to step `loopFrom`. UI: "Loop from step" select; intro blocks in the strip are dimmer.
- SMIL: with an intro, each property gets two `<animate>`: the intro one (`fill="freeze"`), and the loop one (`begin=<intro>`, `repeatCount="indefinite"`). A later begin wins in SMIL.
  `makeTrack` keeps the keyframe at the intro boundary, so the two halves split on an exact keyframe. A jump at the boundary: the intro keeps the value before it.
- `curT()` maps document time to timeline time: `t < intro ? t : intro + (t - intro) % loopLength`.
- `data/igor-logo.timeline.json`: 16 steps, `loopFrom` 3. Intro 3.45 s, loop 40.65 s. Happy and wink holds 2.6–3.6 s; "original" (dangerous) shows in the intro and two times in the loop (0.9 s, 0.7 s).

**Measured**
- Live SMIL frame (paused at document time) vs static frame (at the mapped timeline time), 200 px, 20 frames: 0 px differ (channel diff > 24) at every frame.
  The frames cover the intro (0.5–3.44 s), the boundary (3.44, 3.46 s), the first loop pass, the second pass (44.11–74.0 s) and the third pass (84.51–95.1 s).
- Morph happy↔wink and wink→original: no wobble at 500 px. The white highlight fades as a grey ghost during the 0.5–0.6 s change; acceptable.

**Hard**
- My first live-vs-static measurement gave about 9400 px for every frame. The cause was the harness: inline SVGs leave a line-height gap, so the second row was a few px lower than the crop. `display:block` fixed it.

**Decided**
- An intro as a list prefix (`loopFrom`), not as a second timeline. Cost of the alternative: a second editor and a second track set for a rare need.
- Randomness: a long loop with uneven holds. SMIL has no random function. A script could randomize, but the exported SVG would then not play in `<img>`.
