# Extends

`"extends": "other_id"` starts from another layer's fields and applies this layer's own fields on top. It is how you avoid copy-pasting a layer that differs in a few values.

```json
{ "id": "label", "type": "text", "at": { "x": 40, "y": 100 }, "size": 28, "color": "#333333", "text": "Speed" },
{ "id": "label2", "type": "text", "extends": "label", "at": { "y": 146 }, "text": "Power" }
```

`label2` is drawn at `x: 40, y: 146` with the same size and color.

## Merging rules

- Objects (`box`, `at`, `stroke`, `repeat`) merge **key by key**: giving only `at.y` keeps the base layer's `at.x`.
- Everything else is **replaced**: giving `effects` replaces the whole effects list.
- `id`, `extends` and `note` are never inherited.
- Both layers must have the same `type`. A mismatch (including a group, or a divider as the base) is error 1112.
- Chains are allowed (`c` extends `b` extends `a`). A cycle is error 3004.
- An unknown base id is error 3002 with a "did you mean" hint.
- A group cannot use `extends` (error 1101), but the layers inside a group can.

## In the editor

Fields a layer inherits through `extends` are marked with an arrow (↳) in the inspector. Editing one adds an override to this layer. Renaming the base layer updates every `extends` that points to it. See [Builder: Inspector](Builder-Inspector).
