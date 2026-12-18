The layout file, `config.json`, says which keys your macropad has, which layers and macros sit on them, how the overlay looks, and which extra hotkeys and hotstrings are active. Both versions read the same file, so you can switch between them without touching it. This page lists every field, with its type, its default, whether it is required and what it does, as the code reads it.

The page is checked against `scripts/validate-config-core.mjs` (the validator), `ahk/config.ahk` and `ahk/lib/layout.ahk` (the AutoHotkey reader), `powershell/lib/ConfigJson.ps1`, `Model.ps1` and `Hotkeys.ps1` (the PowerShell reader) and `configurator/src/core/config/` (the configurator's model). Where one version reads a field and the other does not, the field's row says so, and [the differences](#differences-between-the-readers-and-the-validator) are collected at the end.

## Which file is loaded

Both versions load, in this order:

1. The file named by the `OMB_CONFIG` environment variable, when it is set. A file that is not there is then an error, and the macropad does not start (`Config file not found: <path>`).
2. `local/config.json`, your own layout, when it exists. Git ignores `local/`.
3. The example `config.json` in the root of the folder.

The functions that do this are `ConfigFile()` in `ahk/config.ahk` and `Get-MacropadConfigPath` in `powershell/lib/ConfigJson.ps1`. `node scripts/validate-config.mjs` picks the file the same way (`activeConfigPath`). The configurator ignores `OMB_CONFIG`: it edits `local/config.json`, and offers to create it as a copy of the example the first time. The example itself is never edited.

A file that is not valid JSON stops the start with `Invalid JSON in '<path>': <reason>`. Fields that no reader knows are ignored by both versions, and the configurator keeps them when it saves.

## A complete example

```json
{
  "fn": { "key": "ScrollLock", "row": 4, "col": 1, "width": 2 },
  "keys": [
    { "key": "F13", "row": 1, "col": 1 },
    { "key": "F14", "row": 1, "col": 2 },
    { "key": "F22", "row": 1, "col": 4, "height": 2 }
  ],
  "layers": [
    {
      "title": "Media",
      "icon": "media",
      "macros": [
        { "action": "PlayPause", "name": "Play", "description": "Play or pause" },
        null,
        { "action": "VolumeUp", "name": "Vol +", "icon": "programs" }
      ]
    },
    null,
    { "title": "Spare", "icon": "default_commands", "disabled": true, "macros": [] }
  ],
  "default": 1,
  "showFn": " ",
  "showMacroMarkers": true,
  "showLabels": true,
  "useMacroIcons": false,
  "iconAction": "Layer",
  "hotkeys": [
    { "hotkey": "^!e", "action": "OpenFileExplorer" },
    { "hotkey": "^+d", "action": "VsCodeDebug", "ifWinActive": "ahk_exe Code.exe" }
  ],
  "hotstrings": [
    { "hotstring": "::btw", "replacement": "by the way" },
    { "hotstring": ":X:now", "action": "SomeCommand" }
  ]
}
```

## How layers, keys and macros fit together

- `fn` is the key you hold. While you hold it the overlay shows, and pressing a macro key selects a layer.
- `keys` are the macro keys, placed on a grid by `row` and `col`. The grid is also the shape of the overlay.
- Layers and macros are matched to keys **by position**. The first entry of `layers` belongs to the first key of `keys`: holding Fn and pressing that key selects that layer. The first entry of a layer's `macros` is what the first key runs when that layer is selected.
- `null` leaves a slot empty. An empty layer slot makes a key that selects nothing; an empty macro slot makes a key that does nothing on that layer.
- A layer with `"disabled": true` is removed from the list before the layers are matched to keys, in both versions (`Config()` in `ahk/config.ahk`, `Import-MacropadConfig` in `ConfigJson.ps1`). It keeps its definition in the file without taking a key, and the layers after it move up one key.
- A layout may have fewer layers than keys, and fewer macros in a layer than keys. It may not have more: both versions stop at start with `Too many layers (N) for this amount of buttons (M).` or `Too many macros (N) for this amount of buttons (M). - <title> Layer`.
- At start the layer `default` is selected. When that slot is empty or out of range, both versions select the first layer that is not empty (`SelectLayer` in `ahk/lib/ui.ahk`, `Get-InitialLayerIndex` in `Model.ps1`). A layout with no layers at all starts, and its keys do nothing.

## Top-level fields

| Field | Type | Default | Required | What it does |
| --- | --- | --- | --- | --- |
| `fn` | [key object](#key-objects-fn-and-keys) | none | yes | The key you hold to show the overlay and pick a layer. |
| `keys` | list of [key objects](#key-objects-fn-and-keys) | none | yes, and not empty | The macro keys, in the order that layers and macros are matched to. |
| `layers` | list of [layers](#layers) or `null` | `[]` | the validator and the PowerShell version accept it missing; the AutoHotkey version needs the field present (see [differences](#differences-between-the-readers-and-the-validator)) | The layers, one per macro key at most. |
| `default` | whole number from 1 | `1` | no | The layer selected at start, counted from 1 over `layers` after disabled ones are removed. |
| `showFn` | string or boolean | `false` | no | The text above the Fn key. `false`, `""` or leaving it out shows no Fn key on the overlay; `true` shows the key's name (`fn.key`); a string shows that text; `" "` (one space) shows the Fn key's outline with no text. |
| `showMacroMarkers` | boolean | `false` | no | Marks the keys that have a macro on the selected layer, by drawing them with the `macro` and `selected_macro` pictures of their icon set, and by showing an empty frame (`img/empty_<w>x<h>.png`, else `img/empty.png`) on a key that has a macro but no layer. |
| `showLabels` | boolean | `false` | no | Puts a label above each key with the macro's name (or, with `useMacroIcons`, the layer's title). Labels make the overlay taller: with them rows are 83 px apart, without them 64 px. |
| `useMacroIcons` | boolean | `false` | no | See [Icon options](#icon-options-usemacroicons-and-iconaction). |
| `iconAction` | `"Layer"` or `"Macro"` | `"Layer"` | no | See [Icon options](#icon-options-usemacroicons-and-iconaction). Any other value stops the start with `Invalid action. Use 'Macro' or 'Layer'.`; the check is case sensitive. |
| `hotkeys` | list of [hotkeys](#hotkeys) | `[]` | no | Extra AutoHotkey-style hotkeys. |
| `hotstrings` | list of [hotstrings](#hotstrings) | `[]` | no | Extra AutoHotkey-style hotstrings. |

`showMacroMarkers`, `showLabels` and `useMacroIcons` are read as true or false. Write `true` and `false`, not strings: the PowerShell version turns any non-empty string, `"false"` included, into true.

## Key objects (`fn` and `keys[]`)

`fn` and every entry of `keys` have the same shape. A key object is read by `ConfigKey` in `ahk/config.ahk` and `ConvertFrom-KeyJson` in `ConfigJson.ps1`.

| Field | Type | Default | Required | What it does |
| --- | --- | --- | --- | --- |
| `key` | string | none | yes, not empty | The key's name. For a macro key this is the key your keypad sends, such as `F13`; for `fn` it is the key you hold, such as `ScrollLock`. The names are AutoHotkey's [key names](https://www.autohotkey.com/docs/v2/KeyList.htm); the AutoHotkey version also takes a virtual code such as `vkFF`. The PowerShell version's table of key names is in `powershell/lib/Input.ps1`, and the configurator's is `configurator/src/core/keyNames.ts`. |
| `row` | whole number from 1 | `1` | no | The row on the overlay's grid, counted from the top. |
| `col` | whole number from 1 | `1` | no | The column, counted from the left. |
| `width` | whole number from 1 | `1` | no | Width in keys. |
| `height` | whole number from 1 | `1` | no | Height in keys. |

A key is 64 px wide and high on the overlay (`ahk/lib/key.ahk`, `Model.ps1`). With `showLabels` a 17 px label sits above each key.

## Layers

An entry of `layers` is a layer object or `null`. Read by `Config()` and `Import-MacropadConfig`.

| Field | Type | Default | Required | What it does |
| --- | --- | --- | --- | --- |
| `title` | string | none | yes | The layer's name. It is the tooltip of the layer's key on the overlay, and with `useMacroIcons` it is the label text. |
| `icon` | string | none | yes, not empty | The name of an [icon set](Icon-Sets): a folder holding `layer.png`, `macro.png`, `selected.png` and `selected_macro.png`. It is looked up in `local/img/<name>` (when that folder holds a `layer.png`) before `img/<name>`. A set may also hold pictures for one key size, such as `selected_1x2.png` for a key one wide and two high; a key of that size shows them, and keys of other sizes the plain files. |
| `macros` | list of [macros](#macros) or `null` | `[]` | no | The macros of the layer, matched to the keys by position. At most as many as there are keys. |
| `disabled` | boolean | `false` | no | `true` removes the layer from the layout without deleting it from the file. |

## Macros

An entry of a layer's `macros` is a macro object or `null`.

| Field | Type | Default | Required | What it does |
| --- | --- | --- | --- | --- |
| `action` | string | none | yes | The name of the command to run: a function in the command files of either version. Names are not case sensitive. A name that matches no function stops the start with `Undefined macro action(s): <action> (<name>), ...`, listing every one. See [Commands](Commands) and [Writing commands](Writing-Commands). |
| `name` | string | none | yes | The label shown above the key, and the first line of the tooltip. The command receives it as `Macro.name`. |
| `description` | string | `""` | no | The second line of the tooltip. The command receives it as `Macro.description`. |
| `icon` | string | none | no | An icon set for this macro, used only when `useMacroIcons` is `true`. The set must exist in `local/img/` or `img/`. |

## Icon options (`useMacroIcons` and `iconAction`)

These two fields decide what the overlay's icons and labels show and what a click on them does. The rules below are `Get-ButtonState` in `powershell/lib/Overlay.ps1`; the AutoHotkey version has the same rules for labels, tooltips and clicks in `ahk/lib/layout.ahk` and `OnMouseEvent` in `ahk/lib/io.ahk`. "Icon" is the picture of a key, "label" the text above it.

| | `useMacroIcons: false` (default) | `useMacroIcons: true` |
| --- | --- | --- |
| Picture of a key | The icon set of the layer in that key's slot. | The icon set of the selected layer's macro in that slot, when the macro has an `icon`; else the layer's icon set. |
| Label text (needs `showLabels`) | The name of the selected layer's macro in that slot. | The title of the layer in that slot. |
| Label tooltip | The macro's name and description. | The layer's title. |
| Click on the label | Runs the macro. | Selects the layer. |

For the icon itself:

| | Tooltip | Click |
| --- | --- | --- |
| `useMacroIcons` is `true`, or `iconAction` is `"Macro"`, or `showLabels` is `false` | The macro's name and description. | Runs the macro. |
| otherwise (`iconAction` is `"Layer"`, the default) | The layer's title. | Selects the layer. |

In short: `iconAction` set to `"Layer"` makes a click on a key's icon pick its layer and a click on its label run the macro. Set to `"Macro"`, the icon runs the macro too. With `showLabels` off there are no labels, so the icon always runs the macro.

Which of the four pictures an icon shows follows the key's state: `layer` for a key that is not selected, `macro` when `showMacroMarkers` is on and the selected layer has a macro for that key, `selected` for the key of the selected layer, and `selected_macro` when it is both. A key with a macro but no layer shows the empty frame when `showMacroMarkers` is on, else `img/blank.png`.

## Hotkeys

Each entry of `hotkeys` makes an ordinary AutoHotkey-style hotkey that runs a command. Both versions register them. A `null` entry is skipped.

| Field | Type | Default | Required | What it does |
| --- | --- | --- | --- | --- |
| `hotkey` | string | none | yes | The hotkey, in AutoHotkey's syntax (below). |
| `action` | string | none | yes | The command to run. The command receives a macro whose `name` is the hotkey text. |
| `ifWinActive` | string | none | no | A WinTitle (such as `"ahk_exe Code.exe"`); the hotkey works only while a matching window is active, like `#HotIfWinActive`. |
| `ifWinNotActive` | string | none | no | A WinTitle; the hotkey works only while no matching window is active, like `#HotIfWinNotActive`. |
| `description` | string | `""` | no | The `Macro.description` the command receives. **AutoHotkey version only**: the PowerShell version always passes an empty description. |

The hotkey syntax is AutoHotkey's:

| Part | Meaning |
| --- | --- |
| `^` `!` `+` `#` | Ctrl, Alt, Shift, Win |
| `<` `>` | Put before a modifier: the left or the right one only |
| `~` | Let the key through to the program as well |
| `*` | Fire even when extra modifiers are held |
| a trailing ` up` | Fire when the key is released |
| `A & B` | A custom combination, such as `XButton1 & WheelUp` |

Rules:

- Use either `ifWinActive` or `ifWinNotActive`. With both, the AutoHotkey version uses `ifWinActive` and the PowerShell version stops at start with `Use either IfWinActive or IfWinNotActive, not both.`
- A window-specific hotkey wins over a global one with the same keys.
- A hotkey on a macropad key (any of `keys`, or `fn`) stops the PowerShell version at start (`Hotkey '<spec>' uses macropad key '<key>'.`, in `New-InputHook`). The AutoHotkey version has no such check.
- Hotkeys run through the same guard as macros in the PowerShell version: while one macro or hotkey runs, further ones are dropped. Their errors are shown in the tray like macro errors. The hook that catches them ignores everything the macropad sends itself, and is installed only when the layout has hotkeys or hotstrings.
- A hotkey whose `action` names no function stops the start: `Undefined hotkey action: <action> (<hotkey>)` (AutoHotkey, the first one found) or `Undefined hotkey action(s): <action> (<hotkey>), ...` (PowerShell, all of them).

## Hotstrings

Each entry of `hotstrings` types a replacement when you type an abbreviation, or runs a command. A `null` entry is skipped.

| Field | Type | Default | Required | What it does |
| --- | --- | --- | --- | --- |
| `hotstring` | string | none | yes | `":options:abbreviation"`, such as `"::btw"` (no options) or `":*:@@"`. The abbreviation after the second colon must not be empty. |
| `replacement` | string | none | yes, unless the `X` option is set | The text typed in place of the abbreviation. |
| `action` | string | none | yes, and only, with the `X` option | The command to run instead of typing a replacement. |
| `ifWinActive` | string | none | no | As for hotkeys. |
| `ifWinNotActive` | string | none | no | As for hotkeys. |
| `description` | string | `""` | no | The `Macro.description` the command receives. AutoHotkey version only. |

An `action` needs the `X` option, and the `X` option needs an `action`. Both versions refuse the mismatch at start (`Hotstring '<spec>' has an action but no X option.` and `Hotstring '<spec>' has the X option but no action.`), and so does the validator. `X0` does not count as `X`. A hotstring that runs a command gets a macro whose `name` is the hotstring text.

Options, written between the colons and combined as in AutoHotkey (`:*?C:abc`):

| Option | Effect |
| --- | --- |
| `*` | No end character needed: fires as soon as the abbreviation is typed |
| `?` | Fires inside words too |
| `C` | Case sensitive |
| `C1` | Matches any case and keeps the replacement as written |
| `B0` | Keeps the typed abbreviation instead of erasing it |
| `O` | Leaves out the end character |
| `X` | Runs `action` instead of typing a replacement |

Without `C` or `C1` the replacement follows the case you typed: `BTW` gives `BY THE WAY`, `Btw` gives `By the way`. Clicking, switching windows, the arrow keys and any Ctrl, Alt or Win combination start the abbreviation over.

The AutoHotkey version hands the options to AutoHotkey's own `Hotstring` function, so every option AutoHotkey knows works there. The PowerShell version reads the options in the table, accepts `T`, `R` and `Z` and ignores them, and stops at start with `Unknown hotstring option '<option>' in '<spec>'` for any other (`ConvertFrom-AhkHotstring` in `powershell/lib/AhkSyntax.ps1`). Stay with the options in the table for a layout that must work in both.

## Checking a layout

In a copy of the repository, `node scripts/validate-config.mjs` checks the file both versions would load. Pass a path to check another file (`node scripts/validate-config.mjs path/to/config.json`). It exits with 0 and a line such as `<path>: OK (12 keys, 3 layers, every action defined in both versions)`, or with 1 and one line per problem. A folder that the configurator set up has no `scripts/`; the configurator makes the same checks before it saves, because both use `scripts/validate-config-core.mjs`.

What it checks:

| Check | Message |
| --- | --- |
| The file is a JSON object | `config: must be a JSON object` |
| `fn` and every key have a non-empty `key`; `row`, `col`, `width`, `height`, when present, are whole numbers from 1 | `fn: needs a "key" name`, `keys[2]: "width" must be a whole number from 1` |
| `keys` is a non-empty list | `keys: must be a non-empty list` |
| `layers` is a list, with no more layers than keys (`null` counts, `"disabled": true` does not) | `layers: 14 layers for 12 keys` |
| Each layer is an object or `null`, has a string `title` and a non-empty `icon` that exists in `local/img/` or `img/` | `layers[1]: needs a "title"`, `layers[1]: icon folder "x" not found in local/img/ or img/` |
| `macros` is a list with no more entries than keys | `layers[0].macros: 13 macros for 12 keys` |
| Each macro is `null` or has a string `action` and `name`; a non-empty `icon` exists | `layers[0].macros[2]: needs "action" and "name"` |
| `default`, when present, is a whole number from 1 | `default: must be a whole number from 1` |
| `iconAction`, when present, is `"Layer"` or `"Macro"` | `iconAction: must be "Layer" or "Macro"` |
| Each hotkey has a string `hotkey` and `action` | `hotkeys[0]: needs "hotkey" and "action"` |
| Each hotstring has a `hotstring` of the form `:options:abbreviation`, the action and the `X` option go together, and a hotstring without `X` has a `replacement` | `hotstrings[0]: needs a "hotstring" such as "::btw"`, `hotstrings[1]: needs a "replacement"` |
| Every `action` (macros of layers that are not disabled, hotkeys, hotstrings with `X`) is a function defined in **both** `ahk/commands` and `powershell/commands` | `layers[0].macros[1]: action "X" is not defined in powershell/commands` |

Commands in `local/ahk/` and `local/powershell/commands/` count as defined. The validator finds them by reading the files for definitions (`functionNames` in `scripts/validate-config-core.mjs`): an AutoHotkey function is a name and `(` at the start of a line, and a PowerShell function is `function Name`, with a scope such as `global:` left off.

It does not check `showFn`, `showMacroMarkers`, `showLabels` or `useMacroIcons`, the key names, or whether an `ifWinActive` WinTitle makes sense.

A test in the repository's PowerShell suite checks that both versions build the same layout from the example and from your own `local/config.json`.

## Differences between the readers and the validator

| What | Where it shows |
| --- | --- |
| `description` on a hotkey or hotstring is read by the AutoHotkey version (`ConfigMacro` in `ahk/config.ahk`) and not by the PowerShell version (`Import-MacropadHotkeys`). | A command that prints `Macro.description` from a hotkey shows it in AutoHotkey only. |
| A hotkey on a macropad key is refused by the PowerShell version only. | |
| Hotstring options other than the table's are refused by the PowerShell version only. | |
| With both `ifWinActive` and `ifWinNotActive`, AutoHotkey takes the first and PowerShell refuses to start; the validator does not look. | |
| `layers` missing: the AutoHotkey version fails (`data["layers"]` has no key), the PowerShell version and the validator treat it as an empty list. `keys` and `fn` are needed by all three. | |
| `disabled`: both versions and the configurator skip a layer when its value is any true value (`1`, for example); the validator only treats the boolean `true` as disabled, in its count of layers against keys and in its action check. | |
| A disabled layer is still checked by the validator (title, icon and the macro count), though no version loads it; its macros' actions are not checked for existence. | |
| `OMB_CONFIG` is read by both versions and by the validator, and ignored by the configurator. | |

## In the configurator

The configurator reads and writes the same file (`configurator/src/core/config/parse.ts` reads it, `write.ts` writes it, `validate.ts` checks it). The **Pad shape** tab edits `fn`, `keys` and the display options (**Show labels above keys**, **Outline keys that have a macro**, **Show the Fn key** and its text, **Use per-macro icons**, and **Clicking an icon**); the **Layers** tab chooses which layer each key selects, and the **Macros** tab edits each layer's macros. `hotkeys` and `hotstrings` are not edited there: the configurator keeps them as they are in the file. A field it does not know is kept too, in its place. A layer with more macros than there are keys is not dropped silently: the configurator says so and offers to drop the extra macros when you save. See [Configurator](Configurator) for the tabs, and [Adding a layout option](Adding-a-Layout-Option) to add a field.
