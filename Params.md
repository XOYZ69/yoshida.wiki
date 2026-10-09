# Params

Params are the inputs a card can set. Each one has a name and a type. Layers read them by name in [expressions](Expressions) and [templates](Expressions-Templates): `{title}`, `level * 2`, `accent`.

```json
"params": {
  "scale":       { "type": "number",  "default": 2, "min": 0.5 },
  "level":       { "type": "integer", "default": 4, "min": 0, "max": 12 },
  "title":       { "type": "text",    "default": "Untitled", "max_length": 60 },
  "foil":        { "type": "bool",    "default": false },
  "accent":      { "type": "color",   "default": "#660940" },
  "card_type":   { "type": "enum",    "options": ["spell", "trap"], "default": "spell" },
  "art":         { "type": "image",   "required": true },
  "ingredients": { "type": "list", "item": { "amount": "text", "unit": "text", "name": "text" }, "default": [] }
}
```

## Names

A param name follows the identifier rule `[a-z_][a-z0-9_]*` (lowercase letters, digits and underscores, not starting with a digit). It must not be a reserved word (`canvas`, `render`, `card`, `true`, `false`, `and`, `or`, `not`) or a [function name](Expressions-Functions); that is error 1106.

| Name | Valid? |
| --- | --- |
| `title`, `c_start`, `tile_num`, `stat2`, `_tmp` | yes |
| `tile_Num`, `Title` | no: uppercase letters |
| `2nd`, `tile-num` | no: starts with a digit, contains `-` |

The same rule applies to the loop names in [`repeat`](Repeat) (`index`, `item`), where a bad name is error 1103.

Params and layers live in separate namespaces, because layer references always start with `@`. A param called `background` and a layer called `background` can coexist.

## Types

| Type | Value in card data | Notes |
| --- | --- | --- |
| `number` | JSON number | Any real number |
| `integer` | JSON number | Whole numbers only |
| `text` | JSON string | |
| `bool` | `true` / `false` | |
| `color` | hex string such as `"#660940"` | `#RRGGBB`, `#RRGGBBAA`, or the 16-bit forms |
| `enum` | one of `options` | Literal word, not an expression |
| `image` | project path or `https://` URL | Used in `src` templates and image functions (`avg_color(art)`) |
| `list` | array of objects | Items described by `item` |

## Fields

| Field | Applies to | Meaning |
| --- | --- | --- |
| `type` | all | One of the types above |
| `default` | all | Literal value used when the card does not set it. A JSON literal, not an expression |
| `required` | all | `true`: the card must set it (error 2003). A required param has no default |
| `label`, `note` | all | Shown in the editor |
| `group` | all | Free text naming the editor section the param belongs to, such as `"Monster stats"`. Params with the same group are shown together in the editor's params list and card form, in order of first appearance; params without one come first. No effect on rendering |
| `min`, `max` | number, integer | Inclusive range (error 2002 when a card is outside it) |
| `max_length` | text | Maximum characters (error 2002) |
| `options` | enum | Non-empty array of strings |
| `item` | list | Object of field name to scalar type (`number`, `integer`, `text`, `bool`, `color`). Other types (`enum`, `image`, `list`) are error 1103 |

A param with neither `default` nor `required: true` is error 1107.

When a card leaves out a param that has no default and is not required (which 1107 prevents), the value would be the type's zero value: `0`, `""`, `false`, transparent, an empty list.

## Lists

A list param holds several items, each with the same fields:

```json
"stats": {
  "type": "list",
  "item": { "name": "text", "value": "number" },
  "default": []
}
```

In card data:

```json
{ "id": "001", "stats": [ { "name": "Speed", "value": 8 }, { "name": "Power", "value": 3 } ] }
```

Fields an item does not give take the zero value of their type (`0`, `""`, `false`, `#00000000`).

Item fields are scalar types only:

- There are **no `enum` fields** in list items. Use a `text` field; a typo such as `"shortcuts"` instead of `"shortcut"` is not an error, it simply matches none of your conditions.
- Item fields have **no defaults, `min`, `max` or `options`** of their own; a missing field is the zero value.
- A list `default` and a card's value **replace each other**: when a card sets the list, the default is not used at all, not even for items the card leaves out. A card cannot change just one item of the default list; it gives the whole list.

You can use a list three ways:

- **Index**: `stats[0].value` (0-based; an index out of range is error 3102 at render time).
- **Key**: `stats.Speed` or `stats["Speed"]`. See [List lookup by key](Expressions-List-Lookup).
- **Repeat**: draw a layer once per item with `"repeat": { "each": "stats", "item": "s" }`, or use `"count": "stats"` (the number of items). See [Repeat](Repeat).

In CSV files a list cell holds a JSON array, see [Card Data](Card-Data).

## Image params

An `image` value is a path inside the project (`assets/images/shiro.jpg`) or an `https://` URL. Use it in an image layer's `src`:

```json
{ "id": "art", "type": "image", "src": "{art}", "box": { "x": 0, "y": 0, "w": 400, "h": "auto" } }
```

## In the editor

The editor builds its card form from the params: a color picker for `color`, a dropdown for `enum`, a file picker for `image`, a table for `list`. The order of `params` in the file is the order of the form, within each group. See [Builder: Params](Builder-Params) and [Builder: Card data](Builder-Card-Data).
