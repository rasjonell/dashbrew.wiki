Bindings let a component declare a shell action that runs when a key is pressed while that component is focused. The same actions are also reachable from a global, fuzzy-filtered palette opened with `Ctrl+K`.

## Quick shape

```jsonc
{
  "type": "component",
  "component": {
    "id": "logs",
    "type": "text",
    "title": "📜 Logs",
    "data": { "source": "script", "command": "tail -n 50 ./app.log", "refresh_interval": 5 },
    "bindings": [
      {
        "key": "f",
        "label": "Show last 500 lines",
        "action": {
          "type": "replace_pane",
          "command": "tail -n 500 ./app.log",
          "output_as": "text"
        }
      },
      {
        "key": "c",
        "label": "Clear log file",
        "action": { "type": "fire_and_forget", "command": ": > ./app.log" }
      }
    ]
  }
}
```

Every binding has three required fields: `key`, `label`, and `action`. The label is what shows up in the global palette and in the help line at the bottom of the dashboard.

## Action types

|Type|What it does|
|-|-|
|`fire_and_forget`|Spawns the command in the background and discards its output. The pane is unchanged. Use this for things like opening a URL, sending a notification, or triggering an external script.|
|`replace_pane`|Spawns the command, captures stdout, and replaces the pane's content with it until you reset. While the action runs, a spinner overlay is drawn over the pane. Scheduled refresh is paused while the result is sticky.|

For `replace_pane`, two render modes are available:

|`output_as`|Behavior|
|-|-|
|`"text"` (default)|Stdout is shown verbatim in a scrollable viewport overlay. Use this when the output is free-form text like a log dump, file content, or a help screen.|
|`"inherit"`|Stdout is parsed by the component's existing data parser, exactly as if it were a fresh fetch. A chart action returns newline-separated numbers, a histogram returns `key: count` lines, a list returns one item per line, a table returns JSON, and so on. Not supported on `todo` because its data path is file-based.|

## Resetting a sticky pane

After a `replace_pane` action completes, the pane stays in the action's output until you reset. Two keys do that:

|Key|Effect|
|-|-|
|`R`|Clears the action state, re-fetches the pane's original data source, and resumes the scheduled refresh chain.|
|`Esc`|Clears the action state only. The next scheduled refresh tick will resume the original data normally.|

Both keys work whether you exit from sticky output or cancel during the loading spinner.

## Errors and timeouts

Every action has a `timeout_seconds` field (default `30`). The shell process is run under `context.WithTimeout`. If the command exits with a non-zero status, fails to spawn, or hits the timeout, dashbrew renders a centered red-bordered error modal showing the command, exit code, stderr, and error message. Dismiss with `Esc`.

Long-running stream commands like `tail -f` are not supported yet. Use snapshot commands like `tail -n 500 file.log` instead.

```jsonc
"action": {
  "type": "replace_pane",
  "command": "curl --max-time 5 https://flaky.example.com",
  "timeout_seconds": 10
}
```

## Reserved keys

These keys are claimed by the dashbrew runtime and may not be bound:

```
ctrl+c          quit
ctrl+k          open the action palette
shift+up,
shift+down,
shift+left,
shift+right     pane navigation
H, J, K, L      pane navigation (vim style, uppercase)
a, A            enter add-mode (todo only)
r, R            refresh the focused pane (or reset sticky action state)
esc             dismiss modals, exit add-mode, clear sticky action state
```

Each component type also claims a small set of internal keys that the component itself consumes. Bindings cannot shadow them. Validation runs at config load time and rejects the config with a clear error if it sees a conflict.

|Component type|Internal keys|
|-|-|
|`text`, `histogram`|`up`, `down`, `pgup`, `pgdown`, `home`, `end`|
|`list`|`up`, `down`, `/`, `enter`|
|`table`|`up`, `down`, `pgup`, `pgdown`, `home`, `end`|
|`todo`|` ` (space), `delete`, `d`, `D`, `enter`, `backspace`|
|`chart`|none|

So you can bind `space` on a chart, but not on a todo (where it toggles items). You can bind `enter` on a chart but not on a list (where it picks an item).

## The action palette

`Ctrl+K` opens a centered modal that lists every binding across every pane:

```
┌── Actions ──────────────────────────────────────────┐
│ /                                                   │
│   [📜 Logs] Show last 500 lines       key: f  type: replace_pane
│   [📜 Logs] Clear log file            key: c  type: fire_and_forget
│   [📈 Metrics] Snapshot 60 values     key: s  type: replace_pane
│   ...                                               │
└─────────────────────────────────────────────────────┘
```

The palette uses fuzzy matching on the component title, action label, and key. Type to filter, `↑↓` to move, `Enter` to run, `Esc` (or `Ctrl+K` again) to dismiss. When you run an action from the palette, dashbrew first focuses the action's source pane and then dispatches.

## What gets shown in the help line

Whenever the dashboard is in default mode and a pane is focused, that pane's bindings appear in the bottom help line after a `│` separator, in `key label · key label` format. The help line adapts to mode: it shows `Esc cancel · Backspace delete · Enter submit` while in todo add-mode, palette-specific hints while the palette is open, and reset hints while a `replace_pane` action is sticky.

## Worked examples

### Open the repo in a browser

```jsonc
{
  "key": "o",
  "label": "Open GitHub repo",
  "action": {
    "type": "fire_and_forget",
    "command": "open https://github.com/rasjonell/dashbrew 2>/dev/null || xdg-open https://github.com/rasjonell/dashbrew"
  }
}
```

The `||` fallback covers Linux as well, since `open` is macOS-specific.

### Snapshot a chart with fresh data

```jsonc
{
  "key": "s",
  "label": "Snapshot 60 samples",
  "action": {
    "type": "replace_pane",
    "command": "./scripts/latency.sh 60",
    "output_as": "inherit"
  }
}
```

`output_as: "inherit"` makes the chart re-render with the 60 new values, instead of showing the script output as text.

### Show service detail in place

```jsonc
{
  "key": "d",
  "label": "Show api detail",
  "action": {
    "type": "replace_pane",
    "command": "./scripts/service-detail.sh api",
    "output_as": "text"
  }
}
```

The action's stdout overlays the pane. Press `R` to refetch the original data and resume refresh, or `Esc` to just clear.

## See also

- [Keyboard and UI](Keyboard-and-UI) for the full global keymap and modal behavior
- [Components](Components) for the per-type internal keys
- [Themes](Themes) for styling the action overlay and error modal alongside the rest of the dashboard
