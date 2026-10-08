# Known Gaps

What does not work yet, so you do not have to find out the hard way.

## Format

- **Rich text** (mixed fonts, sizes or colors inside one text layer) is not in the format.
- **Shared design parts** (`include`) are not in the format.
- **Per-card layer overrides** are not in the format.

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
