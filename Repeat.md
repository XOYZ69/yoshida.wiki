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
- Loop names must be identifiers and not reserved words (error 1103).
- More than **1000 iterations** is error 5001. A card may draw at most 500 layers after expansion.
- A repeated layer **cannot be referenced** from other layers with `@` (error 3005), because it has no single position. Reference a non-repeated layer, or a [group](Layer-Group) that contains the repeated layers: `@group.bounds.*` covers all iterations.
- [`extends`](Extends) merges `repeat` key by key like other objects.
- In the editor, a repeated layer is moved as a whole: the offset applies to every iteration.
