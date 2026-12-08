# SVG convention for Motion Lab

Motion Lab animates **one SVG file** that holds a fixed base and two or more **states**.
A state is one variant of the changing part (for example, a facial expression).
The lab reads the structure from element ids. Design tools write layer names as ids,
so you name layers and do not edit XML.

## Required

1. One file. One `viewBox`. All states use the same coordinate space.
2. Each state is a top-level group with the id `state-<name>`.
   - `<name>` uses lowercase letters, digits and `-` only. Examples: `state-original`, `state-wink`.
   - The order of the groups in the file is the default order on the timeline.
   - Each state group is complete: it shows the whole variant when it is the only visible state.
3. Everything that is not inside a `state-*` group is the base. The base never moves.

## Optional

| Id | Effect |
|---|---|
| `background` | The "Transparent background" switch hides this element. Put it first in the file. |
| `<state>-<part>` inside `state-<state>` | A **part** for shape morph. Example: `wink-eye` and `happy-eye` morph into each other. |
| `pulse` | The lab adds a slow, subtle opacity pulse to this element. |

Rules for morph parts:

- A part is one `<path>` with **one closed contour** (no holes, no second `M`).
- A part has no `transform` attribute. Flatten transforms in your design tool before export.
- A part needs a hole (an eye highlight)? Draw the hole as a separate shape in the hole color, with no part id. The lab draws it above the morphing part.
- Give a `<state>-<part>` id only to shapes that morph. Other shapes need no id.
- Parts with the same `<part>` name in two states morph. Other shapes in the state cross-fade.
- A morph between very different shapes (an open eye and a closed eye) looks wobbly. This is a limit of point interpolation.

## Things that break the lab

- **Duplicate ids.** Ids must be unique in the file. Use the `<state>-<part>` prefix for this reason.
- **A state group that is a copy of the whole drawing.** Then the base is drawn two times and the "base" is empty. Put only the changing shapes in each state.
- **Shared `<style>` classes** (`.cls-1 { … }`). Illustrator writes these by default. They can leak into the page. Export with presentation attributes (see below).
- **Embedded raster images.** Fades and wipes work, but morph does not, and the file gets large.
- **Different canvas sizes for each state.** Every state must line up on the same `viewBox`.

## Export settings by tool

These settings come from memory, not from a test export. After the first export, check the ids in the file.

| Tool | Setting |
|---|---|
| Figma | Export → SVG → enable "Include 'id' attribute". Layer names become ids. |
| Illustrator | Save As SVG → Object IDs: "Layer Names"; Styling: "Presentation Attributes". |
| Affinity Designer | Export → SVG → More. Affinity writes layer names as ids; enable "Flatten transforms". (Not verified against every Affinity version: check one export.) |
| Inkscape | Set each group's **id** in Object Properties (Ctrl+Shift+O). The layer label is not the id. Save as "Plain SVG". |

## Minimal example

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400">
  <rect id="background" width="400" height="400" fill="#fff"/>
  <g id="body"> … head, hair, collar … </g>
  <g id="state-neutral">
    <path id="neutral-eye" d="…"/>
    <path id="neutral-mouth" d="…"/>
  </g>
  <g id="state-smile">
    <path id="smile-eye" d="…"/>
    <path id="smile-mouth" d="…"/>
    <path id="smile-blush" d="…" fill="#f9a"/>
  </g>
</svg>
```

## Prompt block for generated SVGs

Paste this into the prompt when an AI tool or a script generates the SVG:

> Output one SVG with a single viewBox. Put the parts that never change at the top level.
> Put each variant in its own top-level `<g id="state-NAME">`, in the order they should play.
> A state group contains only the shapes that change, not the whole drawing.
> If a white background is needed, make it `<rect id="background">` as the first element.
> For shapes that should morph between states, use one closed `<path>` with id `NAME-PART`
> (for example `wink-eye`, `happy-eye`), with no transform and no holes.
> Use fill/stroke attributes, not `<style>` classes. Make all ids unique. Do not embed raster images.
