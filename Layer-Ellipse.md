# Layer: ellipse

An ellipse that fills its box. A circle is an ellipse with equal `w` and `h`.

```json
{
  "id": "badge",
  "type": "ellipse",
  "anchor": "center",
  "box": { "x": 900, "y": 130, "w": 110, "h": 110 },
  "fill": "foil ? #F5C542 : accent",
  "stroke": { "color": "#FFFFFF", "width": 6 }
}
```

Plus the [fields every layer has](Layers).

| Field | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `box` | `{ x, y, w, h }`, all number | required | The ellipse fills this box |
| `fill` | color | `#FFFFFFFF` | |
| `stroke` | `{ color, width }` | none | Drawn centred on the edge. `color` defaults to opaque black, `width` to `1` |

It has the same fields as [`rect`](Layer-Rect) except `radius`. The box rules (units, `anchor`, negative sizes) are the same.

Use `@badge.bounds.cx` and `@badge.bounds.cy` to place something at the centre, as in the [group](Layer-Group) example.
