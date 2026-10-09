# Layer: text

Text with word wrapping, alignment, line limits and auto-shrink.

```json
{
  "id": "title",
  "type": "text",
  "text": "{upper(title)}",
  "at": { "x": "50%", "y": "@art.bounds.bottom + 90" },
  "anchor": "baseline",
  "align": "center",
  "size": 72,
  "color": "accent",
  "max_width": "80%",
  "min_size": 36
}
```

Plus the [fields every layer has](Layers).

| Field | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `text` | text ([template](Expressions-Templates)) | required | Content. A newline forces a line break, also when it comes from a param value (see [line breaks in values](Expressions-Templates#line-breaks-in-values)) |
| `at` | `{ x, y }`, number | required | The anchor point |
| `font` | ident | `default` | Key of the design's [`fonts`](Designs#fonts) (error 4004 if missing) |
| `size` | number | `16` | Font size in pixels (em height) |
| `color` | color | `#000000FF` | |
| `align` | enum | `left` | `left`, `center`, `right`, `justify` |
| `wrap` | number | none | Wrap width in pixels. Greedy word wrap on spaces. `%` is of the canvas width |
| `line_spacing` | number | `4` | Extra pixels between lines |
| `max_lines` | number | none | Lines beyond it are dropped and the last line ends in `…` (warning 3201) |
| `max_width` | number (x axis) | none | Auto-shrink: the text block may be at most this wide |
| `max_height` | number (y axis) | none | Auto-shrink: the text block may be at most this tall |
| `min_size` | number | `8` (or `size` if smaller) | Auto-shrink never goes below this size |

## Anchor and block size

The anchor refers to the bounding box of the **whole text block** (all lines). `baseline-left`, `baseline` and `baseline-right` use the first line's baseline.

- With `wrap`, the block is `wrap` pixels wide and alignment happens inside it.
- Without `wrap`, the block is as wide as the longest line.
- A line is as tall as the font's ascent minus its descent; `line_spacing` is added between lines.

## Alignment

`left`, `center` and `right` align lines inside the block. `justify` stretches every line but the last to the wrap width, so it needs `wrap`.

## Wrapping

`wrap` wraps greedily at spaces. A `\n` in the text always breaks the line. Without `wrap` only `\n` breaks lines.

## Auto-shrink

With `max_width` or `max_height`, the size shrinks from `size` in steps of 0.5 px (a binary search) until the text block fits, but not below `min_size`. Wrapping is redone at every size. If the text still does not fit at `min_size`, it is drawn at `min_size` and warning 3203 is reported. `@layer.size` gives the size that was actually used.

Use it for titles that must stay on one line: `"max_width": "80%"` with a `min_size` you can live with.

The size is found for each text on its own. In a [repeated](Repeat) text layer every iteration shrinks separately, so a long label next to a short one ends up smaller, and a label that wraps to two lines with `max_height` may shrink while a one-line label keeps `size`. There is no option to give all iterations the same (smallest) size; if they must match, pick a `size` that fits the longest text.

There is no text outline or text stroke.

## Truncation with `max_lines`

Text that needs more lines than `max_lines` is cut after that many lines and the last line ends in `…`. Warning 3201 tells you which card was cut, so nobody misses it.

## Fonts

`font` names an entry in the design's `fonts`. See [Designs](Designs#fonts). If the font lacks glyphs for some characters, they are drawn as boxes and warning 4003 is reported.

## Text in templates

The `text` value is a [template](Expressions-Templates): literal text with `{expression}` holes.

```json
"text": "Level {level} {foil ? '(foil)' : ''}"
"text": "{ing.amount} {ing.unit} {ing.name}"
```

Use `{{` and `}}` for literal braces.

## Reading values

`@title.at.x`, `@title.at.y`, `@title.text`, `@title.size`, `@title.color`, `@title.line_spacing`, `@title.wrap`, `@title.max_lines` and the bounds (`@title.bounds.*`, which include the effect of wrapping and auto-shrink). See [Names and references](Expressions-Names-and-References).

![A text layer selected in the editor](images/builder-v03-light-text.png)
