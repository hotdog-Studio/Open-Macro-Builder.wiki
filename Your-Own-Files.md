Everything specific to you lives in the `local/` folder, which git ignores (`.gitignore` has `local/`), so your hosts, paths, accounts and layout never reach the repository. This page lists every file in it, which program reads or writes each one, and the backup and temporary files that appear beside your files.

The folder is yours to back up: copy `local/` and you have your layout, your commands and your icon sets. To move to a fresh clone, drop your `local/` folder into it.

## The files

| File | What it is | Read or written by |
| --- | --- | --- |
| `local/config.json` | Your layout. | Both macropads read it ([Layout file](Layout-File)). The configurator edits it. |
| `local/config.json.bak` | Your layout as it was before the configurator last saved it. | The configurator writes it. |
| `local/ahk/commands.ahk` | The hub of your AutoHotkey commands. `ahk/config.ahk` includes it when it exists, and you `#Include` your other files from it. | The AutoHotkey macropad reads it. The configurator makes it when you add the first file, and adds and removes the `#Include` lines. |
| `local/ahk/<name>.ahk` | Your AutoHotkey command files, one for each pair of files you made with **New file**. | The configurator and you. |
| `local/powershell/commands/*.ps1` | Your PowerShell commands, loaded automatically. | The PowerShell macropad reads them. |
| `local/powershell/tests/*.Tests.ps1` | Tests for your PowerShell commands. `powershell/tests/run.ps1` runs them too. In a clone only: a folder the configurator set up has no tests. | Pester. |
| `local/img/<name>/` | Your own icon sets ([Icon sets](Icon-Sets)). | Both macropads read them. The **Icons** tab writes them. |
| `local/denylist.txt` | Strings that must never be committed, one per line. | `scripts/check-private.mjs`, from git hooks ([Development](Development#keeping-private-details-out-of-git)). |
| `local/configurator.json` | The configurator's setting: the versions ticked under **I run**, as `{ "languages": ["ahk"] }`. | The configurator. |

### The layout, and which one is loaded

Both versions load, in this order: the file named by the `OMB_CONFIG` environment variable when it is set (a file that is not there is then an error, and the macropad does not start), else `local/config.json` when it exists, else the example `config.json` in the folder's root. The configurator edits `local/config.json` only and ignores `OMB_CONFIG`. The first time it opens a folder without `local/config.json`, it offers to make it as a copy of the example. The example itself is never edited.

### Your AutoHotkey commands

`ahk/config.ahk` includes your hub with `#Include *i ..\local\ahk\commands.ahk`. The `*i` makes AutoHotkey skip it when the file is missing. A hub the configurator makes starts like this:

```
#Requires AutoHotkey v2.0
; Your own AutoHotkey commands. ahk\config.ahk includes this file when it exists. The local folder
; holds only what is yours; the commands that came with Open Macro Builder are in ahk\commands.
```

Each file you add under `local/ahk/` needs an `#Include` line in the hub. **New file** in the **Commands** tab adds the line, and deleting the file removes it. If you write the files by hand, add the lines yourself. AutoHotkey stops on a command name that two files define, so give yours names the shared commands do not use.

### Your PowerShell commands

The PowerShell macropad loads every `.ps1` under `powershell/commands` first, and then every one under `local/powershell/commands`, in the order of their full paths (`Get-MacropadCommandFiles` in `powershell/lib/ConfigJson.ps1`). Nothing lists them.

A command takes the macro as its only parameter, named `Macro`, in both languages. [Writing commands](Writing-Commands) has examples in both.

### Your icon sets

A set in `local/img/<name>/` that holds a `layer.png` is found before `img/<name>/`, and hides a shared set of the same name. [Icon sets](Icon-Sets) has the details.

### The configurator's setting

`local/configurator.json` holds the versions ticked under **I run**. The desktop app writes it by itself the first time it opens the folder (AutoHotkey when AutoHotkey v2 is installed, else PowerShell). In a browser the configurator asks first. Changing a box under **I run** writes it at once. A file that is missing, not valid JSON or that names no known version counts as no setting, and the configurator asks again.

## Backup and temporary files

| File | What it is |
| --- | --- |
| `<file>.bak` beside a command file | The change from outside that you replaced with **Overwrite anyway** when you saved that command file in the configurator. |
| `local/config.json.bak` | Your layout before the last save. Overwrite anyway on the layout keeps the outside version here. |
| `<name>.before-update.bak` | Your version of a file you ticked at an [update of the scripts](Updating-the-Scripts), kept beside the new one. Further backups of the same file are `<name>.before-update.1.bak` to `.9.bak`. |
| `<file>.omb-tmp` | A save that did not finish. See below. |

### `.omb-tmp` files

The desktop app writes each file whole as `<file>.omb-tmp` and then puts it in the file's place, so the file itself is never left half written. The `.omb-tmp` stays only when the app was ended between the two, and you can delete it. Windows sometimes refuses the rename for a moment while a virus scanner or an editor holds the file, so the app tries again up to five times, pausing a little longer each time, before it gives up and removes the temporary file (`configurator/electron/nodeFolder.ts`). The browser version writes through the browser's own swap file and leaves no `.omb-tmp`.

## Files beside `local/`

Two more files belong to a folder the configurator set up, and the repository's `.gitignore` keeps them out of git as well:

- `omb-manifest.json` in the folder's root, the record of what the configurator wrote, which its [update](Updating-the-Scripts#how-the-update-tells-what-you-changed) reads.
- `*.bak` and `*.omb-tmp`, wherever they appear.

Nothing under `local/` is ever changed by an update.
