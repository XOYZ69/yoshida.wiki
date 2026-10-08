# Builder: Inspector

The right panel shows every field of the selected layer.

## One layer selected

Fields are grouped as:

1. **Layer**: id, type, note, visible, opacity, anchor and so on.
2. **Position and size**, with align-to-canvas buttons and `rotate`.
3. **Appearance**: fill, stroke, radius, font, size, color... For text this includes auto-shrink (`max_width`, `max_height`, `min_size`).
4. **Repeat** and **Effects**.

Every field takes a literal or an expression, see [Expression editor](Builder-Expression-Editor). The `value` / `expr` switch and the `param` menu bind a field to an expression or a param. Number labels can be dragged sideways to scrub the value. Colors use the built-in color picker.

Fields a layer inherits through [`extends`](Extends) are marked ↳; editing one adds an override.

Instead of listing problems inside the inspector, each section shows a small chip such as "● 2 errors ▲ 1 warning, show ›" that filters the [Problems panel](Builder-Problems) to that layer.

## Several layers selected

- **Align**: left, centre, right, top, middle, bottom.
- **Distribute** with equal gaps (3 or more layers).
- **Duplicate** and **delete**.

## A group selected

A group shows rotate, visible, opacity, effects and **Ungroup**. A group has no position or size of its own.

## Nothing selected: the design

- name
- canvas width and height (expressions allowed, for example `421 * scale`), background
- fonts: add a font name and choose a font file from the project; a missing font file is marked
- a link to the JSON editor for anything the builder does not cover

![The design settings](images/builder-v04-dark-params.png)
