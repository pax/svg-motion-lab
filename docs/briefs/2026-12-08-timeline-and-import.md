# Brief: generic Motion Lab — timeline, mixed transitions, external SVGs

Status: ready for Sonnet. Author: Opus, 2026-12-08.

## Goal

Turn the Igor-only lab (`tmp/igor-motion-lab.html`) into a generic lab, `motion-lab.html` at the project root.
It loads any SVG that follows `docs/svg-convention.md`. It plays a **timeline** of steps, and each step has its own transition.
It exports one self-contained animated SVG (SMIL), as today.

Keep `tmp/igor-motion-lab.html` unchanged. It is the reference for look and behavior.

## Constraints

- One HTML file. No libraries, no build step, no network. It must work when opened as `file://`.
- Keep the current visual style (copy the CSS from the Igor lab).
- Native SMIL for preview and export, as today. The exported SVG has no script.
- The file is large: plan the structure before you write. Target ≤ 700 lines of JS + HTML (the embedded Igor SVG is extra).

## Inputs

1. **Built-in demo:** create `data/igor.svg` in the convention, from `window.IGOR_ART` in the Igor lab.
   - `<rect id="background">`, then the base paths from `IGOR_ART.body` (keep their ids), then `state-original`, `state-wink`, `state-happy`.
   - Each state contains its morph parts from `IGOR_ART.morph[state]`: `<state>-eye`, `<state>-mouth`, `<state>-extras`, and `happy-pink` (fill `#FB90AB`). Fill `#101010`, `fill-rule="evenodd"`.
   - Add `<circle id="pulse" cx="882" cy="198" r="18" fill="#12E5EE" opacity="0"/>`.
   - **Check:** render each state of `data/igor.svg` and the matching `IGOR_ART.expressions[state]` in headless Chrome; the pixels must match. If eye+mouth+extras do not equal the expression, stop and report.
   - Embed the text of `data/igor.svg` in `motion-lab.html` as the default, so `file://` works without fetch.
2. **Open SVG:** a file picker and drag-and-drop on the stage. When the page is served over http, `?src=path.svg` fetches it as well.
3. **Sanitize** on import: remove `<script>`, `<foreignObject>`, `on*` attributes, and `href` values that start with `javascript:`.
4. **Validate** on import, and show the problems in a panel (not only in the console): fewer than 2 states; duplicate ids; a morph part with a transform or more than one `M`; a `viewBox` that is missing.

## Timeline model

```json
{
  "version": 1,
  "loop": true,
  "steps": [
    { "state": "original", "hold": 1.4, "transition": "dissolve", "duration": 0.6, "ease": "smooth" },
    { "state": "wink",     "hold": 1.0, "transition": "reveal-l", "duration": 0.5, "ease": "smooth" },
    { "state": "original", "hold": 0.8, "transition": "pop",      "duration": 0.4, "ease": "ease-out" },
    { "state": "happy",    "hold": 1.5, "transition": "morph",    "duration": 0.8, "ease": "smooth" }
  ]
}
```

- Step *i* shows `state` for `hold` seconds. Then it changes to the state of step *i+1* with `transition` over `duration` seconds.
- The last step changes to step 0 when `loop` is true. When `loop` is false, the last transition is ignored and the animation freezes (`fill="freeze"`).
- A state can appear in many steps. Two neighbor steps with the same state are allowed (the transition does nothing).
- Cycle length = sum of `hold + duration`.
- Default timeline for a new SVG: each state in file order, `hold` 1.4 s, `dissolve`, 0.6 s, `smooth`.

## Transitions

Each transition is a pure function: `(role, p, box) → { opacity, tx, ty, scale, clipX, clipY, clipW, clipH }`.
`role` is `"in"` or `"out"`, `p` goes from 0 to 1, and `box` is the viewBox.
A held state has `{opacity 1, tx 0, ty 0, scale 1, clip = whole box}`. A hidden state has opacity 0 and clip width 0.

| Id | In | Out |
|---|---|---|
| `cut` | jumps at p=0 | jumps at p=0 (duration is ignored) |
| `dissolve` | opacity p | opacity 1−p |
| `reveal-l` / `-r` / `-up` / `-down` | clip rect grows from the edge | clip rect is the complement |
| `slide-l` / `-r` / `-up` / `-down` | opacity p; moves from 2.8 % of box size to 0 | opacity 1−p; moves from 0 to −2.8 % |
| `pop` | opacity p; scale 0.88→1 | opacity 1−p; scale 1→0.88 |
| `morph` | see below | see below |

Reveal rule (this is the bug that was just fixed in the Igor lab): the incoming and the outgoing state **split** the box.
The incoming state shows only behind the wipe edge; the outgoing state shows only in front of it.
Never draw the incoming state on top of the full outgoing state.

`pop` scales around the center of the state group's bounding box (`getBBox()` at import).

## Rendering

- Each state is a wrapper `<g id="lab-<name>" clip-path=… opacity=…>` → transform groups → the original state content.
- Each property of each wrapper is one SMIL track over the whole cycle. Add keyframes at every step boundary.
  Use equal neighbor keyTimes for jumps (`cut`). A property that never changes gets no `<animate>`.
- Easing is per interval: `calcMode="spline"` and one keySpline for each interval.
  `linear` = `0 0 1 1`, `smooth` = `0.42 0 0.58 1`, `ease-in` = `0.42 0 1 1`, `ease-out` = `0 0 0.58 1`.
- **Static frames** (PNG, static SVG) evaluate the same tracks in JS with the same cubic-bezier curves.
  Today the Igor lab uses smoothstep for static frames and a bezier for SMIL, so the two differ slightly. Do not repeat this.
- **Morph:** for each part name that both states of a morph step have, sample both paths (as the Igor lab does: 96 points, best shift and direction).
  Draw one overlay `<path>` for each part, with a `d` track and an opacity track. The overlay is visible only during morph steps.
  During a morph step, the real parts in both states get opacity 0. The rest of both states dissolves. If no parts match, `morph` acts like `dissolve`, and the validation panel says so.
- `#pulse`, when present: a 2.3 s opacity loop `0;0.17;0`, as in the Igor lab. A checkbox turns it off.
- `#background`, when present: the "Transparent background" checkbox removes it.
- Keep the reduced-motion `<style>` from the Igor lab.
- Keep `<title>` and `<desc>`. Add the timeline JSON in `<metadata id="motion-lab-timeline">`, so that a re-import of an exported SVG restores the timeline. On import of such a file, strip the lab wrappers and the animations first.

## UI

- Left panel: "01 / Source" (open file, file name, validation panel), "02 / Timeline", "03 / Finishing touches", "04 / Export".
- Timeline: one row for each step: state `<select>`, hold (s), transition `<select>`, duration (s), ease `<select>`, buttons up / down / remove. One "Add step" button.
- Above the scrub bar: a strip with one block for each hold and for each transition, sized by time, labeled with the state or the transition. A click on a block seeks to its start.
- Keep play/pause, restart, scrub, and the time display.
- Exports: animated SVG, PNG of the current frame, static SVG of the current frame, timeline JSON. Add "Import timeline JSON".
- Keep `window.motionLab = { timeline, renderSVG, getSVG, rebuild }` as the debug hook. Add a `?debug=1` flag that logs the tracks of each state to the console.

## Acceptance (measure, do not assume)

Use headless Chrome screenshots of paused frames, as in `docs/activity-log.md` (2026-12-08 entry).
Each inline SVG needs unique ids in the harness, or the frames share their clip paths.

1. Built-in Igor, default timeline: frames at the middle of each hold show exactly one expression.
2. A timeline that uses every transition once: at the middle of each transition, at most two states are visible. For reveals, no pixel shows two states at the same time.
3. The PNG frame and the paused live frame at the same time differ by less than 1 % of pixels.
4. An exported SVG, opened in Chrome by itself, plays. Re-imported, it gives the same timeline.
5. A hand-made SVG from the minimal example in `docs/svg-convention.md` loads and plays.
6. A broken SVG (one state, duplicate ids) shows the problems in the panel and does not crash.

## Out of scope (go to the backlog)

Iris (circle) and blur transitions; overshoot easing; per-part animation (blink without a state change); a multi-file import (one file per state).

## Stop and ask when

A step needs a change to `docs/svg-convention.md`, a library, or a server.
Report what you measured and what you assumed. Update `docs/backlog.md` and `docs/activity-log.md`.
