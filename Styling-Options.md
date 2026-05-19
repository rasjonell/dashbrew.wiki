Dashbrew styling is layered. A named theme seeds a role-based palette; the config can override any role at the dashboard root; an individual component can override any role just for itself. The legacy `style.border.*` fields still work on top of all of this.

Most of the surface area lives on the [Themes](Themes) page. This page covers the rest: border types, the legacy `style.border` and `style.global` blocks, layout knobs, focus dimming, and how everything composes.

## The `style` block

The dashboard-wide `style` block is the root of styling. All fields are optional.

```jsonc
{
  "style": {
    "theme":     "dracula",         // see Themes
    "palette":   { /* role overrides, see Themes */ },
    "border":    { /* see below */ },
    "global":    { /* legacy, see below */ },
    "layout":    { "gap": 1 },       // see Layout System
    "focusMode": "highlight"         // see below
  }
}
```

## Border block (legacy + still supported)

```jsonc
"border": {
  "type":         "thicc",
  "color":        "#888888",
  "focusedColor": "#bd93f9"
}
```

|Field|Description|Default|
|-|-|-|
|`type`|Border style. See the table below.|`"thicc"`|
|`color`|Default border color. Mirrors `palette.border`; whichever is set last wins.|active theme's `border`|
|`focusedColor`|Border color when a pane is focused. Mirrors `palette.borderFocused`.|active theme's `borderFocused`|

### Available border types

|Type|Description|
|-|-|
|`thicc`|Bold, thick lines (`━`, `┃`)|
|`rounded`|Soft rounded corners|
|`double`|Double-lined borders|
|`normal`|Standard single-line|
|`hidden`|No visible borders|
|`ascii`|Plain ASCII characters|
|`block`|Solid block elements|
|`md`|Markdown-style borders|

If you set both `style.border.color` and `style.palette.border`, the legacy `style.border.color` value wins.

## Global text colors (legacy)

```jsonc
"global": {
  "textColor":        "#cccccc",
  "highlightedColor": "#bd93f9"
}
```

|Property|Description|Default|
|-|-|-|
|`textColor`|Default text foreground|terminal default|
|`highlightedColor`|Highlight (e.g. selected items)|theme's `accent`|

These predate the role-based palette. For new configs prefer setting `palette.foreground` and `palette.accent` directly. See [Themes](Themes).

## `focusMode`

Off by default. Set to `"highlight"` to render every non-focused pane with the `Faint` attribute applied to its entire output. The focused pane stays bright, so the dashboard reads at a glance.

```jsonc
{ "style": { "focusMode": "highlight" } }
```

## Layout styling

`style.layout.gap` adds whitespace cells between adjacent panes inside row or column containers. Defaults to `0`.

```jsonc
{ "style": { "layout": { "gap": 1 } } }
```

The bounding boxes used for click-to-focus and arrow navigation honor the gap too, so the gap regions are not clickable. See [Layout System](Layout-System#layout-styling).

## Color format

Every color field is a 7-character hex literal: `#rrggbb`. Three-digit shorthand and named colors are not parsed.

## Per-component style

Each component has its own optional `style` block that overrides the dashboard-wide one for that pane only:

```jsonc
{
  "type": "component",
  "component": {
    "id": "alerts",
    "type": "text",
    "title": "Alerts",
    "data": { "source": "script", "command": "echo ok" },
    "style": {
      "borderType": "rounded",
      "palette": {
        "border":        "#ff5555",
        "borderFocused": "#ff79c6",
        "accent":        "#ff5555"
      }
    }
  }
}
```

Some component types accept extra `style` fields. Today this is only the histogram, which has `barStyle` (one of `"single"`, `"alternate"`, `"gradient"`, `"map"`) and `barColors` (a per-bin hex map). See [Components](Components#histogram-component).

## Resolution precedence

When dashbrew computes the palette every component will see, it merges in this order, later wins:

1. The built-in `default` theme palette
2. The named theme from `style.theme` (or the auto-detected theme if `style.theme: "auto"`)
3. The explicit `style.palette` overrides on the dashboard root
4. The legacy `style.border.color` / `style.border.focusedColor` fields, mapped to `border` / `borderFocused`
5. Per-component `style.palette` and `style.borderType` from the component itself

So a component-local color always beats a dashboard-wide override, which always beats the named theme.

## See also

- [Themes](Themes) for the named theme presets, the palette role list, custom theme files, and the `-t / --theme` CLI flag
- [Layout System](Layout-System) for `style.layout.gap` and the flex sizing rules
- [Components](Components) for per-component `style` blocks and the histogram's `barStyle` extra
- [Actions and Bindings](Actions-and-Bindings) for the action overlay's colors (it reads the same palette)
