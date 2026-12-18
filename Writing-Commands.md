This page shows how to write your own commands, in AutoHotkey and in PowerShell, keep them in `local/` so that git never sees them, put them on a key, and test them. A command is a function that a key of your layout runs. The [shared commands](Commands) are written the same way.

To add a command to the repository for everyone, see [Adding a command](Adding-a-Command) instead. [Your own files](Your-Own-Files) describes everything else in `local/`.

## The short version

1. Write the function in `local/ahk/` and in `local/powershell/commands/`, with the **same name** in both. A function with one parameter, the macro, is a command.
2. Name it as an `action` in `local/config.json`, or in the configurator's **Macros** tab. (`local/config.json` is explained in the [Layout file](Layout-File).)
3. Run `node scripts/validate-config.mjs`. It lists every action that one of the versions lacks.
4. Start the macropad.

You may write only one of the two languages if you run only one version, but the validator then reports the other as missing, and the other version refuses to start with a layout that names the command (`Undefined macro action(s): ...`). The configurator's **Commands** tab shows the two files of a command side by side and writes both when you add a command.

## Where your commands go

| Version | Where | How it is found |
| --- | --- | --- |
| AutoHotkey | `local/ahk/commands.ahk` | `ahk/config.ahk` ends its list of command files with `#Include *i ..\local\ahk\commands.ahk`; the `*i` skips it when the file is missing. `commands.ahk` is a hub: it holds `#Include` lines for your other files in `local/ahk/`. A relative `#Include` there is relative to `local/ahk/`. |
| PowerShell | `local/powershell/commands/*.ps1` | `main.ps1` loads every `.ps1` file under `powershell/commands/` and then under `local/powershell/commands/`, sub-folders included, in the order of their full names (`Get-MacropadCommandFiles` in `powershell/lib/ConfigJson.ps1`). No list to keep. |

Your tests go in `local/powershell/tests/*.Tests.ps1`, and `local/config.json` is your layout.

Two things to know about names:

- The layout's `action` finds a command by its name, so the name must be unique across the shared files and yours. AutoHotkey stops on a name defined twice. The configurator refuses a name that either language already defines, and one that AutoHotkey itself uses (`reservedNames.ts`: its reserved words such as `if` or `return`, and its built-in functions such as `Send` or `Sleep`), because a command with such a name would hide the built-in for every other command.
- A name starts with a letter or `_` and uses letters, digits and `_`.

## What the macro parameter holds

Every command is called with one argument, the macro that ran it. It comes from the entry in the layout file, so a command can use what you wrote there:

| In the layout file | AutoHotkey | PowerShell |
| --- | --- | --- |
| `action` | `Macro.action` (the function itself) | `$Macro.Action` |
| `name` | `Macro.name` | `$Macro.Name` |
| `description` | `Macro.description` (`""` when there is none) | `$Macro.Description` |
| `icon` | `Macro.icon` (an icon object, or `""`) | `$Macro.Icon` (an icon object, or `$null`) |

(`ahk/lib/macro.ahk` and `Macro` in `powershell/lib/Model.ps1`.)

A command run by a hotkey or a hotstring gets a macro too. Its `name` is the hotkey or hotstring text, and its `description` is the entry's `description` in the AutoHotkey version and empty in the PowerShell version.

The shared command `SshMacroName` shows the use: the macro's name is the PuTTY session to open, so one command serves many keys. The macropad does not use what a command returns. In the PowerShell version a command that throws does not stop the macropad: the error appears as a tray balloon (`Macro '<name>' failed`) and is appended to `%TEMP%\LayeredMacropad.log`, and while one macro or hotkey runs, further ones are dropped.

## Example 1: a command that uses the macro

A command that shows a message box with the macro's description as its text and `Hello from <name>` as its title.

AutoHotkey, in `local/ahk/greetings.ahk`:

```autohotkey
#Requires AutoHotkey v2.0

/**
 * Shows the macro's description in a box titled with its name.
 * @param {Macro} Macro - The macro of the key that was pressed.
 */
SayHello(Macro)
{
    MsgBox(Macro.description, "Hello from " Macro.name)
}
```

and one line in `local/ahk/commands.ahk` (the configurator's **New file** adds it for you):

```autohotkey
#Include greetings.ahk
```

PowerShell, in `local/powershell/commands/greetings.ps1`:

```powershell
<#
.SYNOPSIS
Shows the macro's description in a box titled with its name.
.PARAMETER Macro
The macro of the key that was pressed.
#>
function SayHello {
    param($Macro)
    Show-MessageBox $Macro.Description "Hello from $($Macro.Name)"
}
```

In the layout file:

```json
{ "action": "SayHello", "name": "Ada", "description": "Nice to see you" }
```

`Show-MessageBox` is AutoHotkey's `MsgBox` for PowerShell, from `powershell/commands/helper.ps1`.

## Example 2: open or switch to a program

The shared helper `ActivateOrOpen` brings a program's window forward, or starts the program when it has none, and a second press steps through the program's windows. The first parameter differs between the versions: AutoHotkey takes a WinTitle, PowerShell the program's exe name.

```autohotkey
OpenNotepad(Macro)
{
    ActivateOrOpen("ahk_exe notepad.exe", "notepad")
}
```

```powershell
function OpenNotepad {
    param($Macro)
    ActivateOrOpen 'notepad.exe' 'notepad'
}
```

The other helpers are in [Commands](Commands#helper-functions-in-the-command-files): `Open`, `EnsureActiveOrOpen` (returns whether the window is active, so you can send keys only then), `ActivateOrOpenApp` for Store apps such as Calculator, `RunPythonScript`, `RunPowerShellScript` and `RunBatchScript`. The shared command files (`ahk/commands/custom/examples.ahk` and `powershell/commands/custom/examples.ps1`) are written to be copied from.

## Example 3: send keys

A command that presses Ctrl+Shift+T.

```autohotkey
ReopenTab(Macro)
{
    Send("^+t")
}
```

```powershell
function ReopenTab {
    param($Macro)
    Send-Chord 'Ctrl+Shift+t'
}
```

PowerShell has two ways to send keys. `Send-Chord` takes key names joined by `+` (the names are in the help of `Send-Chord`, in `powershell/lib/Input.ps1`) and is what the shared commands use. `Send-Ahk` takes AutoHotkey's `Send` syntax (`Send-Ahk '^+t'`, `Send-Ahk '{Tab 3}{Enter}'`), for a command you are porting from AutoHotkey. `Send-Text` types text as it is.

## What a PowerShell command can call

The functions below are the PowerShell versions of AutoHotkey built-ins. [powershell/docs/ahk-builtins.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/docs/ahk-builtins.md) maps every AutoHotkey built-in to its PowerShell equivalent: a port in `powershell/`, something PowerShell or .NET already does, or the reason it is not ported. The table is data that the tests read (`powershell/tests/BuiltinMap.Tests.ps1`), so it is kept in the repository.

Port functions use PowerShell Verb-Noun names, because AutoHotkey's names would collide with command functions (`Shutdown`) and PowerShell's own aliases (`sleep`).

| File | Ports |
| --- | --- |
| `lib/Send.ps1` | `Send-Ahk`, `Send-Text`, `Wait-Key`, `Test-KeyToggled`, `Set-LockKeyState` |
| `lib/Input.ps1` | `Send-Chord`, `Send-Key`, `Send-Click`, `Test-KeyPressed` |
| `lib/Pump.ps1` | `Wait-Pump` (use it instead of `Start-Sleep` in commands) |
| `lib/WinTitle.ps1` | `Find-Window`, `Test-WindowActive`, `Get-WindowInfo` |
| `lib/WindowOps.ps1` | `Switch-Window`, `Wait-Window`, `Wait-WindowClose`, `Close-Window`, `Set-WindowState`, `Get-WindowState`, `Move-Window`, `Get-WindowRect`, `Set-WindowTopmost`, `Set-WindowTransparency`, `Get-WindowStyle`, `Set-WindowStyle`, `Find-Control`, `Get-ControlText`, `Set-ControlText`, `Send-WindowMessage`, `Invoke-ControlClick`, `Send-ControlKeys` |
| `lib/Hotkeys.ps1` | `Hotkey`, `Hotstring` |
| `lib/Screen.ps1` | `Get-PixelColor`, `Find-Pixel`, `Find-Image`, `Move-Mouse`, `Get-MousePosition`, `Show-ToolTip`, `Hide-ToolTip` |
| `lib/Sound.ps1` | `Get-SoundVolume`, `Set-SoundVolume`, `Get-SoundMute`, `Set-SoundMute`, `Switch-SoundMute` |
| `lib/Window.ps1` | what the shared commands use to start programs and bring windows forward: `Start-Program`, `Get-ProcessWindow`, `Wait-ProcessWindow`, `Set-ActiveWindow`, `Invoke-WindowActivation`, `Get-AppWindow`, `Select-WindowToActivate` |

The ones you need most often:

| In AutoHotkey | In PowerShell |
| --- | --- |
| `Send("^+t")` | `Send-Chord 'Ctrl+Shift+t'`, or `Send-Ahk '^+t'` |
| `SendText("hello")` | `Send-Text 'hello'` |
| `Sleep(1000)` | `Wait-Pump 1000`. Do not use `Start-Sleep` in a command: `Wait-Pump` keeps the macropad responsive while it waits and throws when the macropad is exiting. |
| `Run("notepad")` | `Start-Program 'notepad'` (or `Start-Process`) |
| `WinExist(title)` | `Find-Window 'ahk_exe chrome.exe'` (`-All` for every match) |
| `WinActive(title)` | `Test-WindowActive 'ahk_exe chrome.exe'` |
| `WinActivate(title)` | `Switch-Window` |
| `WinWait(title)` | `Wait-Window` |
| `WinClose(title)` | `Close-Window` |
| `KeyWait("F1")` | `Wait-Key` |
| `Click()` | `Send-Click` |
| `MsgBox(text, title)` | `Show-MessageBox $text $title` |

Window functions take an AutoHotkey WinTitle such as `'ahk_exe chrome.exe'` or `'Untitled - Notepad ahk_class Notepad'`. `Find-Window`, `Test-WindowActive`, `Get-WindowInfo` and the rest are documented by help blocks, so `Get-Help <name> -Full` works once the functions are loaded, and the configurator's **Commands** tab shows them.

## Hotkeys and hotstrings

Hotkeys and hotstrings are defined in the layout file, not in a command file. A hotkey, or a hotstring with the `X` option, runs a command: the same functions you wrote above. A hotstring with a `replacement` types text and needs no command.

```json
"hotkeys": [
  { "hotkey": "^!e", "action": "OpenFileExplorer" },
  { "hotkey": "^+d", "action": "VsCodeDebug", "ifWinActive": "ahk_exe Code.exe" }
],
"hotstrings": [
  { "hotstring": "::btw", "replacement": "by the way" },
  { "hotstring": ":X:now", "action": "SayHello" }
]
```

The [Layout file](Layout-File#hotkeys) lists every option, the hotkey syntax and the hotstring options, and says which behave differently in the two versions. In PowerShell code the same definitions can be built with `Hotkey` and `Hotstring` from `powershell/lib/Hotkeys.ps1`, which also accept a scriptblock as the action.

## Doc blocks the configurator reads

The configurator's **Commands** tab reads the comment above each function, to list the command with a description, show its parameters and show the block when you hover the name. Both forms are optional. Without one, the command is listed with no description.

A command is a function with exactly **one parameter, named `Macro`** (in any case). A function with other parameters is a helper, not a command.

**AutoHotkey:** a `/** ... */` block on the lines directly above the function, with no blank line between. A `;` comment above is not read. The function's name and its `(` must start the line:

```autohotkey
/**
 * Types a greeting for a name. The text above the first tag is the summary.
 * @description More text for the summary, when it does not fit above.
 * @param {String} Name - Who the greeting is for.
 * @param {String} [Greeting="Hello"] - The word to start with.
 * @returns {Boolean} True when the greeting was typed.
 * @example SendGreeting("Sam")
 */
SendGreeting(Name, Greeting := "Hello")
{
    SendText(Greeting ", " Name)
    return true
}
```

The tags that are read are `@description`, `@param {Type} name - text`, `@returns` (or `@return`) and `@example`. A `@param` for a name the function does not declare is dropped.

**PowerShell:** a `<# ... #>` help block directly above the function, with the keywords `.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER <Name>`, `.OUTPUTS` and `.EXAMPLE` (as many `.EXAMPLE` as you like). The same blocks are what `Get-Help` reads. A `.PARAMETER` line must give the parameter's name as the function declares it.

```powershell
<#
.SYNOPSIS
Types a greeting for a name.
.PARAMETER Name
Who the greeting is for.
.EXAMPLE
Send-Greeting 'Sam'
#>
function Send-Greeting {
    param([string]$Name)
    Send-Text "Hello, $Name"
}
```

In PowerShell, a run of `#` lines directly above the function also counts: it shows on hover but is not a full block. A function with a help block is listed under "Functions to call" in the right panel; a command (one parameter, `Macro`) is never listed there, block or not, and a command in another command file is listed under "Commands in other files".

A new command made in the **Commands** tab starts from a template: in AutoHotkey a `/** */` block with your description and an `@param {Macro} Macro` line, in PowerShell a `#` line with the description and `param($Macro)`.

## Testing your commands

The AutoHotkey commands have no unit tests; the shared ones are covered by the [end-to-end test](Testing#the-end-to-end-test), which does not load anything from `local/`. Try one of yours by putting it on a key and pressing it.

For PowerShell commands, put Pester tests in `local/powershell/tests/<Name>.Tests.ps1`. `powershell\tests\run.ps1` runs that folder after its own tests, when it exists. The tests are in the repository only: a folder that the configurator set up has no `tests/`, and no `run.ps1`. They need Pester 6.2.0 or newer (`Install-Module Pester -MinimumVersion 6.2.0 -Scope CurrentUser -Force -SkipPublisherCheck`).

> [!WARNING]
> **Photosensitivity warning.** Running the test suites opens, moves and closes windows in quick succession, which makes the screen flash and flicker, also with `-ExcludeTag Integration`. If you have photosensitive epilepsy, or flashing affects you, do not watch the screen while they run: look away, switch the monitor off, or let CI run them. [Testing](Testing) says which suites do it.

A test loads the libraries and the command files, then **mocks** every function that would start a program, press a key or move a window, so that the test checks what your command asked for and does nothing to your desktop. This is `local/powershell/tests/Greetings.Tests.ps1` for the three examples above:

```powershell
BeforeAll {
    $root = Split-Path (Split-Path (Split-Path $PSScriptRoot -Parent) -Parent) -Parent
    $ps = Join-Path $root 'powershell'
    foreach ($f in 'Native', 'Interop', 'Pump', 'Assets', 'Input', 'Model', 'Overlay', 'Window', 'Engine', 'AhkSyntax', 'WinTitle', 'ConfigJson') { . "$ps\lib\$f.ps1" }
    Get-MacropadCommandFiles | ForEach-Object { . $_ }
}
Describe 'my commands' {
    It 'SayHello shows the description under a title with the name' {
        Mock Show-MessageBox {}
        SayHello (Macro 'SayHello' 'Ada' 'Nice to see you')
        Should -Invoke Show-MessageBox -Times 1 -Exactly -ParameterFilter { $Text -eq 'Nice to see you' -and $Title -eq 'Hello from Ada' }
    }
    It 'OpenNotepad activates Notepad or starts it' {
        Mock ActivateOrOpen {}
        OpenNotepad $null
        Should -Invoke ActivateOrOpen -Times 1 -Exactly -ParameterFilter { $Exe -eq 'notepad.exe' -and $Program -eq 'notepad' }
    }
    It 'ReopenTab presses Ctrl+Shift+T' {
        Mock Send-Chord {}
        ReopenTab $null
        Should -Invoke Send-Chord -Times 1 -Exactly -ParameterFilter { $Chord -eq 'Ctrl+Shift+t' }
    }
}
```

- `Macro 'SayHello' 'Ada' 'Nice to see you'` builds a macro with the DSL of `powershell/lib/Model.ps1` (action, name, description). A command that ignores its macro can be called with `$null`.
- The functions to mock are the seams the shared tests mock too: `Start-Program`, `Set-ActiveWindow`, `Wait-Pump`, `Find-Window`, `Test-WindowActive`, `Send-Chord`, `Show-MessageBox`, and the helpers such as `ActivateOrOpen`. `powershell/tests/Ssh.Tests.ps1` is a short example of a whole command file tested this way.
- Run the tests from the root of your copy of the repository: `powershell -NoProfile -File powershell\tests\run.ps1 -ExcludeTag Integration`. To run only yours, use `Invoke-Pester -Path local\powershell\tests` in a shell where Pester 6.2.0 or newer is loaded.

A check you get for free is the validator: `node scripts/validate-config.mjs` reads `local/ahk/` and `local/powershell/commands/` and reports every action of your layout that one of the versions does not define.

## Keeping your commands private

`local/` is ignored by git, so hosts, paths and accounts in your commands never reach the repository. `local/denylist.txt` lists strings that must never be committed; [Development](Development#keeping-private-details-out-of-git) has the git hooks that enforce it.

## Adding a command for everyone

A command that belongs in the repository goes in `ahk/commands/` and `powershell/commands/` with doc blocks, tests and an end-to-end case, and a name in the configurator's dictionary. [Adding a command](Adding-a-Command) has the steps.
