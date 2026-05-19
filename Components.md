Components are the building blocks of your dashboard. Each component renders one kind of visualization and pulls its data from a script, an HTTP API, or a file.

## Component overview

|Type|Description|Focusable|Add-mode|Bindings|
|-|-|-|-|-|
|`text`|Scrollable text content|✓|✗|✓|
|`list`|Filterable, navigable list|✓|✗|✓|
|`todo`|Interactive task list backed by a file|✓|✓|✓|
|`chart`|Line chart for numeric series|✓|✗|✓|
|`table`|Tabular data with columns|✓|✗|✓|
|`histogram`|Horizontal bar chart for distributions|✓|✗|✓|

## Common properties

Every component sits inside a `{"type": "component", "component": {...}}` wrapper inside a container. The inner object accepts these fields:

```jsonc
{
  "type": "component",
  "flex": 1,
  "component": {
    "type": "TYPE_NAME",            // required: text | list | todo | chart | table | histogram
    "title": "Component Title",      // optional: rendered in the title cell
    "icon": "📊",                    // optional: prepended to the title with a space
    "titleAlign": "left",            // optional: "left" (default) | "center" | "right"
    "id": "unique-id",               // optional: stable identifier (auto-generated otherwise)
    "data": { /* per-type data source */ },
    "bindings": [ /* see Actions and Bindings */ ],
    "style": { /* per-component style overrides, see below */ }
  }
}
```

### `titleAlign` and the title cell

The title cell's borders adapt to where the title is anchored:

|`titleAlign`|Border edges drawn|
|-|-|
|`"left"` (default)|right + bottom (anchored to the left edge)|
|`"center"`|left + right + bottom (free-floating)|
|`"right"`|left + bottom (anchored to the right edge)|

### `icon`

Any literal glyph. Prepended to the title text with a space. Use emoji, geometric Unicode, Nerd-Font glyphs, whatever your terminal renders.

```jsonc
{ "icon": "📈", "title": "Load" }            // → 📈 Load
{ "icon": "⚡", "title": "System" }          // → ⚡ System
{ "icon": "▦", "title": "Distribution" }    // → ▦ Distribution
```

### `id`

Optional. If omitted, dashbrew derives a stable id from the component's pointer. Always set it explicitly if you reference the pane from anywhere else (your own scripts, future cross-pane features).

### Focused-pane title accent

When a pane has focus, its title text is rendered bold and in the active `borderFocused` color, and the right + bottom (or left + bottom, for right-aligned) edges of the title cell repaint in the same color. This works out of the box from the active theme; no per-component config required.

## Data sources

`data.source` selects the data backend:

|`source`|How data is fetched|Other `data` fields|
|-|-|-|
|`"script"`|Run a shell command via `sh -c`, capture combined output|`command`, `refresh_interval`, optional `caption`|
|`"api"`|HTTP GET; optional JSONPath extraction|`url`, `json_path`, `refresh_interval`, optional `caption`|
|file path|For `todo` only: read the file directly|`source` itself is the file path|

```jsonc
"data": {
  "source": "script",
  "command": "uptime",
  "refresh_interval": 5
}

"data": {
  "source": "api",
  "url": "https://api.example.com/data",
  "json_path": "$.data.items",
  "refresh_interval": 30,
  "caption": "Items from /data"
}

"data": {
  "source": "./tasks.txt"
}
```

`refresh_interval` is in seconds. Omit it for a one-shot fetch. While a `replace_pane` action is sticky on a pane, scheduled refreshes are paused for that pane.

## Per-component `style`

Each component can override theme roles and the border type just for itself:

```jsonc
"style": {
  "borderType": "rounded",
  "palette": {
    "border":        "#ff5555",
    "borderFocused": "#ff79c6",
    "accent":        "#ff5555"
  }
}
```

`palette` accepts any of the role fields (`background`, `foreground`, `dim`, `accent`, `success`, `warning`, `error`, `border`, `borderFocused`). Anything you leave unset falls through to the dashboard's palette, then to the active theme, then to the built-in default. See [Themes](Themes) for the full role list.

Some component types accept extra `style` fields. They are noted in each section below.

## Text component

Scrollable text content. Renders the raw output as-is. Wraps to the pane width.

**Data format.** Any text. Newlines are preserved.

**Internal keys.** `up`, `down`, `pgup`, `pgdown`, `home`, `end`, mouse wheel.

**Example.**

```jsonc
{
  "type": "component",
  "component": {
    "type": "text",
    "title": "🌦️ Weather",
    "data": {
      "source": "api",
      "url": "https://wttr.in/Yerevan?format=4",
      "refresh_interval": 300
    }
  }
}
```

## List component

Scrollable, fuzzy-filterable list backed by bubbles/list.

**Data format.**

- Plain text: each non-empty line becomes an item.
- JSON array: each array element becomes an item (stringified).

**Internal keys.** `up`, `down`, `/`, `enter`. Filter mode keeps `Esc` for cancelling the filter.

**Example.**

```jsonc
{
  "type": "component",
  "component": {
    "type": "list",
    "title": "🔧 Top processes",
    "data": {
      "source": "script",
      "command": "ps -A -o pcpu=,comm= | sort -rnk1 | head -10",
      "refresh_interval": 3
    }
  }
}
```

## Todo component

Interactive task list backed by a text file.

**Data format.** A plain-text file with one task per line. Lines starting with `-` are open; lines starting with `+` are done. Everything else is ignored.

```
- finish work
+ laundry
+ dishes
```

**Rendering.** Open items show as `[ ] title`. Done items show as `[✓] title` with the checkmark in the active `success` color, and the title text rendered struck-through and faint.

**Internal keys.** `space` toggles, `delete` / `d` / `D` removes, `enter` and `backspace` are used inside add-mode.

**Add-mode.** Press `A` (or `a`) to open the centered "New ToDo:" prompt. Type to add, `Enter` submits, `Esc` cancels. See [Keyboard and UI](Keyboard-and-UI#the-todo-add-mode-prompt) for the full behavior.

**Bindings.** `output_as: "inherit"` is not supported on todo (the data path is file-based, not stdout-based) and is rejected at config load.

**Example.**

```jsonc
{
  "type": "component",
  "component": {
    "type": "todo",
    "title": "📋 My ToDo List",
    "data": { "source": "./todo.txt" }
  }
}
```

## Chart component

Line chart for numeric series. Backed by `guptarohit/asciigraph`.

**Data format.**

- JSON array of numbers: `[1, 5, 3, 8, 2]`
- Plain text with one number per line.

**Theming.** Series, axis, label, and caption colors are pulled from the active palette: the chart line uses `accent`, while axis/label/caption use `dim`. The closest ANSI-256 color is used for asciigraph compatibility.

**Special fields.**

|Field|Default|Description|
|-|-|-|
|`refresh_mode`|`"replace"`|`"append"` appends each fetch's output to the existing series instead of replacing it. Use for live trends.|
|`caption`|none|Text rendered below the plot|

**Internal keys.** None. Chart is fully available for bindings.

**Examples.**

Append-mode load average:

```jsonc
{
  "type": "component",
  "component": {
    "type": "chart",
    "title": "📈 Load",
    "data": {
      "source": "script",
      "command": "uptime | grep -oE '[0-9]+\\.[0-9]+' | head -1",
      "refresh_interval": 2,
      "refresh_mode": "append",
      "caption": "1-minute load average · live append"
    }
  }
}
```

Replace-mode metrics from an API:

```jsonc
{
  "type": "component",
  "component": {
    "type": "chart",
    "title": "Response times",
    "data": {
      "source": "api",
      "url": "https://example.com/metrics/response_times",
      "json_path": "$.data.values",
      "refresh_interval": 30
    }
  }
}
```

## Table component

Tabular data with typed columns.

**Data format.** JSON only.

- Array of objects: each object is a row, columns map to fields by `field` name.
- Array of arrays: each inner array is a row, columns map positionally.

**Column configuration.** Each entry of `data.columns` accepts:

|Field|Required|Description|
|-|-|-|
|`label`|yes|Column header text|
|`field`|for object rows|JSON key to read from each row object|
|`flex`|optional|Relative column width within the pane (default 1)|

**Theming.** The header row is rendered bold + in `accent`. The selected row is rendered bold + in `accent`. Other cells use the terminal default foreground.

**Internal keys.** `up`, `down`, `pgup`, `pgdown`, `home`, `end`.

**Example.**

```jsonc
{
  "type": "component",
  "component": {
    "type": "table",
    "title": "📋 Posts",
    "data": {
      "source": "api",
      "url": "https://jsonplaceholder.typicode.com/todos",
      "columns": [
        { "flex": 1, "label": "User",  "field": "userId"    },
        { "flex": 5, "label": "Title", "field": "title"     },
        { "flex": 2, "label": "Done",  "field": "completed" }
      ]
    }
  }
}
```

## Histogram component

Horizontal bar chart for distributions.

**Data format.**

- JSON object: keys are labels, values are counts. `{"apple": 3, "banana": 5}`.
- Plain text with `label: count` pairs, one per line.
- Plain text with one label per line (the component will count occurrences).

**Special `style` fields.** Histogram is the only component with extra style options today:

|Field|Default|Description|
|-|-|-|
|`barStyle`|`"single"`|Bar coloring mode (see below)|
|`barColors`|none|`{ "binKey": "#hex", ... }` used by `barStyle: "map"`|

`barStyle` modes:

|Mode|Effect|
|-|-|
|`"single"`|Every bar is rendered in the active `accent` color|
|`"alternate"`|Bars alternate between `accent` and `dim`|
|`"gradient"`|Each bar is LAB-blended from `dim` (low values) to `accent` (high values) based on `value / maxValue`|
|`"map"`|Each bar uses the color from `style.barColors[<bin label>]`, falling back to `accent`|

**Internal keys.** Same as text component: `up`, `down`, `pgup`, `pgdown`, `home`, `end`.

**Examples.**

Gradient bars:

```jsonc
{
  "type": "component",
  "component": {
    "type": "histogram",
    "title": "📊 Fruit basket",
    "data": {
      "source": "script",
      "command": "./histogram_data.sh",
      "refresh_interval": 30
    },
    "style": { "barStyle": "gradient" }
  }
}
```

Per-bin custom colors:

```jsonc
{
  "type": "component",
  "component": {
    "type": "histogram",
    "title": "Team workload",
    "data": {
      "source": "script",
      "command": "echo 'alice: 7\\nbob: 4\\ncarol: 9'"
    },
    "style": {
      "barStyle": "map",
      "barColors": {
        "alice": "#bd93f9",
        "bob":   "#8be9fd",
        "carol": "#50fa7b"
      }
    }
  }
}
```

## See also

- [Actions and Bindings](Actions-and-Bindings) for declaring keyboard bindings on any component
- [Themes](Themes) for the role-based palette and per-component overrides
- [Layout System](Layout-System) for arranging components into containers
- [Keyboard and UI](Keyboard-and-UI) for the full set of internal keys and modes
