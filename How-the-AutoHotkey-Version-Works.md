This page explains how the AutoHotkey version in `ahk/` is built: which file does what, what happens from start to the first key press, and where to look when you want to change something. It is written for someone who has not read the code. The PowerShell version does the same job differently: see [How the PowerShell version works](How-the-PowerShell-Version-Works).

The AutoHotkey version needs AutoHotkey v2.0 (every file has a `#Requires AutoHotkey` line). It is a script: there is no build step and no compiled part.

## The folder at a glance

```
ahk/
  main.ahk          starts everything
  config.ahk        loads config.json into objects, registers hotkeys and hotstrings, lists the command files
  lib/              the model, the overlay, the key handling, the JSON parser, the image buttons
  commands/         the shared commands (helper, media, power, windows) and commands/custom/
  tests/            check scripts that the Pester tests start, and the end-to-end test's stand-ins
```

Your own commands are not in this folder. `config.ahk` ends its list of command files with `#Include *i ..\local\ahk\commands.ahk`, which is your file in `local/` (the `*i` makes AutoHotkey skip it when it is missing). See [Your own files](Your-Own-Files) and [Writing commands](Writing-Commands).

## Map of the files

| File | What it holds |
| --- | --- |
| [`ahk/main.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/main.ahk) | The script's start. Includes the libraries, builds the overlay, registers the Fn and macro key hotkeys, hooks the mouse messages. |
| [`ahk/config.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/config.ahk) | `ConfigFile`, `ConfigData`, `Config` (the layout from `config.json`), `RegisterConfigHotkeys` (the `hotkeys` and `hotstrings` of the layout file), and the `#Include` lines of every command file. |
| [`ahk/lib/ui.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/ui.ahk) | `LayerSelectGui`: the overlay window, its labels and buttons, `SelectLayer`, `Show`, `Hide`. |
| [`ahk/lib/layout.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/layout.ahk) | `Layout`: the keys, layers and display options, and the methods that choose which picture and which label each key shows (`InitializeIcon`, `SetPreviousLayerIcon`, `SetNextLayerIcon`, `SetLayerIcons`, `SetNextLayerLabels`). |
| [`ahk/lib/io.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/io.ahk) | The hotkey callbacks: `ToggleLayerSelection` (Fn), `ActivateOrSelectMacro` (a macro key), `RunMacroAction`, `OnMouseEvent` (tooltips and clicks on the overlay), and the end-to-end test's command log (`CommandLogPath`, `CommandLogName`, `CommandLogWrite`). |
| [`ahk/lib/key.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/key.ahk) | `Key`: a key's name, row, column and size, and where it is drawn (`CalculateLabelledPosition`, `CalculateUnlabelledPosition`). |
| [`ahk/lib/label.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/label.ahk) | `Label`: a rectangle (x, y, w, h) for the text above a key. |
| [`ahk/lib/layer.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/layer.ahk) | `Layer`: a title, an `Icon` and a list of `Macro` objects. |
| [`ahk/lib/macro.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/macro.ahk) | `Macro`: the command function (`action`), `name`, `description` and an optional `icon`. |
| [`ahk/lib/icon.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/icon.ahk) | `Icon`: the pictures of one icon set, and `Sized(Key)`, which picks the `<state>_<w>x<h>.png` file for a key's size when the set has one. |
| [`ahk/lib/assets.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/assets.ahk) | `Assets`: the one place that knows where the `img` folder is (`Path`, `IconSetDir`). |
| [`ahk/lib/json.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/json.ahk) | `Json.Parse`: the JSON reader for `config.json`. Objects become `Map`s, arrays become `Array`s, `true` and `false` become `1` and `0`, `null` becomes `""`. |
| [`ahk/lib/create_image_button.ahk`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ahk/lib/create_image_button.ahk) | `CreateImageButton` and `UseGDIP`: draws a picture on a button control with GDI+. Third-party code kept as it came; you rarely change it. |
| `ahk/commands/helper.ahk`, `media.ahk`, `power.ahk`, `windows.ahk` | The core commands and the helpers commands call (`ActivateOrOpen`, `Open`, `EnsureActiveOrOpen`, `ActivateOrOpenApp`, `RunPythonScript`, `RunPowerShellScript`, `RunBatchScript`). |
| `ahk/commands/custom/*.ahk` | The command sets for Chrome, SSH, VS Code, Visual Studio, the examples and the automation forms. |
| `ahk/tests/json_check.ahk`, `automation_check.ahk`, `dump_config.ahk` | Check scripts that a Pester test starts and whose output it reads. |
| `ahk/tests/e2e/` | The end-to-end test's stand-in windows, its extra commands (`commands.ahk`) and its launcher. See [Testing](Testing#the-end-to-end-test). |

## How a layout becomes objects

`config.json` is turned into a small tree of objects. The classes mirror the file:

```
Layout          fn (Key), keys (Key[]), layers (Layer[]), default, showFn,
 |              showMacroMarkers, showLabels, macroIcons, iconAction
 +-- Key        key name, row, col, width, height, and the pixel rectangle it is drawn in
 +-- Layer      title, icon (Icon), macros (Macro[])
      +-- Macro action (a Func), name, description, icon (Icon or "")
```

`Config()` in `config.ahk` does the conversion:

1. `ConfigData()` reads the file once (`static data`) with `Json.Parse`. `ConfigFile()` says which file: the `OMB_CONFIG` environment variable when set, else `local\config.json` beside the `ahk` folder when it exists, else the example `config.json`. A missing file or invalid JSON throws an `Error` that names the file.
2. Each entry of `keys` becomes a `Key` through `ConfigKey` (`row`, `col`, `width` and `height` default to 1).
3. Each entry of `layers` becomes a `Layer`. An entry that is `null` becomes `""` (a blank slot that keeps its key); an entry with `"disabled": true` is skipped and takes no key.
4. Each macro's `action` is looked up with `ConfigAction`, which reads the global function of that name (`%Name%`) and accepts only a `Func`. Every name that finds no function is collected, and `Config()` throws one `Error` that lists them all (`Undefined macro action(s): ...`).
5. `showFn: true` becomes the Fn key's own name. The other options go to the `Layout` constructor in the order `default`, `showFn`, `showMacroMarkers`, `showLabels`, `useMacroIcons`, `iconAction`.
6. The `Layout` constructor checks the counts (too many layers or too many macros throws), refuses an `iconAction` that is not `"Layer"` or `"Macro"`, and calls `__ApplyLabels`, which gives each `Key` its labelled or unlabelled rectangle.

The PowerShell version builds the same objects in `powershell/lib/ConfigJson.ps1` and `Model.ps1`. A test (`Config.Tests.ps1`, the case tagged `Integration`) loads the same file in both versions, prints each as a canonical text (`ahk/tests/dump_config.ahk` and `powershell/tests/helpers/ConfigDump.ps1`) and compares the two. That is why a new layout field has to appear in both dumps: see [Adding a layout option](Adding-a-Layout-Option).

## Startup, step by step

`main.ahk` runs top to bottom:

1. `#SingleInstance force`: starting the script again replaces the copy that runs. There is no code of its own for this, unlike the PowerShell version.
2. `#Include lib\ui.ahk`, `lib\io.ahk`, `lib\assets.ahk`, then `config.ahk`. `ui.ahk` pulls in `create_image_button.ahk` and `assets.ahk`; `config.ahk` pulls in `icon`, `key`, `layout`, `layer`, `macro` and `json` from `lib`, then every file of `commands\`, the custom ones, and `..\local\ahk\commands.ahk`.
3. `UseGDIP()` starts GDI+, which `CreateImageButton` needs.
4. `TraySetIcon(Assets.Path("icon.ico"))` sets the tray icon. The rest of the tray is AutoHotkey's own menu.
5. `global mode := 0`. The mode is the state of the Fn key: `0` macro mode, `1` layer selection (Fn held), `2` while a layer is being changed.
6. `global selectionGui := LayerSelectGui(Config())`. This reads the layout, throws on a bad file, and builds the overlay window, with the default layer already selected. The window is not shown yet.
7. `Hotkey(selectionGui.layout.fn.key, ToggleLayerSelection)` registers the Fn key. For every macro key, `Hotkey(key, ActivateOrSelectMacro)` registers the press and `Hotkey(key " Up", DoNothing)` registers the release, which does nothing.
8. `RegisterConfigHotkeys()` registers the layout file's `hotkeys` and `hotstrings`.
9. `OnMessage` hooks `WM_MOUSEMOVE`, `WM_MOUSELEAVE` and `WM_LBUTTONDOWN` to `OnMouseEvent`, which is how the overlay shows tooltips and takes clicks.

An error thrown in step 6, 7 or 8 (a missing command, a bad layout, a hotstring with an action but no `X` option) is an uncaught AutoHotkey error, which AutoHotkey reports in its own error dialog.

## The Fn key and layer selection

```mermaid
flowchart TD
    A[Fn pressed] --> B["ToggleLayerSelection: mode = 1, show the overlay"]
    B --> C{macro key pressed while Fn is held?}
    C -->|yes| D["ActivateOrSelectMacro: mode 1, so SelectLayer(index)"]
    D --> C
    C -->|Fn released| E["mode = 0, hide the overlay, remove the tooltip"]
    F[macro key pressed, Fn not held] --> G["ActivateOrSelectMacro: mode 0, so RunMacroAction(macro)"]
```

- **Fn down.** `ToggleLayerSelection` (`lib/io.ahk`) sets `mode := 1`, calls `selectionGui.Show()`, then blocks in `KeyWait(Keyname)` until the key is physically up and `KeyWait(Keyname, "L")` until it is logically up. Waiting for both matters: AutoHotkey counts only a keyboard's own key as physically held, not a key that an on-screen keyboard or a remapper sends. When both waits end it sets `mode := 0`, hides the overlay and removes the tooltip (`ToolTip( , 0, 0, 1)`).
- **A macro key.** `ActivateOrSelectMacro` returns at once when the layout has no layers (`IsNoLayers`). It finds the key's index with `Layout.GetKeyIndex` (it throws `Invalid key not found.` for a name that is not in the layout). In mode 1 it sets `mode := 2`, calls `SelectLayer(index)` and sets `mode := 1` again. In mode 0 it runs the macro in that slot of the selected layer through `RunMacroAction`, unless the slot is empty. It ends with `KeyWait(Keyname)` so that a held key cannot repeat.
- **Layer indexes are 1-based** in this version (`SelectLayer(Value)`, `layers[Value]`). The PowerShell version counts from 0.

## The overlay window

`LayerSelectGui` (`lib/ui.ahk`) builds one `Gui` and keeps its controls in two arrays, `labels` and `buttons`, in key order.

- **The window.** `-Caption +AlwaysOnTop +Owner` and `+E0x08000000` (`WS_EX_NOACTIVATE`): a click on the overlay never takes the focus from the program you were typing in. `Show()` uses `Show("NA")` (no activate) for the same reason. The background colour is `0x010101` and `WinSetTransColor` makes that colour see-through, so only the controls show.
- **A key is two controls.** A label (`AddText`) for the text above the key, at the rectangle of `Key.label`, and a disabled button (`AddButton ... disabled`) at the rectangle of the key. The button is disabled so that it never takes focus or presses; `CreateImageButton` paints the picture on it. When `showLabels` is off, the label has size 0 and the key rectangles are packed 64 pixels apart; when it is on, a 17 pixel label sits above each key and rows are 83 pixels apart (`Key.CalculateLabelledPosition`).
- **The Fn key** is drawn only when `showFn` is set: a text control with the Fn text, and a disabled button with the empty-frame picture (`LayerSelectGui.GetEmptyIcon`).
- **Which layer starts selected.** The constructor selects `Layout.default` when it is in range and that layer is not blank, else the first layer that is not blank.
- **`SelectLayer(Value)`** ignores an index that is out of range or blank. Otherwise it asks the `Layout` to redraw: `SetPreviousLayerIcon` for the layer that was selected, `SetNextLayerIcon` for the new one, `SetNextLayerLabels` for the text, and `SetLayerIcons` for all the other keys. It then stores the new index (`__selectedLayer`, read with `GetSelectedLayer()`).

### What each key shows

The rules for the picture and the text of each key live in the `Layout` methods named above, not in the window class. They are long because they handle every combination of `showMacroMarkers`, `useMacroIcons` and "this key's layer has a macro on the selected layer". In short:

| Option | Effect on a key's picture and text |
| --- | --- |
| `showMacroMarkers` off | The layer icon's `layer.png` (`selected.png` for the selected layer's key). |
| `showMacroMarkers` on | A key that has a macro on the selected layer shows `macro.png` (`selected_macro.png` when selected); one that has none shows `layer.png`. A key with no layer shows the empty frame (`empty.png`, or `empty_<w>x<h>.png`) when the selected layer has a macro on it, else `blank.png`. |
| `useMacroIcons` on | A key whose macro has its own `icon` shows that macro's set instead of its layer's. The label shows the layer's title. |
| `useMacroIcons` off | The label shows the name of the selected layer's macro on that key. |
| `showLabels` off | No label controls have a size: the pad is drawn without the 17 pixel rows. |

The file names come from `Icon` (`layer.png`, `macro.png`, `selected.png`, `selected_macro.png`). A key that is `w` units wide and `h` high shows `<state>_<w>x<h>.png` from the same set when that file exists, else `<state>.png`. The set folder is `local\img\<name>` when it holds a `layer.png`, else `img\<name>` (`Assets.IconSetDir`). See [Icon sets](Icon-Sets).

### Tooltips and clicks on the overlay

`OnMouseEvent` (`lib/io.ahk`) gets the three mouse messages for the overlay's window. Which control the pointer is over comes from `MouseGetPos(, , , &ctrl, 2)`.

- **Move.** It asks Windows for a `WM_MOUSELEAVE` message when the pointer leaves (`TrackMouseEvent`) and shows `ToolTip(..., 1)`: the macro's name and description, or the layer's title.
- **Click.** On a label: with `useMacroIcons` on, it selects that key's layer; otherwise it runs the macro that the selected layer has on that key. On a button (the icon): it runs the macro when `iconAction` is `"Macro"`, when labels are off, or when `useMacroIcons` is on; otherwise it selects the layer.
- **Leave.** It removes the tooltip.

The PowerShell overlay follows the same rule: see `Get-ButtonState` in `powershell/lib/Overlay.ps1`, which states it as a pure function.

## Running a macro

A macro's `action` is the command function itself (a `Func`), found by `ConfigAction` when the layout loads. `RunMacroAction(M)` (`lib/io.ahk`) calls `M.action()`; the function receives the `Macro` object as its only parameter, which is why every command is declared `Name(Macro)`. A command runs in the hotkey's thread. There is no flag that drops a second press while the first command still runs: AutoHotkey's own rules for hotkey threads apply.

When the end-to-end test starts the script (the environment variables `OMB_E2E` and `OMB_E2E_DIR` are both set), `RunMacroAction` also appends `start <command>`, then `done <command>` or `failed <command>: <message>` to `commands.log`, which is how the test knows a command has finished. Without those variables nothing is written. The PowerShell version writes the same lines from `Invoke-EngineMacro`. A hotkey or hotstring of the layout file runs through `ConfigRunner` in `config.ahk` and writes no line; that is a known difference, kept because the configurator's update recognises `config.ahk` by its content and a change to that function would make every copy look edited.

## Hotkeys and hotstrings from the layout file

`RegisterConfigHotkeys` (`config.ahk`) reads the `hotkeys` and `hotstrings` lists:

- A **hotkey** entry becomes `Hotkey(entry["hotkey"], ConfigRunner(ConfigMacro(entry, ...)))`. `ConfigMacro` finds the action's function and wraps it in a `Macro` named after the hotkey; it throws `Undefined hotkey action: ...` when there is none.
- A **hotstring** with the `X` option runs its action the same way; one without it types its `replacement` through `Hotstring(spec, replacement)`. An action without `X`, and `X` without an action, each throw an `Error`. The `X` is found with `RegExMatch(opts[1], "i)X(?!0)")`, so `X0` does not count.
- `ifWinActive` and `ifWinNotActive` call `HotIfWinActive` or `HotIfWinNotActive` (`ConfigHotIf`) before the entry is registered, and `HotIf()` at the end clears the condition.

AutoHotkey does the matching itself, so there is no C# in this version. The PowerShell version has to write its own matching: see [How the PowerShell version works](How-the-PowerShell-Version-Works#hotkeys-and-hotstrings).

## Icons

Everything about picture files goes through two classes. `Assets` (`lib/assets.ahk`) is the only place that builds a path into `img`: `Assets.Path("icon.ico")`, `Assets.IconSetDir("media")`. `Icon` (`lib/icon.ahk`) takes an icon set's name and builds the four file paths of its folder, and `Icon.Sized(Key)` returns the four files for a key's size, remembering the answer per size. A test (`NoImageLiterals.Tests.ps1`) enforces the same rule on the PowerShell side: image paths appear only in `Assets.ps1`.

## Single instance and exit

`#SingleInstance force` is the whole mechanism. The tray icon has AutoHotkey's default menu, which includes **Reload Script** and **Exit**. This version does not check whether the PowerShell version is running; the PowerShell version checks for this one and refuses to start (`Test-AhkMacropadRunning`, which looks for an AutoHotkey process whose command line ends in `\ahk\main.ahk`).

## Where to change what

| You want to | Look at |
| --- | --- |
| Add a command | [Adding a command](Adding-a-Command): `ahk/commands/`, and `ahk/config.ahk` for a new file |
| Add a field to `config.json` | [Adding a layout option](Adding-a-Layout-Option): `ahk/config.ahk` (`Config`) and `ahk/lib/layout.ahk` (`Layout.__New`) |
| Change which picture or text a key shows | `Layout` methods in `ahk/lib/layout.ahk`; the same rule is in `Get-ButtonState` (`powershell/lib/Overlay.ps1`) and `keyImage` and `keyLabel` (`configurator/src/core/overlay.ts`, the configurator's preview) |
| Change the overlay window (size, colours, focus) | `LayerSelectGui.__New` in `ahk/lib/ui.ahk` |
| Change what a click or a hover on the overlay does | `OnMouseEvent` in `ahk/lib/io.ahk` |
| Change what Fn does | `ToggleLayerSelection` and `ActivateOrSelectMacro` in `ahk/lib/io.ahk` |
| Change how a macro is started | `RunMacroAction` in `ahk/lib/io.ahk` |
| Change the layout file's hotkeys and hotstrings | `RegisterConfigHotkeys` and `ConfigHotIf` in `ahk/config.ahk` |
| Change where files are looked for | `ConfigFile` in `ahk/config.ahk`, `Assets` in `ahk/lib/assets.ahk` |

A change to `ahk/config.ahk` has one side effect to know about. The configurator's update compares files by a fingerprint of their content, and it leaves out the `#Include commands\...` lines when it does (`configurator/src/core/update/canonical.mjs`). Adding or removing a command file's include line is therefore not a change to a person's copy, but any other edit to `config.ahk` is: the update offers the new file as a change they can tick. See [Updating the scripts](Updating-the-Scripts).

## How it is tested

The AutoHotkey version has no unit tests of its own; the tests are about it, and run from the Pester suite and the end-to-end test:

| Test | What it checks |
| --- | --- |
| `powershell/tests/AhkLoad.Tests.ps1` | `main.ahk` loads (`/Validate`) with no error and no warning, so a call to a function that does not exist fails here. It also fails on any `#Warn` under `ahk/` that does not send to `StdOut`. |
| `powershell/tests/AhkJson.Tests.ps1` | `Json.Parse` through `ahk/tests/json_check.ahk`. |
| `powershell/tests/Config.Tests.ps1` (tag `Integration`) | The AutoHotkey loader and the PowerShell loader build the same layout from the example and from your `local/config.json`. |
| `powershell/tests/AhkSource.Tests.ps1` | The AutoHotkey power commands make the same system calls the PowerShell ones are tested for, and the shell windows have the same titles in both versions. |
| `powershell/tests/ChordParity.Tests.ps1` | A command that is one key chord presses the same keys in both languages. |
| `powershell/tests/Automation.Tests.ps1` | The delayed key and click forms, through `ahk/tests/automation_check.ahk`. |
| `powershell/tests/EndToEnd.Tests.ps1` | The real script, started and driven with real key presses. |

How to run them, and the photosensitivity warning that goes with them, is in [Testing](Testing#running-the-tests).
