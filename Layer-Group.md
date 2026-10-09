# Layer: group

A group holds other layers and draws them as one picture, so they can be organised, moved, hidden, faded and rotated together.

```json
{
  "id": "badge",
  "type": "group",
  "opacity": 0.9,
  "rotate": -8,
  "layers": [
    { "id": "badge_bg", "type": "ellipse", "box": { "x": 820, "y": 60, "w": 120, "h": 120 }, "fill": "accent" },
    { "id": "badge_text", "type": "text", "text": "{level}", "anchor": "center",
      "at": { "x": "@badge_bg.bounds.cx", "y": "@badge_bg.bounds.cy" } }
  ]
}
```

| Field | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `layers` | array of layers | required (error 1102) | Drawn in array order inside the group, first is bottom. Groups may contain groups |
| `id`, `note`, `visible`, `opacity`, `rotate`, `effects` | | | As in [Layers](Layers), applied to the group's picture |

## How it works

- A group has **no position or size of its own**. `@group.bounds.*` is the union of the bounds of its visible layers, including all [repeat](Repeat) iterations. An empty or fully hidden group has zero bounds at the origin. `@group.opacity`, `@group.visible` and `@group.rotate` can be referenced too.
- The layers inside are drawn into a separate picture. Then the group's [effects](Effects) (relative to the group's bounds, so `fade` and `crop` work on the group's edges), `opacity` and `rotate` (around the centre of the bounds) are applied, and the picture is composited at the group's place in the stack.
- Layers inside a group are ordinary layers: ids are unique across the whole design (error 1108), they can be referenced from anywhere, and they can use `repeat` and `extends`.
- A group itself cannot have `anchor`, `repeat` or `extends` (error 1101). To draw a set of shapes several times, repeat each layer inside the group with the same formula (see [Repeat](Repeat)). Nesting deeper than 16 levels is error 5001.
- A hidden layer (`visible: false`) is not drawn, but it can still be referenced with `@` and used as an [`extends`](Extends) base, inside a group or not. A hidden group's layers can be referenced too.
- Diagnostics inside a group use nested pointers, such as `/layers/2/layers/0/box/x`.

## Moving a group

Coordinates inside a group are canvas coordinates, not relative to the group: a group has no local origin or `translate`, so placing the same group at another spot means changing every coordinate inside it. In the editor, moving a group moves every layer in it. Group a set of layers with <kbd>Ctrl</kbd>+<kbd>G</kbd> (the group takes the place of the topmost selected layer and keeps the order) and ungroup with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>. See [Builder: Layers](Builder-Layers).

## Known limits

In the editor, layers inside a *rotated* group show unrotated selection boxes on the canvas, and groups have no resize handles (their size comes from their layers). See [Known Gaps](Known-Gaps).

![Layers in a group in the editor](images/builder-v03-light-group.png)
