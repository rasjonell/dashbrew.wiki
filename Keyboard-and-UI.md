This page documents every key dashbrew handles, plus the modal UI overlays (palette, error modal, help line, sticky action overlay, todo add-mode prompt).

## Global keymap

These keys are handled by the dashboard runtime regardless of which pane is focused.

|Key|Effect|
|-|-|
|`Ctrl+C`|Quit dashbrew|
|`Ctrl+K`|Toggle the action palette|
|`Shift+↑` / `K`|Move focus to the nearest pane above|
|`Shift+↓` / `J`|Move focus to the nearest pane below|
|`Shift+←` / `H`|Move focus to the nearest pane on the left|
|`Shift+→` / `L`|Move focus to the nearest pane on the right|
|`R`|Refresh the focused pane (or reset its sticky action state, if any)|
|`A`|Enter add-mode on the focused pane (only `todo` supports add-mode)|
|`Esc`|Dismiss the topmost modal (error, palette filter, add-mode, sticky action)|
|Mouse click|Focus the pane under the cursor|
|Mouse wheel|Scroll within the focused pane|

The `H/J/K/L` shortcuts are the uppercase letters (`Shift+H` etc.), so they do not collide with the lowercase scroll-by-line shortcuts that some bubbles components use internally.

## The action palette

Open with `Ctrl+K`. Lists every binding from every pane in the dashboard, fuzzy-filterable.

|Key|Effect|
|-|-|
|`↑` / `↓`|Move the selection|
|`/`|Enter filter mode and start typing|
|`Enter`|Run the selected action (focus its source pane first)|
|`Enter` while filtering|Apply the filter (press Enter again to run)|
|`Esc`|Close the palette (restore previous focus); when filtering, clear the filter first|
|`Ctrl+K`|Toggle closed|

See [Actions and Bindings](Actions-and-Bindings) for what gets listed and how to declare bindings.

## The bottom help line

A single-row, mode-aware help line is always rendered at the bottom of the terminal. It shows the keys the runtime currently listens for, with keys rendered in normal weight and labels in faint.

|Mode|What the help line shows|
|-|-|
|Default (no modal, no action state)|`^C quit`, `Shift+arrows nav`, `Ctrl+K palette`, plus `R refresh` / `A add` on panes that support them, plus the focused pane's bindings after a `│` separator|
|Add-mode (todo)|`Esc cancel`, `Backspace delete`, `Enter submit`|
|Action loading (replace_pane in flight)|`^C quit`, `Esc cancel`, `R cancel + refetch`|
|Action active (replace_pane sticky)|`^C quit`, `↑↓ scroll`, `Esc clear`, `R refetch`|
|Palette open|`↑↓ nav`, `/ filter`, `Enter run`, `Ctrl+K close`|
|Error modal open|`Esc dismiss`|

A subtle horizontal rule sits above the help line to separate it from the dashboard area.

## The error modal

Any failed `replace_pane` action surfaces a centered red-bordered modal:

```
┌──────────────────────────────────────────────────┐
│ Action failed: Show last 500 lines               │
│                                                  │
│ Command: tail -n 500 /missing/path.log           │
│ Exit:    1                                       │
│ Error:   exit status 1                           │
│                                                  │
│ stderr:                                          │
│ tail: cannot open '/missing/path.log' for ...    │
│                                                  │
│ [Esc] dismiss                                    │
└──────────────────────────────────────────────────┘
```

Dismiss with `Esc`. All other keys are swallowed while the modal is open.

## The action overlay

While a `replace_pane` action runs, the focused pane's content is replaced with a spinner and "Running: <label>" centered. When the action completes, the spinner is replaced with the captured stdout in a scrollable viewport (for `output_as: "text"`) or with the parsed content rendered through the component's normal view (for `output_as: "inherit"`).

A faint footer line at the bottom of the action overlay shows the action label, the scroll percentage, and `R` / `Esc` reset hints.

While in the overlay:

|Key|Effect|
|-|-|
|`↑` / `↓` / `PgUp` / `PgDown` / `Home` / `End`|Scroll the action output (text mode)|
|Mouse wheel|Scroll the action output (text mode)|
|`R`|Reset the action state, refetch the original data, resume the schedule|
|`Esc`|Reset the action state only (next scheduled tick refreshes normally)|
|`Shift+arrows` / `HJKL`|Navigate to another pane (the overlay stays sticky on this pane)|

While loading (spinner showing), `R` and `Esc` cancel the in-flight wait: a result that arrives after a reset is silently dropped using a per-action pendingID stored on the component.

## The todo add-mode prompt

Pressing `A` on a focused todo pane opens a single-line add-mode prompt centered in the pane:

```
┌─────────────────────────────────┐
│ New ToDo: buy groceries_        │
└─────────────────────────────────┘
```

|Key|Effect|
|-|-|
|Any printable rune|Append to the input|
|`Space`|Insert a space|
|`Backspace`|Delete the last character|
|`Enter`|Submit (creates a new item, exits add-mode)|
|`Esc`|Cancel (exits add-mode without adding)|

Add-mode keys are intercepted before the global keymap, so `Ctrl+C` still quits but everything else feeds the prompt until you exit.

## Component-internal keys

Some component types consume their own keys for navigation or filtering. These are NOT global; they fire only when their host pane is focused and only after the global handlers above have had a chance.

|Component|Keys|What they do|
|-|-|-|
|`text`, `histogram`|`up`, `down`, `pgup`, `pgdown`, `home`, `end`|Scroll the pane's viewport|
|`list`|`up`, `down`, `/`, `enter`|Navigate, filter, select|
|`table`|`up`, `down`, `pgup`, `pgdown`, `home`, `end`|Move the row cursor|
|`todo`|`space`, `delete`, `d`, `D`, `enter`, `backspace`|Toggle done / delete item / submit add-mode entry|

Bindings configured on a component cannot shadow these. Validation runs at config load and rejects shadowing with a clear error message.

## See also

- [Actions and Bindings](Actions-and-Bindings) for declaring custom keys per pane
- [Components](Components) for what each component type does with its internal keys
- [Themes](Themes) for the colors used by the palette, error modal, and help line
