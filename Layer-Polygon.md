# Layer: polygon

A shape through a list of points: a triangle, a banner, a star, or an open line.

```json
{
  "id": "corner",
  "type": "polygon",
  "points": [[0, 0], [180, 0], [0, 190]],
  "fill": "with_alpha(accent, 0.8)",
  "stroke": { "color": "#FFFFFF", "width": 2 }
}
```

Plus the [fields every layer has](Layers), except `anchor`.

| Field | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `points` | array of `[x, y]` | required, at least 3 points | Absolute canvas coordinates |
| `closed` | bool literal | `true` | `false` draws an open line through the points |
| `fill` | color | `#FFFFFFFF` | Ignored when the polygon is not closed |
| `stroke` | `{ color, width }` | none | `color` defaults to opaque black, `width` to `1` |

- Fewer than 3 points is error 1109. A point that is not a two-item array is error 1103.
- Points are **absolute canvas coordinates**; `anchor` does not apply.
- Every coordinate is an [expression](Expressions), so polygons scale with params: `[["10%", 0], ["canvas.w - 40", "height * 0.5"]]`. The first value of a point is a horizontal coordinate (`%` is a percentage of the canvas width), the second a vertical one.
- `closed` must be the literal `true` or `false`, not an expression.
- `rotate` turns the polygon around the centre of its bounds.

In the editor you drag polygon points on the canvas. See [Builder: Canvas](Builder-Canvas).
