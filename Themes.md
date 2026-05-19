Dashbrew has a layered theming system. The dashboard picks a named theme, which seeds a role-based palette; the JSON config can override any role; an individual component can override any role just for itself. The legacy `style.border.*` fields keep working on top of all of this.

## Built-in themes

Seven themes ship with the binary:

|Name|Mood|Background|Accent|
|-|-|-|-|
|`default`|Neutral dark|terminal default|`#5fafff`|
|`dracula`|Purple-on-charcoal|`#282a36`|`#bd93f9`|
|`nord`|Cool slate|`#2e3440`|`#88c0d0`|
|`gruvbox-dark`|Warm retro|`#282828`|`#fabd2f`|
|`tokyo-night`|Indigo|`#1a1b26`|`#7aa2f7`|
|`catppuccin-mocha`|Pastel|`#1e1e2e`|`#cba6f7`|
|`solarized-light`|Light|`#fdf6e3`|`#268bd2`|

Pick one in the config:

```jsonc
{
  "style": {
    "theme": "dracula"
  }
}
```

Or override at runtime with the CLI flag:

```bash
dashbrew -c dashboard.json -t nord
```

List what is registered, including any custom themes you have dropped in:

```bash
dashbrew --list-themes
```

## Auto-detection

`"theme": "auto"` queries the terminal background via OSC 11 (handled by termenv) and picks `default` on dark terminals or `solarized-light` on light ones. Falls back to `default` if the terminal does not answer the query.

```jsonc
{ "style": { "theme": "auto" } }
```

The CLI flag form is `-t auto`.

## The palette

Every theme is just a `name` plus a palette of color roles. The palette is what components actually read from:

|Role|Used by|
|-|-|
|`background`|reserved for future use|
|`foreground`|default text color|
|`dim`|subtle text (scroll percent, chart axis labels, caption, action overlay loading text)|
|`accent`|the primary brand color: histogram bars, chart line, table header, table selected row, todo done checkmark, focused-pane title|
|`success`|green-coded text (e.g. todo done checkmark)|
|`warning`|yellow-coded text|
|`error`|red-coded text|
|`border`|default border color of every pane|
|`borderFocused`|border color when a pane is focused, plus the focused-pane title cell's outward-facing edges|

You can override any subset on top of the active theme:

```jsonc
{
  "style": {
    "theme": "dracula",
    "palette": {
      "accent": "#ff5555",
      "borderFocused": "#ff5555"
    }
  }
}
```

## Per-component overrides

Each component can carry its own `style` block that overrides palette roles and the border type just for that pane:

```jsonc
{
  "type": "component",
  "component": {
    "id": "alerts",
    "type": "text",
    "title": "🚨 Alerts",
    "data": { "source": "script", "command": "echo 'all systems nominal'" },
    "style": {
      "borderType": "rounded",
      "palette": {
        "border": "#ff5555",
        "borderFocused": "#ff79c6",
        "accent": "#ff5555"
      }
    }
  }
}
```

Component-level palette values are layered on top of the dashboard-wide palette. Anything you do not specify falls through to the dashboard, then to the theme, then to the built-in default.

## Custom theme files

Dashbrew also scans these directories at startup and registers any `*.json` files it finds:

1. `$DASHBREW_THEMES_DIR` (if set)
2. `$XDG_CONFIG_HOME/dashbrew/themes` (or `~/.config/dashbrew/themes` if `XDG_CONFIG_HOME` is unset)

A custom theme file has the same shape as the embedded ones:

```jsonc
// ~/.config/dashbrew/themes/sunrise.json
{
  "name": "sunrise",
  "palette": {
    "background":    "#fff5e6",
    "foreground":    "#3a2a1f",
    "dim":           "#a08570",
    "accent":        "#ff7733",
    "success":       "#7aa83b",
    "warning":       "#e3a724",
    "error":         "#c0392b",
    "border":        "#d2b896",
    "borderFocused": "#ff7733"
  }
}
```

After that file exists:

```bash
dashbrew --list-themes
# default
# dracula
# ...
# sunrise

dashbrew -c dashboard.json -t sunrise
```

A custom theme with the same name as an embedded one overrides the embedded one.

## Resolution precedence

When dashbrew computes the palette every component will actually see, the precedence is:

1. The built-in `default` theme (always populated first)
2. The named theme from `style.theme` (if any)
3. The explicit `style.palette` overrides on the dashboard root
4. The legacy `style.border.color` / `style.border.focusedColor` fields, mapped to `border` / `borderFocused`
5. Per-component `style.palette` and `style.borderType` from the component itself

Anything left unset at the end uses the built-in default.

## See also

- [Styling Options](Styling-Options) for the legacy `style.border` and `style.global` blocks, plus borderType reference and `focusMode`
- [Layout System](Layout-System) for `style.layout.gap`
- [Components](Components) for per-type style overrides like histogram `barStyle`
