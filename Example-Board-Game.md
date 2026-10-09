# Example: Board Game

`examples/board-game` is a printable party board game: 40 tiles in a ring from START to FINISH, special tiles, a title and rules panel with a tile guide, dice and pawns. The design is the board, and every card in the card file is a different board with its own tiles and color theme.

```sh
yoshida check examples/board-game
yoshida render examples/board-game --out out --date 2026-10-09
# wrote out/boards/road-trip.png (2340 x 1654)
# wrote out/boards/moon-base.png (2340 x 1654)
# wrote out/boards/beach-party.png (2340 x 1654)
```

![The road-trip board](images/board-game-road-trip.png)

## Files

```text
board-game/
  designs/board.design.json
  cards/boards.cards.json     (set "boards": road-trip, moon-base, beach-party)
  assets/fonts/Bebas-Regular.ttf
```

There is no `yoshida.json`: the JSON card file names its design, and the set is named after the file (`boards`). See [Command Line](Command-Line#where-the-files-go).

## How it is built

- **Canvas**: 2340 x 1654 px, which is A4 landscape at 200 dpi. yoshida has no page size or dpi setting, so the size was chosen by hand and written in the design's `note`. Print the PNG at 100 % scale.
- **Tiles** come from a [list param](Params#lists) `tiles` with the item fields `kind` (text), `text` (text) and `n` (integer). The list runs clockwise from the top-left corner; the first item is START, the last FINISH. `n` is the number of steps for `back` and `forward` and the target tile for `shortcut`.
- **The ring** is one [`repeat`](Repeat) over `tiles` per tile layer. The grid position is computed from the index with nested ternaries, for example `"x": "65 + (i <= 12 ? i : (i <= 20 ? 12 : (i <= 32 ? 32 - i : 0))) * 170 + 6"` (13 x 9 tiles of 170 px).
- **A hidden base layer**: `tile_base` has `"visible": false` and holds the box, radius and `repeat`. `tile_shadow` and `tile_bg` [extend](Extends#a-hidden-base-layer) it and set `visible` back to `true`.
- **Tile kinds**: the background color is a chain of ternaries over `t.kind` and the `c_*` color params. Each icon is its own repeated polygon layer with `"visible": "t.kind == 'skip'"` and so on, so only one icon per tile is drawn.
- **Text** shrinks to fit the tile (`wrap`, `max_width`, `max_height`, `min_size`), see [Layer: text](Layer-Text#auto-shrink).
- **Themes**: the `c_*` color params (paper, ink, frame, panel, text, accent, and one per tile kind) are grouped as "Theme colors", so a card is a theme.
- **Rules** are a `text` param whose default contains JSON newlines (`"1. ...\n2. ..."`), which become line breaks. See [line breaks in values](Expressions-Templates#line-breaks-in-values).
- **The tile guide** repeats over a second list param, `legend`.

## Limits it runs into

- **Layer budget.** Every tile draws 4 to 6 visible layers (shadow, background, number, text, plus an icon and the `n` badge on special tiles), about 250 per card in total. The limit is 500 visible layers per card and is checked at render time, not by `check`; see [Repeat](Repeat#the-layer-limit). A board with many more tiles, or another decoration per tile, does not fit.
- **Repeated formulas.** A group cannot `repeat` and has no local coordinates, and there are no named constants, so every tile layer repeats the position formula, and each polygon point repeats it again. The design is long (736 lines after `yoshida fmt`) and easier to generate with a script than to edit by hand.
- **No links between tiles.** A repeated layer cannot be referenced (error 3005), so a shortcut cannot draw an arrow to its target tile; the tile shows the target number instead.
- **`kind` is free text.** List items cannot have `enum` fields, so a typo in `kind` silently draws a plain tile.
- **Whole lists per card.** A card's `tiles` replaces the default list completely, so every card lists all 40 tiles.
- **Text sizes differ.** Every tile's text shrinks on its own, so a one-line label can be larger than the two-line label next to it.
- **Icons are polygons.** Bebas has no arrow or star glyphs and there is no symbol font, dashed line or arc, so the icons are drawn as polygons.

These are listed in [Known Gaps](Known-Gaps).
