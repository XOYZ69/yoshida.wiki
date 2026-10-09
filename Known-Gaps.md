# Known Gaps

What does not work yet, so you do not have to find out the hard way.

## Format

- **Rich text** (mixed fonts, sizes or colors inside one text layer) is not in the format.
- **Shared design parts** (`include`) are not in the format.
- **Per-card layer overrides** are not in the format.
- **Lists are all or nothing**: a card's list value replaces the default completely; a card cannot override a single item. See [Params](Params#lists).
- **List item fields are scalar types only** (`number`, `integer`, `text`, `bool`, `color`): no `enum` fields, and no per-field defaults or checks.
- **Groups cannot `repeat`** and have **no local coordinates** (no group origin or `translate`); layers inside a group use canvas coordinates. See [Layer: group](Layer-Group).
- **Repeated layers cannot be referenced** (error 3005), not even one iteration, so one tile cannot point at another. See [Repeat](Repeat).
- There are **no named constants or helper expressions**; a formula used by several layers is written out in each.
- The **500-layer limit** counts visible layers only and is evaluated at render time per card, so `yoshida check` cannot report it. See [Repeat](Repeat#the-layer-limit).

## Drawing

- No **dashed or dotted strokes**, no line caps or joins: `stroke` is only `color` and `width`.
- No **arcs** or curves; build round shapes from ellipses or polygons.
- No **text outline** or text stroke.
- No **symbol font** is bundled; missing glyphs are drawn as boxes (warning 4003). Icons are polygons or images.
- Auto-shrink works **per text**, so repeated texts can end up at different sizes; there is no way to share one size.

## Output

- PNG only, with **no dpi metadata** and no other metadata. No **PDF** output, no bleed or crop marks, no page sizes. See [Saving, Images and Privacy](Saving-Images-and-Privacy#png-files).

## Wishes

Not planned or implemented yet, collected from building the [board game example](Example-Board-Game):

- A group that can `repeat`, with group-local coordinates.
- Design-level named constants or expressions (such as `tile_x(i)`).
- `yoshida check` evaluating the layer limit per card, and the 5001 message naming the layers that use most of the budget.
- Indexed references to repeated layers (one iteration's position).
- `enum` fields in list items; overriding single items of a default list.
- A shared size for repeated auto-shrink texts.
- Dashed lines, arrows, arcs, text outline, a bundled symbol font.
- `canvas.dpi` stored in the PNG, bleed and crop marks, PDF output.

These are candidates for a later 1.x or 2 format. See [Limits and Versioning](Limits-and-Versioning).

## Images

- In the browser, `https://` images only load when the remote server sends CORS headers.
- The server does not download images at all; upload them with the project.
- The CLI downloads images; behind a TLS-intercepting proxy the download can fail. Use `--offline` and local files then.

## Builder

- Layers inside a **rotated group** show unrotated selection boxes on the canvas.
- **Groups have no resize handles**; their size comes from their layers.
- **Repeated layers** are moved as a whole: the offset applies to every iteration.
- **Polygons** rotate around their bounds centre, which moves when points change.

See [Builder: Canvas](Builder-Canvas).

## Distribution

- The **macOS binaries are unsigned**. `start.sh` clears the quarantine flag; if that is not possible, Gatekeeper may ask once (right-click, Open).
- On **Windows**, only x86_64 is prebuilt. `zig build -Dtarget=aarch64-windows` works from source.
- The example fonts copied from the old Python version include **commercial fonts** (Matrix, ITC Stone Serif, yumin). A bundle that contains them is for private testing only. See [Third-Party Notices](Third-Party-Notices).

## CLI

- `yoshida migrate` is not implemented (there is only format 1).
- There is no option to pick a design for CSV card data on the command line; list the file in a set of `yoshida.json`. See [Project Layout and Manifest](Project-Layout-and-Manifest).
