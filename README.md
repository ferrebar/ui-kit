# Ferrebar UI Kit

[ferrebar/ui-kit](https://pkg.ferron-lang.dev/@ferrebar/ui-kit) · `anvil add ferrebar/ui-kit`

Build a themed interface on a typed `ui.view.View[M]`. The application owns
the model, processes messages and decides when to rebuild. This package
depends on the `draw` and `ui` packages. It has no window,
renderer or font dependency.

## A controlled form

```fer
use ui.view.View
use ui_kit.{Kit, rgb}

pub type Msg = | Name(String) | Toggle | Save

fn rename(text: String) -> Msg {
  return Msg.Name(text)
}

pub fn settings(cx: mut View[Msg], name: String, alerts: Bool) -> Unit {
  let kit = Kit.new(false, rgb(0x3477db))
  cx.column("profile", kit.text().surface(kit.panel).pad(16).gap(10))
  kit.label(mut cx, "Profile")
  kit.input(mut cx, "name", "Profile name", name, 32, rename)
  kit.toggle(mut cx, "notify", "Notifications", alerts, Msg.Toggle)
  kit.primary(mut cx, "save", "Save", Msg.Save)
  cx.end()
}
```

Apply `Msg.Name` to the name, invert the boolean on `Msg.Toggle` and handle
`Msg.Save` in your application. Keep sibling keys unique and stable across
edits, filtering and reorder. See [the headless tests](src/tests.fer) for
complete input routing examples.

## Controls

| Group | Methods | Model |
| --- | --- | --- |
| Text and actions | `label`, `button`, `primary`, `input` | A message or a function mapping edited text to a message. Input limits count graphemes. |
| Values | `toggle`, `checkbox`, `slider`, `range` | Pass the current boolean or a normalized float. The thin `range` also takes available width and height. |
| Navigation | `tabs`, `sidebar`, `tree` | Supply an active key and `Item[M]` values. Trees take `Branch[M]` rows in preorder. A collapsed row hides deeper descendants. |
| Choices | `select`, `combo` | Pass the selected key and open state to `select`. The searchable `combo` takes a controlled query and shows matching items inline. |
| Overlays | `menu`, `context_menu`, `dialog`, `tooltip`, `toast` | The caller controls visibility and lifetime. Handle both selection and dismissal messages. |
| Data and media | `indicator`, `progress`, `graph`, `image`, `shader` | Use unit values for bars and samples. Supply texture and material IDs registered with the renderer. |

Create options with `Item[Msg].new("key", "Label", message)`. Use
`.inactive()` for a disabled option. Render popups in a viewport-sized
parent with room for the modal. Menu positions use logical units.
`context_menu` clamps to the supplied screen dimensions. Escape and a
press on the backdrop send the dismissal message. The host decides when
to open a context menu or show a tooltip.

## Styling and icons

Start with `Kit.light()`, `Kit.night()` or `Kit.new(dark, accent)`. Colors
are linear floats. `rgb` converts sRGB hex values and `alpha` sets opacity.
Customize the public palette, `size` and `radius`. The style builders
`text`, `quiet`, `action`, `input_style` and `slider_style` can be used
directly on custom widgets. Call `kit.animate(style)` to transition
background, scale, vertical offset and radius. Set `kit.motion = false`
before building to skip the kit's transitions and exit fades.

For icons, upload `ui_kit.icons.atlas()` once per renderer as texture **4**.
The atlas contains 52 original antialiased symbols drawn in Ferron. Call
`icon(mut cx, "sun", Icon.Sun, 16, kit.ink)` in a view or
`paint(mut scene, rect, Icon.Sun, kit.ink)` directly. The implementation
uses tinted glyph masks. Reserve texture 4 when mapping font pages.

## Verify

Use Ferron and Anvil 0.11.0-alpha.5. Tests run without a display.

```sh
anvil fmt --check
anvil check --locked
anvil test --locked
```

## Floating window and tab chrome

`ui_kit.frames.Chrome` draws a clipped, rounded frame, title, optional tabs
and tool glyphs. Its coordinates are relative to a parent stack. The model
chooses movement, resize and docking policies independently.

```fer
use ui_kit.frames.Chrome

let r = w.fitted(board)
var frame = Chrome.new(w.title, r.x, r.y, r.w, r.h)
frame.header = w.header
frame.folded = w.folded
frame.custom = w.custom
frame.open(mut cx, w.key, kit, Msg.Blank)
if frame.has_body() {
  cx.column("body", frame.content())
  kit.label(mut cx, "Inventory")
  cx.end()
}
cx.end()
```

Handle `Msg.Blank` as a no-op. The listener prevents clicks from falling
through empty window space. Set `frame.custom` to draw your own header
inside the open stack. For a tab strip, pass a list of `Tab.new(title,
symbol, minimum_width, selected)`, a logical `tab_width` and tool icons.
`Chrome` does not handle the pointer. Studio demonstrates how to bind
[header gestures](https://github.com/ferrebar/studio/blob/main/src/model.fer) and
[render the same geometry](https://github.com/ferrebar/studio/blob/main/src/chrome.fer) using ui_dock.
