# Motion Lab — user guide

Motion Lab turns one SVG with several **states** (for example, facial expressions) into a looping animated SVG.
The output is one self-contained `.svg` file. It has no script, and it plays in any modern browser.

## Quick start

1. Open `motion-lab.html` in Chrome, Firefox, Safari or Brave. A double-click is enough; no server is necessary.
2. The lab loads the Igor demo. To use your own drawing, click **Open SVG…** or drop the file on the stage.
3. Edit the timeline in **02 / Timeline**. The preview updates at once.
4. Click **Export animated SVG**.

Your SVG must follow the naming rules in [`svg-convention.md`](svg-convention.md).
In short: each state is a top-level `<g id="state-NAME">`, and everything else is the fixed base.

## Panels

| Panel | What it does |
|---|---|
| 01 / Source | Opens an SVG. The box below the button lists problems in the file. Green means no problems. |
| 02 / Timeline | The steps of the animation. See below. |
| 03 / Finishing touches | **Subtle pulse** animates `#pulse`, if the file has it. **Transparent background** removes `#background`. |
| 04 / Export | Animated SVG, PNG of the current frame, static SVG of the current frame, timeline JSON (export and import). |
| Transport | Play/pause, restart, scrub bar. The strip above the scrub bar shows the steps; click a block to jump to it. |

## Timeline

Each step has two rows:

- Row 1: the **state**, and the **hold** time in seconds (how long the state stays still).
- Row 2: the **transition** to the next step, its **duration** in seconds, and the **easing**.

Steps play from top to bottom. With **Loop** on, the last step changes back to the step in **Loop from step**.
With **Loop** off, the animation stops on the last step.

### Intro and loop

**Loop from step** splits the timeline in two parts:

- The **intro**: the steps before the selected step. They play one time, when the SVG loads.
- The **loop**: the selected step to the last step. This part repeats.

Step 1 is the default: there is no intro, and the full timeline loops. In the strip, intro blocks are dimmer.
The scrub bar shows the intro and one pass of the loop.

Rules:

- One cycle lasts the sum of all holds and all transition durations.
- A state can appear in many steps, for example `happy → wink → happy → original`.
- Two neighbor steps with the same state make one longer hold; their transition has no effect.
- `cut` ignores its duration.
- Use ↑ ↓ to move a step, × to remove it, and **+ Add step** to add one at the end.

### Transitions

| Transition | Effect |
|---|---|
| `cut` | Instant change. |
| `dissolve` | Cross-fade. |
| `reveal-l`, `reveal-r`, `reveal-up`, `reveal-down` | A straight wipe. The new state shows behind the moving edge; the old state shows in front of it. They never overlap. |
| `slide-l`, `slide-r`, `slide-up`, `slide-down` | Cross-fade with a small move (2.8 % of the drawing size). |
| `pop` | Cross-fade with a small scale (88 % → 100 %) around the center of the state. |
| `morph` | Shape interpolation of matching **parts** (for example `happy-eye` → `wink-eye`). Other shapes cross-fade. If the two states share no part, `morph` acts as `dissolve` and the panel says so. |

Morph works best between similar shapes. An open eye that morphs into a closed eye can wobble, because the lab moves points along the outline.

### Easing

| Easing | Use it for |
|---|---|
| `smooth` | Default. Slow start and slow end. |
| `linear` | Constant speed. Good for wipes. |
| `ease-out` | Fast start, soft landing. Good for `pop` and `slide`. |
| `ease-in` | Soft start, fast end. |

## Recipe: a logo that is mostly still

A logo must stay calm. Use long holds and short transitions, and show the unusual state rarely.
`data/igor-logo.timeline.json` is an example. To use it, click **Import timeline (.json)**, then **Export animated SVG**.

- The intro (3.5 s, plays one time): happy → wink → a short "dangerous" face → happy. Quick changes catch the eye on page load.
- The loop (41 s): happy and wink, each held 2.6 to 3.6 s. The holds are uneven and each change uses a different transition, so the pattern does not feel mechanical. The dangerous face shows two times for less than 1 s.
- A long loop with uneven holds looks random. SVG SMIL has no random function, so true randomness is not possible without script.
- Start the timeline on the state that you want as the still image: some viewers show only the first frame.

## Exports

| Button | Result |
|---|---|
| Export animated SVG | The final file. It contains the timeline in `<metadata>`, so **Open SVG…** on this file restores the timeline. |
| Save PNG of current frame | 1024 px raster of the frame under the scrub head. |
| Save static SVG of current frame | An editable vector of that frame, with no animation. |
| Export / Import timeline (.json) | The timeline only. Use it to keep several timelines for the same drawing. |

The **pulse** and **transparent background** switches are not saved in the exported file. Set them again after you open it.

## Use the exported SVG on a web page

```html
<img src="igor-animated.svg" alt="Igor" width="256" height="256">
```

An `<img>` tag is enough: the animation is SVG SMIL and needs no script.
CSS `background-image` and `<object>` also work. The file has a `prefers-reduced-motion` rule for users who ask for less motion. Nobody has tested whether this rule stops SMIL in each browser.

Design tools (Affinity, Illustrator, Figma) import the file as static layers. They do not play SMIL. Edit the source SVG, not the export.

## Problems in the panel

| Message | What to do |
|---|---|
| Fewer than 2 states | Add `<g id="state-NAME">` groups. See the convention. |
| Duplicate ids | Rename the shapes. Every id must be unique in the file. |
| … has a transform / more than one contour | That part cannot morph. Flatten the transform, or split the shape. It cross-fades instead. |
| … share no morph part. It dissolves instead. | Give matching shapes matching names: `wink-eye` and `happy-eye`. |
| Invalid XML / no viewBox | Export the SVG again from your design tool. The lab keeps the previous file. |

## For developers

- `?debug=1` logs every keyframe track to the console.
- `?src=path/to/file.svg` loads a file when the page is served over http (for example `python3 -m http.server`). This path has no test yet.
- `window.motionLab` exposes `timeline`, `tracks`, `renderSVG(t)`, `getSVG()`, `rebuild()` and `loadSVG(text, name)`.
- The design and the acceptance tests are in [`briefs/2026-12-08-timeline-and-import.md`](briefs/2026-12-08-timeline-and-import.md).
