This page explains how the PowerShell version in `powershell/` is built: what each file in `lib/` does, what happens from `launch.vbs` to the first key press, and where to look when you want to change something. The AutoHotkey version does the same job with AutoHotkey's built-in hotkeys and windows: see [How the AutoHotkey version works](How-the-AutoHotkey-Version-Works). The offline guide that ships with every set-up folder is [`powershell/README.md`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/README.md).

The PowerShell version runs on **Windows PowerShell 5.1** (`powershell.exe`) and uses WinForms, which comes with .NET Framework. It does not run on PowerShell 7: its inline C# is compiled with 5.1's `Add-Type`. The C# in `lib/cs` and `lib/Native.ps1` uses no syntax newer than that compiler takes (no `=>`, no `?.`, no `$"` strings), so keep new code to the same.

## The folder at a glance

```
powershell/
  launch.vbs        starts main.ps1 without a console window
  main.ps1          the start: loads the libraries and commands, builds everything, runs the message loop
  config.ps1        two functions that load the layout file (Get-MacropadConfig, Get-MacropadHotkeys)
  lib/              the engine, the model, the overlay, the input and window libraries
  lib/cs/           C# helpers, compiled at start
  commands/         the shared commands, and commands/custom/
  docs/             ahk-builtins.md: which AutoHotkey built-in maps to which function here
  tests/            the Pester tests (they are not copied into a folder the configurator sets up)
  README.md         the offline guide
```

## Map of the files

### Start and configuration

| File | What it holds |
| --- | --- |
| [`launch.vbs`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/launch.vbs) | Runs `powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File main.ps1` with window style 0 and without waiting. This is what Start with Windows and the tray's **Reload** run. |
| [`main.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/main.ps1) | Dot-sources the libraries and commands, then starts, wires and runs everything (see below). |
| [`config.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/config.ps1) | `Get-MacropadConfig` and `Get-MacropadHotkeys`: they read the layout file named by `Get-MacropadConfigPath`. It holds no layout of its own. |
| [`lib/ConfigJson.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/ConfigJson.ps1) | Reads `config.json` into the model: `Get-MacropadConfigPath` (`OMB_CONFIG`, else `local\config.json`, else the example), `Get-MacropadCommandFiles`, `Read-MacropadConfigJson`, `Import-MacropadConfig`, `Import-MacropadHotkeys`. |
| [`lib/Model.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Model.ps1) | The layout model: the classes `Key`, `KeyLabel`, `IconSet`, `Macro`, `Layer`, `Layout`, and the functions of the same names that build them (the "DSL"), `Get-IconImage`, `Test-NoLayers`, `Get-InitialLayerIndex`, `Get-MacroFunction`, `Test-LayoutActions`. |
| [`lib/Assets.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Assets.ps1) | The only file that knows where `img` is: `Get-AssetRoot`, `Get-AssetPath`, `Get-IconSetDir`, `Get-SizedAssetPath`. |

### The engine and the window

| File | What it holds |
| --- | --- |
| [`lib/Engine.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Engine.ps1) | The mode engine: `New-Engine`, `Invoke-EngineFn`, `Invoke-EngineFnRelease`, `Invoke-EngineKey`, `Invoke-EngineMacro`, `Invoke-Macro`, `Register-LayoutHotkeys`, and the command log the end-to-end test reads. |
| [`lib/Overlay.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Overlay.ps1) | What each key shows (`Get-ButtonState`, a pure function) and the window that draws it: `New-Overlay`, `Update-Overlay`, `Select-Layer`, `Show-Overlay`, `Hide-Overlay`, `Get-CachedImage`. |
| [`lib/Native.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Native.ps1) | A block of C# compiled once with `Add-Type`: `Macropad.Native` (the Win32 calls), `KeyHook` (the Fn key's low-level hook), `HotkeyWindow` (owns the `RegisterHotKey` registrations and raises `HotkeyPressed`, `FnDown`, `FnUp`) and `OverlayForm` (a form that never takes focus). Also loads WinForms and System.Drawing. |
| [`lib/Interop.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Interop.ps1) | Compiles every file of `lib/cs` into one assembly with one `Add-Type`. |
| [`lib/Pump.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Pump.ps1) | `Wait-Pump`: a wait that keeps the window's messages flowing. |
| [`lib/Tray.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Tray.ps1) | `New-TrayIcon` (Reload and Exit), `Write-MacropadLog`, `Show-MacropadError`. |
| [`lib/Instance.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Instance.ps1) | `Enter-SingleInstance`, `Exit-SingleInstance`, `Test-MacropadCommandLine`, `Test-AhkMacropadRunning`. |

### Hotkeys and hotstrings

| File | What it holds |
| --- | --- |
| [`lib/Hotkeys.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Hotkeys.ps1) | `Hotkey` and `Hotstring` (definitions), `New-InputHook`, `Remove-InputHook`, `Test-HotkeyActions`, and the window-condition helpers (`Get-HotkeyContexts`, `Update-HotkeyContexts`). |
| [`lib/AhkSyntax.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/AhkSyntax.ps1) | Pure parsing of AutoHotkey text: `ConvertFrom-AhkSend` (Send strings), `ConvertFrom-AhkHotkey`, `ConvertFrom-AhkHotstring`, `Get-AhkVirtualKey`. It sends nothing. |
| [`lib/cs/InputHook.cs`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/cs/InputHook.cs) | `Macropad.InputHook`: the keyboard and mouse hook that matches hotkeys and hotstrings. See below. |
| [`lib/cs/ForegroundWatcher.cs`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/cs/ForegroundWatcher.cs) | `Macropad.ForegroundWatcher`: raises `Changed` when the active window or its title changes. |

### The libraries commands call

These are the ports of AutoHotkey's built-ins. They are documented with help blocks, and `powershell/docs/ahk-builtins.md` says which built-in each one stands in for ([`powershell/docs/ahk-builtins.md`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/docs/ahk-builtins.md)).

| File | What it holds |
| --- | --- |
| [`lib/Input.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Input.ps1) | The key-name table (`Get-VirtualKey`), chord parsing (`ConvertTo-KeyEvent`) and sending (`Send-Chord`, `Send-Key`, `Send-Click`), `Test-KeyPressed`. |
| [`lib/Send.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Send.ps1) | AutoHotkey-style sending: `Send-Ahk`, `Send-Text`, `Wait-Key`, `Test-KeyToggled`, `Set-LockKeyState`. |
| [`lib/WinTitle.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/WinTitle.ps1) | AutoHotkey's WinTitle: `ConvertFrom-WinTitle`, `Test-WindowMatch`, `Find-Window`, `Test-WindowActive`, `Get-WindowInfo`. |
| [`lib/Window.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Window.ps1) | Windows of a program, found by its exe name: `Get-ProcessWindow`, `Get-AppWindow`, `Set-ActiveWindow`, `Start-Program`, `Invoke-WindowActivation`. |
| [`lib/WindowOps.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/WindowOps.ps1) | Window and control actions: `Switch-Window`, `Wait-Window`, `Close-Window`, `Move-Window`, `Set-WindowState`, `Find-Control`, `Set-ControlText`, `Send-WindowMessage` and the rest. |
| [`lib/Screen.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Screen.ps1) | Pixels, image search, the mouse, tooltips: `Get-PixelColor`, `Find-Pixel`, `Find-Image`, `Move-Mouse`, `Show-ToolTip`. |
| [`lib/Sound.ps1`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/lib/Sound.ps1) | Volume and mute of the default playback device. |

### The C# helpers in `lib/cs`

`Interop.ps1` compiles all of them together, so a class in one can use a class in another.

| File | Class | What it does |
| --- | --- | --- |
| `Interop.cs` | `Macropad.Interop` | `Signature` (`0x4D504144`, "MPAD"): the tag on every key and mouse event the macropad injects. Hooks skip events that carry it. `Native.ps1` keeps a copy as `MacropadSignature`; `Send.Tests.ps1` fails if the two differ. |
| `Inject.cs` | `Inject`, `KeyInput` | `SendInput`, as one call for a whole chord. |
| `InputHook.cs` | `InputHook` | The hotkey and hotstring matcher. |
| `ForegroundWatcher.cs` | `ForegroundWatcher` | WinEvent hook for the active window and its title. |
| `WindowApi.cs` | `WindowApi` | Window queries and actions: titles, classes, process ids, rectangles, styles, messages, application ids. |
| `ScreenApi.cs` | `ScreenApi` | Screen capture, pixel and image search, cursor position. |
| `Audio.cs` | `Audio` | Volume and mute through the Core Audio COM interfaces. |

### The commands

`powershell/commands/` holds `helper.ps1`, `media.ps1`, `power.ps1`, `windows.ps1` and `custom/`. `main.ps1` dot-sources every `*.ps1` under it, then every one under `local/powershell/commands` (`Get-MacropadCommandFiles`), each sorted by path, so a new file needs no registration. A **command** is a function whose only parameter is `$Macro`. See [Adding a command](Adding-a-Command) and [Writing commands](Writing-Commands).

## Startup, step by step

```mermaid
flowchart TD
    A["launch.vbs"] --> B["main.ps1: dot-source lib, commands, config.ps1"]
    B --> C["Enter-SingleInstance, Test-AhkMacropadRunning"]
    C --> D["Get-MacropadConfig, Test-LayoutActions"]
    D --> E["New-Overlay, Select-Layer"]
    E --> F["New-TrayIcon"]
    F --> G["New-Engine"]
    G --> H["HotkeyWindow: HookFnKey, Register each macro key"]
    H --> I{"hotkeys or hotstrings in the layout?"}
    I -->|yes| J["Test-HotkeyActions, New-InputHook"]
    I -->|no| K["Application.Run"]
    J --> K
```

1. **`launch.vbs`** starts a hidden `powershell.exe` on `main.ps1` and returns.
2. **Load.** `main.ps1` sets `$ErrorActionPreference = 'Stop'` and its folder as the working directory, then dot-sources the libraries in a fixed order: `Native`, `Interop`, `Pump`, `Assets`, `Input`, `Model`, `Overlay`, `Window`, `Engine`, `Tray`, `Instance`, `AhkSyntax`, `Send`, `WinTitle`, `WindowOps`, `Hotkeys`, `Screen`, `Sound`, `ConfigJson`. The order matters: `Native` compiles the first C# and loads WinForms, and `Interop` needs it. Then it dot-sources every command file, then `config.ps1`.
3. **Hide the console.** `GetConsoleWindow` and `ShowWindow(SW_HIDE)`, for the case that the process has a console window.
4. **Single instance.** `Enter-SingleInstance` (see below). Then `Test-AhkMacropadRunning`: when an AutoHotkey process runs `ahk\main.ahk`, startup stops with `The AutoHotkey macropad is running. Exit it ...`, because its keyboard hook swallows F13 to F24 and ScrollLock, and `RegisterHotKey` does not fail against a hook, so this version would start with every key dead.
5. **Layout.** `Get-MacropadConfig` builds the `Layout`. `Test-LayoutActions` throws one error that lists every action that names no function (`Undefined macro action(s): ...`).
6. **Overlay.** `New-Overlay` builds the form (not shown) and loads every picture any selection can show, so a missing file fails now and not on the first Fn press. `Get-InitialLayerIndex` picks the default layer, or the first non-blank one, and `Select-Layer` selects it.
7. **Tray.** `New-TrayIcon` with **Reload** (sets `$global:MacropadExiting`, runs `launch.vbs` again, exits the loop) and **Exit** (sets it and exits the loop). `Application.add_ThreadException` sends any error a handler throws outside a macro to `Show-MacropadError`, so it does not reach the WinForms crash dialog.
8. **Engine.** `New-Engine` is given the layout and six scriptblocks (`GetSelected`, `SelectLayer`, `RunMacro`, `ShowOverlay`, `HideOverlay`, `OnError`). `$global:overlay.RunMacro` is set so that a click on the overlay goes through the same guard as a key.
9. **Keys.** `[Macropad.HotkeyWindow]::new()` makes the window, and `Register-LayoutHotkeys` hooks the Fn key (`HookFnKey`) and registers each macro key with `RegisterHotKey` and `MOD_NOREPEAT`, using the key's index as the hotkey id. It throws `Could not hook the Fn key ...` or `Could not register hotkey ...` when a call fails.
10. **Hotkeys and hotstrings.** When `Get-MacropadHotkeys` returns any, `Test-HotkeyActions` checks their actions and `New-InputHook` installs the hook. With none, no hook is installed.
11. **Run.** `$global:MacropadExiting = $false`, then `[System.Windows.Forms.Application]::Run()`: the message loop. Everything below happens in handlers on this one thread.
12. **Exit.** The `finally` block removes the input hook, disposes the hotkey window, hides and disposes the tray icon and calls `Exit-SingleInstance`. A startup error lands in the `catch`: a message box titled `Layered Macropad failed to start`, then `exit 1`.

Every scriptblock in `main.ps1` reads its state through `$global:` (`$global:overlay`, `$global:engine`, `$global:tray`). A handler can run nested inside a macro's pumped wait, where a plain name could resolve to a command's local variable, so the file never relies on a closure. Keep to that when you add a handler there.

## The Fn key

The Fn key (ScrollLock by default) is not registered with `RegisterHotKey`. A registered hotkey does not stop the key reaching the keyboard state, so Windows would still toggle Scroll Lock on every press. A low-level keyboard hook swallows the key instead:

- `Macropad.KeyHook` (`lib/Native.ps1`) installs a `WH_KEYBOARD_LL` hook on **its own thread with its own message loop**. A macro that keeps the main thread busy for seconds therefore cannot stall the keyboard for the rest of the system, and Windows never removes the hook for being slow.
- The hook returns `1` for the key, which swallows it, and posts `WM_HOOKKEY_DOWN` or `WM_HOOKKEY_UP` to the `HotkeyWindow`, which raises `FnDown` and `FnUp`. `Register-LayoutHotkeys` (called from `main.ps1`) wires them to `Invoke-EngineFn` and `Invoke-EngineFnRelease`.
- `KeyHook.Decide` posts nothing for auto-repeat, and counts a down more than 1500 ms after the last one as a new press even if no release was seen, because key-ups on another desktop (Win+L, a UAC prompt) never reach the hook.
- Events that carry the macropad's own signature (`MacropadSignature`) pass straight through, so `Set-LockKeyState` and `Send-Ahk` can use the same key.

The macro keys use `RegisterHotKey` with `MOD_NOREPEAT`: the hotkey's id is the key's 0-based index, and `HotkeyWindow.WndProc` raises `HotkeyPressed` with it, which calls `Invoke-EngineKey`.

## Layers and the engine

`Engine.ps1` is a small state machine that only calls the scriptblocks it was given. That is why `Engine.Tests.ps1` can drive it without WinForms.

| Function | What it does |
| --- | --- |
| `Invoke-EngineFn` | `Mode = 1`, then `ShowOverlay`. |
| `Invoke-EngineFnRelease` | `Mode = 0`, then `HideOverlay`. |
| `Invoke-EngineKey $Engine $Index` | Does nothing when the layout has no layers. In mode 1 it calls `SelectLayer $Index`. In mode 0 it finds the selected layer's macro at that index (and returns for a blank layer, a missing slot or an index past the end) and runs it through `Invoke-EngineMacro`. |

Layer and key indexes are **0-based** here (`$Layout.DefaultIndex = $Default - 1`); the AutoHotkey version counts from 1. `Select-Layer` returns `$false` for an index that is out of range or blank.

## Running a macro

`Invoke-EngineMacro` is the one way a macro runs: keys, clicks on the overlay, and the layout file's hotkeys and hotstrings all come through it.

1. **A macro already running drops the request.** `Engine.Busy` is set while a macro runs, including during its pumped waits, and a further request returns `$false` at once. Requests are dropped, not queued, so stale keys never replay into whatever window has the focus later.
2. **The command log.** With `OMB_E2E` and `OMB_E2E_DIR` set (the end-to-end test sets them), it appends `start <command>`, then `done <command>` or `failed <command>: <message>` to `commands.log`. Otherwise it writes nothing.
3. **`Invoke-Macro`** looks the action up and calls it with the macro. A string action is found with `Get-MacroFunction`, which accepts only a function (an alias such as `sleep` or `start` does not hide a command of that name, and the name is never taken as a wildcard) and throws `The command '<name>' is not defined.` otherwise. A scriptblock action is called as it is. The action receives the `Macro` object.
4. **An error** that is not the cancellation `Wait-Pump` throws on exit is reported through `OnError`: `Show-MacropadError` writes a line to `%TEMP%\LayeredMacropad.log` and shows a tray balloon (`Macro '<name>' failed`).
5. `Busy` is cleared in a `finally`, so a failing command never locks the engine.

### Waiting inside a command

A macro runs on the same thread as the overlay, the tray and the keys. A blocking `Start-Sleep` would freeze all of them, so commands use `Wait-Pump <ms>` (`lib/Pump.ps1`): it calls `Application.DoEvents()` every 10 ms until the time is up. When the macropad is exiting or reloading (`$global:MacropadExiting`), `Wait-Pump` throws an `OperationCanceledException`, which unwinds the waiting macro; `Invoke-EngineMacro` recognises it (`Test-MacroCancelled`) and does not report it as an error. `NoBlockingSleep.Tests.ps1` fails when `Start-Sleep` or `sleep <n>` appears anywhere under `commands` or `lib` except `Instance.ps1`.

## The overlay window

`Overlay.ps1` keeps the decision and the drawing apart.

**`Get-ButtonState $Layout $Selected $Index`** is a pure function. For one key and the selected layer it returns:

| Field | Meaning |
| --- | --- |
| `Macro` | The selected layer's macro on that key, or `$null`. |
| `Image` | The picture's path: the layer's icon set (or the macro's own set when `useMacroIcons` is on and the macro has one), in the state `Layer`, `Macro`, `Selected` or `SelectedMacro`, sized for the key by `Get-IconImage`. A key with no layer gets the empty frame (markers on and a macro there) or `blank.png`. |
| `Label` | `''` when `showLabels` is off; the layer's title when `useMacroIcons` is on; else the macro's name. |
| `ButtonTooltip`, `LabelTooltip` | The macro's name and description, or the layer's title. |
| `ButtonClick`, `LabelClick` | `'Macro'` or `'Layer'`: what a click on the icon or the label does. |

A click on an icon runs the macro when `iconAction` is `Macro`, when labels are off, or when `useMacroIcons` is on, and selects the layer otherwise. A click on a label selects the layer when `useMacroIcons` is on, and runs the macro otherwise. The AutoHotkey version applies the same rule in `OnMouseEvent`.

**`New-Overlay`** builds a `Macropad.OverlayForm` (borderless, topmost, not in the taskbar, `WS_EX_NOACTIVATE` and `WS_EX_TOOLWINDOW`, so a click or `Show` never takes the focus), with transparency key colour `RGB(1, 1, 1)`. For each key it makes a `Label` and a `PictureBox` at the rectangles that `Key.SetLabelledPosition` or `SetUnlabelledPosition` computed, sets each control's `Tag` to `@{ Overlay; Index; Kind }`, and gives all of them one shared click handler. It returns a plain object (`Form`, `Buttons`, `Labels`, `FnButton`, `FnLabel`, `ToolTip`, `Layout`, `Selected`, `RunMacro`).

**`Update-Overlay`** calls `Get-ButtonState` for every key and applies the result: image (from the `Get-CachedImage` cache, which loads each file once and throws `Image not found: <path>` for a missing one), text, label back colour and both tooltips. `Select-Layer` sets `Selected` and calls it.

**`Hide-Overlay`** hides the form, then switches the tooltip control off and on again. A tooltip is a window of its own, so hiding the form would leave a showing tip on the screen until its own 5 second delay ended; the comment above the function explains how this was checked and which end-to-end case (`E2eOverlayIcon`) proves it.

## Hotkeys and hotstrings

Hotkeys and hotstrings from the layout file (or built in PowerShell with the `Hotkey` and `Hotstring` functions, which `Get-MacropadHotkeys` can return) are matched by `Macropad.InputHook` (`lib/cs/InputHook.cs`), because Windows has no API that does what AutoHotkey's `Hotkey` and `Hotstring` do.

1. **Definitions.** `Import-MacropadHotkeys` turns each entry into a `Hotkey` or `Hotstring` object. `Hotkey` parses the spec with `ConvertFrom-AhkHotkey` (modifiers, the `*` wildcard, `~` pass-through, `Up`, and a custom combination `a & b`) and wraps the action in a `Macro` named after the spec. `Hotstring` parses `:options:abbreviation` with `ConvertFrom-AhkHotstring`; with the `X` option the replacement is an action, without it text.
2. **Checks.** `Test-HotkeyActions` throws for an action that names no function. `New-InputHook` throws `Hotkey '<spec>' uses macropad key '<key>'.` for a hotkey on the Fn key or a macro key, since it would starve the engine.
3. **Contexts.** `ifWinActive` and `ifWinNotActive` become numbered contexts (`Get-HotkeyContexts`). A `ForegroundWatcher` raises `Changed` when the active window or its title changes, and `Update-HotkeyContexts` tells the hook which contexts hold for that window with `SetContextActive`. This is the one place where the two versions differ in timing: this version notes the conditions when the window changes, where AutoHotkey checks when the key comes. The README's "Differences from the AutoHotkey version" section says so.
4. **The hook.** `InputHook` installs a keyboard hook and a mouse hook on a dedicated thread. Every decision is made in C# (`ProcessKey`, `ProcessMouse`, `ProcessHotstring`), which returns a `HookResult` (suppress the key, ids that fired, keys to send again, backspaces and text for a hotstring). Fired ids are posted to a window on the UI thread, which raises `Fired`; `New-InputHook`'s handler runs `Invoke-EngineMacro` on the definition's macro, so the busy guard and error reporting cover hotkeys too.
5. **Removal.** `Remove-InputHook` disposes the watcher and the hook; `main.ps1` calls it in its `finally`.

`InputHook.Tests.ps1` calls `ProcessKey` and `ProcessMouse` directly, so most of the matching is tested without installing a hook.

## Sending keys

Commands send keys as chords: `Send-Chord 'Ctrl+Shift+t'` (`lib/Input.ps1`). `ConvertTo-KeyEvent` turns the text into key events using the key-name table `$script:VirtualKeys` and the keyboard layout of the window in front, and `Inject.Send` sends the whole chord in one `SendInput` call. Sending in one call keeps the time modifiers are held short. `Send-Ahk` (`lib/Send.ps1`) takes AutoHotkey's `Send` syntax for people porting a command. Both tag their events with the macropad's signature, which is how the hooks tell them from a keyboard.

## Single instance and exit

- **A new launch replaces the old one.** `Enter-SingleInstance` reads `%TEMP%\LayeredMacropad.pid`. If it names another process whose command line is `-File <this main.ps1>` (`Test-MacropadCommandLine`), it stops that process and waits up to 3 seconds for it to go, then writes its own pid. The command line is checked because Windows reuses process ids, and an editor with `main.ps1` open must never be stopped.
- **Exit.** `Exit-SingleInstance` removes the pid file when it still holds this process's pid.
- **Reload** is the same path: the tray handler starts `launch.vbs` and ends the loop, and the new process replaces anything left.
- **Errors.** Macro errors go to `%TEMP%\LayeredMacropad.log`, which `Write-MacropadLog` rotates to `LayeredMacropad.log.old` once it passes 1 MB.

## Rules the code keeps

Several tests fail when one of these rules is broken, so it is worth knowing them before you change a library:

| Rule | Why | Test |
| --- | --- | --- |
| No `Start-Sleep` in `commands` or `lib` (except `Instance.ps1`). | A blocking wait freezes the overlay, Fn, the tray and every hotkey. | `NoBlockingSleep.Tests.ps1` |
| Image paths are built only in `lib/Assets.ps1`. | One place knows where `img` is. | `NoImageLiterals.Tests.ps1` |
| Every key name a command sends exists. | A typo only fails when the key is pressed. | `KeyNames.Tests.ps1` |
| Every function meant for commands has a help block, and every port of `ahk-builtins.md` has one. | The configurator's Commands tab and `Get-Help` read them. | `HelpBlocks.Tests.ps1`, `BuiltinMap.Tests.ps1` |
| `MacropadSignature` in `Native.ps1` equals `Interop.Signature`. | The hooks skip the macropad's own events by it. | `Send.Tests.ps1` |
| Scriptblocks in `main.ps1` read state through `$global:`. | A nested handler can see a command's local variable. | read from the comment at the top of `main.ps1` |
| The model's functions take the same arguments as the AutoHotkey classes. | One layout file, two readers. | `Config.Tests.ps1` (its `Integration` case compares the two loaders), `ConfigJson.Tests.ps1`, `Model.Tests.ps1` |

## Where to change what

| You want to | Look at |
| --- | --- |
| Add a command | [Adding a command](Adding-a-Command): `powershell/commands/` |
| Add a field to `config.json` | [Adding a layout option](Adding-a-Layout-Option): `ConfigJson.ps1`, `Model.ps1` (`Layout`) |
| Change which picture, text or click a key gets | `Get-ButtonState` in `lib/Overlay.ps1` |
| Change the overlay window | `New-Overlay`, `Hide-Overlay` in `lib/Overlay.ps1`; `OverlayForm` in `lib/Native.ps1` |
| Change what Fn does | `lib/Engine.ps1` (`Invoke-EngineFn`, `Invoke-EngineFnRelease`) and `KeyHook` in `lib/Native.ps1` |
| Change how a macro runs or what a failure shows | `Invoke-EngineMacro`, `Invoke-Macro` in `lib/Engine.ps1`; `Show-MacropadError` in `lib/Tray.ps1` |
| Change hotkey or hotstring matching | `lib/cs/InputHook.cs`, with `lib/Hotkeys.ps1` and `lib/AhkSyntax.ps1` for the parsing |
| Add a helper that commands can call | A new function with a help block in the matching `lib` file (and its entry in `HelpBlocks.Tests.ps1`'s `$MustHave` list), or in `commands/helper.ps1` |
| Add a Win32 call | `lib/Native.ps1` for the calls the engine needs, or a class in `lib/cs` (the whole folder is compiled together) |
| Change where the layout or commands are read from | `Get-MacropadConfigPath`, `Get-MacropadCommandFiles` in `lib/ConfigJson.ps1` |

## How it is tested

Each library has a test file of the same name in `powershell/tests/` (`Engine.Tests.ps1` for `Engine.ps1`, `Overlay.Tests.ps1`, `Instance.Tests.ps1`, `Tray.Tests.ps1`, `Pump.Tests.ps1`, `Hotkeys.Tests.ps1`, `InputHook.Tests.ps1`, `Model.Tests.ps1`, `ConfigJson.Tests.ps1`, `Input.Tests.ps1`, `Send.Tests.ps1`, `Screen.Tests.ps1`, `Sound.Tests.ps1`, `WinTitle.Tests.ps1`, `Window.Tests.ps1`, `WindowOps.Tests.ps1` and the others). The libraries are written so that this works: the engine takes scriptblocks, `Get-ButtonState` takes plain values, and the system calls sit behind small functions that the source marks as seams for tests (`Test-VirtualKeyDown` in `Send.ps1`, `Invoke-KeyInjection` in `Input.ps1`), which tests replace with `Mock`. The tests that need a desktop carry the tag `Integration`; the end-to-end test starts the real script. How to run each, with the photosensitivity warning, is in [Testing](Testing#running-the-tests). For the AutoHotkey side of the shared tests, see [How the AutoHotkey version works](How-the-AutoHotkey-Version-Works#how-it-is-tested).
