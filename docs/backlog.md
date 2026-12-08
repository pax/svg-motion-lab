# Backlog

## Now
- [x] Reveal transitions draw every new expression over the old ones. Fixed in `tmp/igor-motion-lab.html` (2026-12-08).
- [x] The "Transition length" slider showed 45 %, but the code used 25 %. The slider now starts at 25 %.
- [x] Generic lab: timeline with mixed transitions, open any SVG, export with timeline metadata (`motion-lab.html`, `data/igor.svg`). Brief: `docs/briefs/2026-12-08-timeline-and-import.md`. Acceptance 1-6 measured; see activity log 2026-12-08.
- [x] Holes in Igor's eyes and mouth: keep white shapes (Opus decision, 2026-12-08). The convention stays: morph parts have one contour. See activity log.
- [x] Review fix: morph overlays were drawn above the states and covered white highlights and pink shapes at the first morph frame. Overlays now go under the states.
- [x] SVG naming convention for new artwork: `docs/svg-convention.md`.
- [x] User guide: `docs/guide.md`.
- [x] Intro + loop: `loopFrom` in the timeline. The steps before it play one time.
- [x] Logo timeline for Igor: `data/igor-logo.timeline.json` (3.45 s intro, 40.65 s loop).

## Later
- [ ] Iris (circle) transition: needs a mask, because a clipPath cannot show the complement of a circle.
- [ ] Blur transition (animate `feGaussianBlur` stdDeviation).
- [ ] Overshoot easing for pop. keySplines cannot overshoot (y in [0,1]); needs extra keyframes.
- [ ] Per-part animation without a state change (a blink).
- [ ] Import one file per state, and find the shared base by a diff.
- [ ] Igor lab: static frames (PNG) use smoothstep, SMIL uses a bezier. Small mismatch. The generic lab fixes it; the Igor lab keeps it.
- [x] Put the project in git (2026-12-08). `tmp/` stays out: it is in `.gitignore`.

- [ ] Export metadata keeps the timeline only. The pulse and transparent-background switches are not saved; a re-import resets them.
- [ ] A morph overlay takes its fill from the outgoing part. Two parts with different fills do not blend colors.
- [ ] Add `?t=` and a no-UI mode, so that tests need no harness copy of the page.
- [x] Demo validation showed 3 warnings. Fixed in the data: the non-morph shapes in `data/igor.svg` have no `<state>-<part>` id now. The panel says "No problems found." 

## Verified limits
- [-] Igor `expressions[state]` is one evenodd path. Separate paths for eye, mouth and extras do not give the same pixels: contours inside the eye or mouth are holes in evenodd, and dark ink fills them. Measured: wink 919 px, happy 3666 px differ (1254 px render). Fix used in `data/igor.svg`: split the extras into dark contours (`-extras`) and nested contours (`-highlights`, fill `#FFFFFF`). Result: max channel difference 11/255, only on edges.
- [-] Static-frame time in headless Chrome: `setCurrentTime()` in a synchronous loop does not update `animVal`. Wait one timer tick (60 ms) before each read. `requestAnimationFrame` never fires in `--dump-dom` mode.
