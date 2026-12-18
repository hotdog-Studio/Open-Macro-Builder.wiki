This page is the checklist for adding a shared command to the project: a command that ships in `ahk/commands/` and `powershell/commands/`, not one of your own in `local/` (for that, see [Writing commands](Writing-Commands)). It lists every file to touch, in order, and the tests that fail when a step is missed. [CONTRIBUTING.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CONTRIBUTING.md) has the short rule: both versions stay in step, and the change comes with a test.

## What a command is

A command is a function that takes the macro as its only parameter and has the same name in both versions. The layout file's `action` names it (`"action": "VsCodeToggleSidebar"`), and a key runs it with the `Macro` object that the layout built.

The tests find commands by reading the files, not by a list:

- In AutoHotkey, a function whose definition starts in column 1 as `Name(Macro)`. The parity test reads lines that match `^(\w+)\s*\(`.
- In PowerShell, a function whose only parameter is `$Macro`.

So the parameter has to be named `Macro` in both, or the tests do not see the function as a command.

## The worked example

`VsCodeToggleSidebar` is a small command that exists today. This is the whole of it.

AutoHotkey, in `ahk/commands/custom/vscode.ahk`:

```autohotkey
/**
 * Shows or hides the sidebar (Ctrl+B).
 * @param {Macro} Macro - The macro object (not used in this function).
 */
VsCodeToggleSidebar(Macro) {
    Send("{Ctrl Down}b{Ctrl Up}")
}
```

PowerShell, in `powershell/commands/custom/vscode.ps1`:

```powershell
function VsCodeToggleSidebar { param($Macro) Send-Chord 'Ctrl+b' }
```

And its end-to-end case, the name `'VsCodeToggleSidebar'` in a `foreach` list in `powershell/tests/helpers/EndToEndCases.ps1`:

```powershell
foreach ($c in 'VsCodeToggleBottomPanel', 'VsCodeToggleSidebar', 'VsCodeCloseEditor', ...) { @{ Command = $c; File = 'custom\vscode' } }
```

The rest of this page says where each of those three pieces comes from and what else a new command needs.

## The checklist

### 1. Pick the name and the file

- Use a name that is not already a command in either version and that AutoHotkey does not use itself. The configurator refuses a command called after one of AutoHotkey's reserved words or built-in functions (`configurator/src/core/commands/reservedNames.ts`): a command with such a name hides the built-in for every other command or does not load. AutoHotkey also stops on a name defined twice, so a name in `local/` that a shared command takes later breaks the folders of people who use it.
- Choose the file by what the command does: `helper.ahk` and `helper.ps1` are for the functions other commands call, `media`, `power` and `windows` for the core commands, `custom/chrome`, `custom/vscode` and the others for an application's commands. The file has the same path and name in both folders (`ahk/commands/custom/vscode.ahk`, `powershell/commands/custom/vscode.ps1`). The configurator's Commands tab pairs the two files by that name.
- A new file is only needed for a new group. Step 6 covers it.

### 2. Write the AutoHotkey command

Add it to `ahk/commands/<file>.ahk`, with a doc block directly above it:

```autohotkey
/**
 * Says in one sentence what the command does, with the key in brackets when it sends one (Ctrl+B).
 * @param {Macro} Macro - The macro object (not used in this function).
 */
NewCommand(Macro) {
    Send("{Ctrl Down}b{Ctrl Up}")
}
```

- The block starts with `/**` (not `/*`) and ends on the line directly above the function, with no blank line. The Commands tab reads it as the command's description. `repoDocs.test.ts` (in `configurator/src/core/commands/`) fails for an AutoHotkey command whose block is missing, cut off from the function, or has no summary.
- Write the first sentence for a reader who does not know the program: what happens, not how.
- Send keys as `Send("{Ctrl Down}b{Ctrl Up}")`. Both versions' key presses are compared in step 7, so a modifier held around a key is the form the comparison reads best.
- Wait with `Sleep` where AutoHotkey needs it (`Sleep 100`). The PowerShell twin waits with `Wait-Pump`.
- Call the helpers (`ActivateOrOpen`, `Open`, `EnsureActiveOrOpen` and `ActivateOrOpenApp` in `helper.ahk`, `ActivateOrOpenChrome` in `custom/chrome.ahk` and `LoadPuttySession` in `custom/ssh.ahk`) to open or activate a program. Do not write the window logic again.

### 3. Write the PowerShell command

Add it to `powershell/commands/<same file>.ps1`:

```powershell
function NewCommand { param($Macro) Send-Chord 'Ctrl+b' }
```

- The sole parameter is `$Macro`. Use the ports in `lib/` (`Send-Chord`, `Send-Key`, `Send-Text`, `ActivateOrOpen`, `Start-Program`, `Wait-Pump` and the rest; `powershell/docs/ahk-builtins.md` maps each AutoHotkey built-in to its port).
- Never use `Start-Sleep`: it freezes the overlay and every key while it waits. `Wait-Pump <milliseconds>` keeps them working. `NoBlockingSleep.Tests.ps1` fails on `Start-Sleep` in `commands` or `lib`.
- Key names must exist. `Send-Chord` takes names joined by `+` (`'Ctrl+Shift+t'`; the list is in `Send-Chord`'s help block). `KeyNames.Tests.ps1` reads every literal `Send-Chord`, `Send-Key` and `Send-Ahk` argument under `commands` and fails on a name the library does not know.
- **Documentation.** Leave the PowerShell command bare and the Commands tab shows its AutoHotkey twin's description. If the PowerShell version needs its own wording, put `#` lines directly above the function, and make them say what the command does. A note about how it works goes on lines of its own with a blank line above and below it, which keeps it out of the description (the commit `fac0b0e` moved such notes for this reason). A help block (`<# .SYNOPSIS ... #>`) is for functions other commands call, not for commands: a command is never listed under "Functions to call".

### 4. Keep the two in step

For the same command, both versions should do the same thing for the person. Where they cannot (a program that only one version can start, a Windows call that has no AutoHotkey form), say so in the doc block and in the comment above the PowerShell function. [Commands](Commands#helper-functions-in-the-command-files) lists the known differences between the helpers.

### 5. Put it on a key (optional)

The example `config.json` holds the layout most people start from. Add the command only if it belongs in that starting layout:

```json
{ "action": "NewCommand", "name": "Sidebar", "description": "Show or hide the sidebar" }
```

Then run `node scripts/validate-config.mjs config.json`. It checks every action of the example layout exists in `ahk/commands` and in `powershell/commands`, which is the check that catches a name spelt differently in the two languages. `Config.Tests.ps1` (`references only defined command functions`) checks the same in PowerShell.

### 6. A new file instead of a new function

If the command starts a new group, make the file in both folders and then:

1. **AutoHotkey must include it.** Add `#Include commands\custom\yourfile.ahk` to `ahk/config.ahk`, in the "Custom Commands" or "Commands" block. AutoHotkey loads only what is included. PowerShell needs nothing: `main.ps1` loads every `*.ps1` under `powershell/commands` (`Get-MacropadCommandFiles`).
2. **`Commands.Tests.ps1`** has two `It` blocks that read the AutoHotkey files by name (`defines every core AHK command function` and `defines every custom AHK command function`). Add your file to the list in the one that fits, so the test checks that each AutoHotkey function has a PowerShell twin.
3. **`ChordParity.Tests.ps1`** has a `$Pairs` list of file pairs. Add an entry (`Name`, `Ahk`, `Ps`, `Skip`) for the new pair. Its comment says why: a new command in a pair must be compared or skipped with a reason, and the test fails on a file that is not listed.
4. **`EndToEndCases.ps1`** names the file of each case (`File = 'custom\yourfile'`); that is the pair name without the extension.
5. **Setting up and updating.** Nothing to register: the configurator's starter copies every file under `ahk/`, `powershell/` and `img/` except those in a `tests` or `local` folder (`isStarterFile` in `configurator/scripts/starter.mjs`), and an update adds the `#Include` line for a new command file to a person's `ahk/config.ahk` and takes out the line of a removed one (`configurator/src/core/update/includeList.ts`). See [Updating the scripts](Updating-the-Scripts).

### 7. Add a test that would have caught it

CONTRIBUTING asks for a test with every change. For a command:

- **The keys it sends (PowerShell).** `powershell/tests/Commands.Tests.ps1` has `It` blocks that mock `Send-Chord` and `Send-Key` and call the command with `$null`:

  ```powershell
  It 'VsCodeSplitPanel' { VsCodeSplitPanel $null; Should -Invoke Send-Chord -ParameterFilter { $Chord -eq 'Ctrl+\' } }
  ```

  Chrome's commands are in `Chrome.Tests.ps1`, the helpers in `Helpers.Tests.ps1`, power commands in `Power.Tests.ps1`, SSH in `Ssh.Tests.ps1`. Put a new command's test in the file for its area.
- **Both versions press the same keys.** `ChordParity.Tests.ps1` does this for you when the command is one key chord in both languages: it reads the `Send` string from the `.ahk` file and the chord from the `.ps1` file, turns both into key taps and compares them. Nothing to write. When a command is not one chord in both (it starts a program, sends twice with a pause, branches), the test fails with `<name> is not one chord in both languages and is not in the Skip list`; add the name to the pair's `Skip` table with the reason. It also fails for a name left in `Skip` that has become a plain chord.
- **A function with system calls that cannot run in a test** (restart, sleep) is held to the same calls in both languages by `AhkSource.Tests.ps1`. Read its header before adding one.

### 8. The end-to-end case

The end-to-end test starts the real macropad, presses the command's key and checks the result. CI fails a shared command that has neither a case nor an exclusion. The accounting is in `EndToEnd.Tests.ps1` (`covers every command of the shared command files, runs it where it can, or excludes it with a reason`), and its message is `<name> (<file>) has no case and is not excluded`.

Add a case to `Get-E2eCases` in `powershell/tests/helpers/EndToEndCases.ps1`. The file's header documents every field. For a command that is one key chord, a line is enough:

```powershell
@{ Command = 'NewCommand'; File = 'custom\vscode' }
```

With no `Chords` field, the test presses the key and checks that the stand-in window in front received exactly the taps of the PowerShell twin's chord. Add `Covers = '...'` to say what the case proves. Other kinds of case:

| Kind | When | Example in the file |
| --- | --- | --- |
| `Chord` (the default) | The command sends keys to the window in front. `Chords` and `Source` give the keys when they are not the PowerShell twin's. `From = 'B'` starts with another window active. | `ChromeOpenExtensions` |
| `Watch` | Windows acts on the key before any window gets it (media keys), so a low-level hook watches for it. | `PlayPause` |
| `Custom` | Anything else: an opened program, a message box, a moved window. `Arrange` and `Assert` scriptblocks say what to set up and what to check. | `SshMacroName`, `NextWindow` |

A command that cannot run in a test (it locks the PC, shuts it down) goes into `Get-E2eExclusions` in the same file, with the reason, as `TurnMonitorsOff`, `Lock`, `WinSleep`, `Hibernate`, `Restart` and `Shutdown` do. A command that only one version has goes into `Get-E2eOneLanguageCommands`, with the reason; it is empty today. A case that only one version can run says `Only = 'ahk'` or `'ps'` and a `Why`. A case that needs something a machine may lack (a second monitor) says `Needs = @{ Why = ...; Met = { ... } }`.

### 9. The configurator needs no change

The Commands tab reads the files in `ahk/commands` and `powershell/commands`, so the new command appears in its list with its description, and in the list of commands in the Macros tab, without a change to the configurator's code. The tabs build their lists from the files the configurator scans (`configurator/src/core/languages`), and the description and hover text from `configurator/src/core/commands/dictionary.ts`.

Check by hand when the command is new: open the folder in the configurator (see [Configurator](Configurator)), open the Commands tab, find the command in each language and read its description.

One thing can need a change. `configurator/src/core/commands/repoDocs.test.ts` pins the list of documented helper functions and their count for the real scripts (for example `'ActivateOrOpen', 'Open', 'EnsureActiveOrOpen', ...` and `66` help blocks, 64 of them functions to call). A new **command** does not change them. A new documented **helper** does: see "Adding a helper instead of a command" below.

### 10. Document and describe the change

- Add a line under **Unreleased** in [CHANGELOG.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CHANGELOG.md) if a person would notice (a new command is). The release job reads that file.
- Add the command to the [Commands](Commands) page of this wiki, in the section for its file.
- If the command's behaviour differs between the versions, add it to the differences in [`powershell/README.md`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/README.md#differences-from-the-autohotkey-version).
- Commit with a [Conventional Commits](https://www.conventionalcommits.org/) subject that says what is now true, for example `feat: VsCodeToggleSidebar shows or hides the sidebar in both versions`.

## Which tests to run

> [!WARNING]
> **Photosensitivity warning.** The PowerShell tests open, move and close windows in quick succession, which makes the screen flash and flicker, and the end-to-end test flashes more. If you have photosensitive epilepsy, or flashing affects you, do not watch the screen while they run: look away, switch the monitor off, or let CI run them.

From the repository root:

| What you changed | Run |
| --- | --- |
| Any command | `node scripts/validate-config.mjs config.json` (no Windows needed) |
| Any command | `powershell -NoProfile -File powershell\tests\run.ps1 -ExcludeTag Integration` (the unit tests: command tests, parity, key names, help blocks, no blocking sleep, and the load test of `main.ahk`, which skips itself without AutoHotkey) |
| A command that sends keys, or a new pair | `powershell -NoProfile -File powershell\tests\run.ps1` (adds the Integration tests, which send real keys and compare the two layout loaders) |
| A command with an end-to-end case | `powershell -NoProfile -File powershell\tests\run.ps1 -EndToEnd -Case 'NewCommand'` (takes your keyboard, mouse and screen; `-Case` is a regular expression on the case name) |
| The configurator's reading of the scripts | `npm test` in `configurator/` |

The accounting tests that fail on a command with no case run only with `-EndToEnd`: the plain run does not run them, CI does. Run them before you push; [Testing](Testing#the-end-to-end-test) says what the run needs.

## Adding a helper instead of a command

A helper is a function other commands call, such as `ActivateOrOpen`. It does not take `$Macro`, so it is not a command, but it is documented, and the tests that read documentation notice it:

1. **AutoHotkey.** Write it in `helper.ahk` (or the file of the group) with a doc block that has `@param` for each parameter and a one-line `@example` that starts with the function's name and `(`. `repoDocs.test.ts` fails for a helper to call without a summary, a note per parameter, or such an example.
2. **PowerShell.** Write a function of the same name with a help block directly above it: `.SYNOPSIS`, `.DESCRIPTION`, one `.PARAMETER` for each parameter as the function declares it, and at least one `.EXAMPLE`. `HelpBlocks.Tests.ps1` checks that every block has a synopsis and an example, describes exactly the parameters the function has, sits on the line directly above the function, and writes its examples as calls that parse and name real commands. Keep the first sentence of the synopsis short enough for a row in the list.
3. **Register it.** `HelpBlocks.Tests.ps1` has a `$MustHave` table of the files and functions that must have a block, and a count of the documented functions (`66` at the time of writing). A function in `helper.ps1` is covered by the `'*'` entry; for a function in a library file, add its name to that file's list. Update the pinned count there and the lists in `repoDocs.test.ts`.
4. **AutoHotkey function with no twin.** Every function in `helper.ahk`, `media.ahk`, `power.ahk` and `windows.ahk` is expected to exist in PowerShell too (`Commands.Tests.ps1`), so an AutoHotkey helper needs a PowerShell function of the same name, even when its parameters differ (`ActivateOrOpen` takes a WinTitle in AutoHotkey and an exe name in PowerShell). A PowerShell-only helper is allowed: `ActivateOrOpenWindow`, `Show-MessageBox`, `Get-ExplorerWindows` and `Open-ExplorerWindow` are.

## Removing or renaming a command

A layout that names a command that no longer exists stops the macropad at start in both versions (`Undefined macro action(s): ...`). Removing or renaming a shared command therefore breaks the layouts of people who use it. The configurator's update warns them: it checks the layout against the commands the update would leave and names each lost command and where it runs (`configurator/src/core/update/lostCommands.ts`). Add a line to **Unreleased** under **Removed** or **Changed** that names the command, and, when you can, keep the old name for a release.
