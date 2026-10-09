# Repeat

`repeat` draws a layer once per iteration. Inside the layer's fields the loop names are in scope.

```json
"repeat": { "count": "level", "index": "i" }
"repeat": { "each": "ingredients", "item": "ing", "index": "i" }
```

| Field | Kind | Meaning |
| --- | --- | --- |
| `count` | number or list | Number of iterations. Rounded down; negative is 0. A list counts its items: `"count": "stats"` is the same as `len(stats)` |
| `each` | expression yielding a list | Iterate over the list |
| `index` | ident | Name for the 0-based index. Default `i` |
| `item` | ident | Name for the current list item. Only with `each` |

Exactly one of `count` and `each` must be given (error 1111). `item` without `each` is error 1101.

## Example: a row of stars

```json
{
  "id": "stars",
  "type": "image",
  "anchor": "center",
  "src": "assets/star.png",
  "box": {
    "x": "50% + (i - (level - 1) / 2) * 56",
    "y": "@title.bounds.bottom + 50",
    "w": 48,
    "h": "auto"
  },
  "repeat": { "count": "level", "index": "i" }
}
```

A card with `level` 3 gets three stars, centred as a row.

## Example: one line per list item

```json
{
  "id": "stat_name",
  "type": "text",
  "anchor": "left",
  "at": { "x": "15%", "y": "@stats_row.bounds.top + 33 + i * 46" },
  "repeat": { "each": "stats", "item": "s", "index": "i" },
  "text": "{s.name}"
}
```

`s.name` reads a field of the current item, see [Params](Params#lists).

## Rules

- The `repeat` expressions themselves see params only (not the loop names).
- Loop names follow the same rule as [param names](Params#names), `[a-z_][a-z0-9_]*`, and must not be reserved words (error 1103): `"index": "tile"` and `"index": "row_2"` work, `"index": "Tile"` does not.
- More than **1000 iterations** is error 5001.
- A card may draw at most **500 layers** after expansion. See [the layer limit](#the-layer-limit) below.
- A repeated layer **cannot be referenced** from other layers with `@` (error 3005), because it has no single position. There is no way to read one iteration (such as "the position of tile 12"); compute it from the same formula instead. Reference a non-repeated layer, or a [group](Layer-Group) that contains the repeated layers: `@group.bounds.*` covers all iterations.
- A [group](Layer-Group) cannot have `repeat` (error 1101). To repeat a set of shapes, repeat each layer with the same position formula; [`extends`](Extends) from a hidden base layer saves retyping the shared fields.
- Each iteration of a text layer with auto-shrink (`max_width`, `max_height`) gets its own size, so neighbouring repeated texts can end up at different sizes (a long label shrinks, a short one keeps `size`). There is no way to make all iterations use the smallest size.
- [`extends`](Extends) merges `repeat` key by key like other objects.
- In the editor, a repeated layer is moved as a whole: the offset applies to every iteration.

## The layer limit

A card may draw at most 500 layers. The count is taken while the card is drawn:

- Every **visible** iteration of a repeated layer counts as one layer. Iterations whose `visible` is false do not count, so one repeated layer per variant with `"visible": "t.kind == 'safe'"` costs only the iterations that are actually drawn.
- A visible group counts as one, plus its visible layers. The layers of a hidden group do not count.
- Hidden layers do not count. Layers that are visible but lie outside the canvas do count.

Because it depends on card data, the limit is evaluated **at render time, per card**, not by `yoshida check`: `check` can report 0 errors for a project whose biggest card fails to render. The error 5001 (`more than 500 layers after repeat`) names the layer that crossed the line, which is not necessarily the layer that uses most of the budget. The layers up to the limit are still drawn and the PNG is still written; the run ends with exit status 1. See [Command Line](Command-Line#yoshida-render).

To stay under the limit, render your largest card while you work, keep variants as hidden iterations, and count roughly *visible layers per item x items*. The [board game example](Example-Board-Game) draws 4 to 6 visible layers per tile, about 250 layers per card for 40 tiles and the panel.
