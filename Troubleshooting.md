This page lists the messages and situations you can meet, with what causes them and what to do. The messages are the ones the programs show, taken from the code, and the file named beside each is where it comes from. It is grouped by where you meet the problem: starting the macropad, using it, and the configurator.

## The macropad does not start

The PowerShell version shows a message box titled **Layered Macropad failed to start** and stops. The AutoHotkey version raises an error that nothing catches, so AutoHotkey reports it in its own error window. The text is the same in most cases. Both macropads check the layout before they start, so a layout that cannot run never leaves you with a half-working pad.

| Message | Cause | What to do |
| --- | --- | --- |
| `Undefined macro action(s): <Command> (<name>), ...` | A key of a layer runs a command that no file defines. The name may be misspelt, the command may be gone (a deleted file, or a command an [update](Updating-the-Scripts#when-your-layout-runs-a-command-the-update-removes) removed), the file that defines it may not be loaded (an AutoHotkey file needs an `#Include` line), or only the other version defines it. | Clear the key in the **Macros** tab, or define the command. In the **Macros** tab, a key marked `not in AHK` or `not in PS` is such a key. |
| `Undefined hotkey action: <Command> (<hotkey>)` (AutoHotkey), `Undefined hotkey action(s): <Command> (<hotkey>)` (PowerShell) | A hotkey or a hotstring with the `X` option names a command that no file defines. | Take the entry out of the `hotkeys` or `hotstrings` list of the layout file, or define the command. |
| `Config file not found: <path>` | `OMB_CONFIG` names a file that is not there. The macropad does not fall back to `local/config.json`. | Fix or unset `OMB_CONFIG`. |
| `Invalid JSON in '<path>': <reason>` | The layout file is not valid JSON. | Open it in the configurator, which says where it fails, or check it in an editor. |
| `Hotstring '<spec>' has an action but no X option.` and `Hotstring '<spec>' has the X option but no action.` | A hotstring has one of `action` and the `X` option without the other. | Add the missing half. [Layout file](Layout-File) has the form. |
| `Too many layers (<n>) for this amount of buttons (<m>).` and `Too many macros (<n>) for this amount of buttons (<m>). - <title> Layer` | More layers, or more macros in a layer, than macro keys. The configurator parks the extra layers when it opens the file and refuses to save the extra macros. | Add keys on **Pad shape**, or drop the extras. |
| `Invalid action. Use 'Macro' or 'Layer'.` | `iconAction` in the layout file is neither. | Set it to `Layer` or `Macro` (**Clicking an icon** on **Pad shape**). |
| `The AutoHotkey macropad is running. Exit it (tray icon, Exit) before starting the PowerShell version: both cannot use the macro keys at once.` (PowerShell) | The AutoHotkey macropad runs, from any folder. | Exit it from its tray icon. See [Installation](Installation#run-one-version-at-a-time). |
| `Could not register hotkey '<key>'. Is the AutoHotkey macropad or another instance running?` (PowerShell) | Another program, usually the AutoHotkey macropad, already holds that key. | Exit the other one, then start again. |
| `Could not hook the Fn key '<key>'.` (PowerShell) | Windows refused the keyboard hook for the Fn key (`powershell/lib/Engine.ps1`). | Start the macropad again. |
| `Unknown key name '<name>'` (PowerShell) | A `key` in the layout, or a hotkey, names a key this version does not know. | Fix the name on **Pad shape**, or choose the key with **Capture by pressing it**. |
| `Hotkey '<spec>' uses macropad key '<key>'.` (PowerShell) | A hotkey of the layout file uses a macro key or the Fn key, which would starve the layer engine. | Choose another key for the hotkey. |
| `Image not found: <path>` (PowerShell) | A picture a set names is missing, for example a `selected.png` the set lacks. The PowerShell version loads each image at startup so that this fails early. Raised while a command runs instead, it comes from `Find-Image`, which a command called with a picture that is not there. | Add the file ([Icon sets](Icon-Sets)), or correct the path the command gives `Find-Image`. |
| `GDI+ could not be startet!` and then `The program will exit!` (AutoHotkey) | GDI+, which draws the overlay's buttons, could not start. The program exits (`ahk/lib/create_image_button.ahk`). | Start it again. |

Some errors come from AutoHotkey itself while it loads `main.ahk`, before any of the code above: a syntax error in a command file, an `#Include` of a file that is missing, or a command name defined twice. AutoHotkey stops on all three. The configurator's **Commands** tab runs `AutoHotkey64.exe /Validate` on `ahk\main.ahk` whenever you save a command file in the desktop app, and lists the problems with their lines. To add a command that has the name of a shared one, give yours another name.

## A key does nothing, or a macro fails

- **A key does nothing.** Check that the hotdog icon is beside the clock (it may hide behind the `^` arrow), and that the key on your keypad sends one of F13 to F24, the names in your layout's `keys`. Press the key in the configurator's **Pad shape** tab with **Capture by pressing it** while the macropad is not running: it shows the name the key sends.
- **You switched version and the keys still act as before.** Both versions may be running. Right-click each hotdog icon and choose **Exit**, then start the one you want.
- **Double-clicking `main.ahk` opens Notepad, or Windows asks which app to use.** Windows does not know the file, usually because AutoHotkey is not installed ([Installation](Installation#install-the-version-you-run)).
- **A macro raised an error.** In the PowerShell version, a macro's error shows as a tray balloon titled **Macro '`<name>`' failed** and is appended to `%TEMP%\LayeredMacropad.log`. Once that file passes 1 MB it becomes `LayeredMacropad.log.old` and a new one starts. An error outside a macro (in a handler of the tray, a timer or the overlay) shows as **Layered Macropad error**. In the AutoHotkey version a macro's error is not caught and AutoHotkey reports it in its own error window.
- **`The command '<name>' is not defined.`** (PowerShell, in a balloon or the log.) The macro's command could not be found when it ran (`Invoke-Macro` in `powershell/lib/Engine.ps1`). Check that a file defines it, then start the macropad again.
- **`Windows took <n> of the <m> key events of the chord '<chord>', so the chord was not sent whole.`** (PowerShell.) A command that sends keys could not send them all. The message then names the keys it let go again, and any that may still be held; press and release those yourself.
- **A hotkey or hotstring from the layout file does nothing.** In the PowerShell version the conditions `ifWinActive` and `ifWinNotActive` are decided a moment after the active window changes, so a hotkey sent at the instant a window comes to the front may be taken as in the window before. [powershell/README.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/README.md#differences-from-the-autohotkey-version) describes it.

## The configurator

### Opening a folder

| Message | Cause | What to do |
| --- | --- | --- |
| `Open Macro Builder needs Chrome or Edge to open a folder on your PC.` | The browser has no folder picker: Firefox, Safari, or `http://` to anything but `localhost`. | Use Chrome or Edge, the desktop app, or HTTPS ([Docker](Docker)). |
| `This folder doesn't look like Open Macro Builder: it needs config.json and an ahk or powershell folder.` | The folder is not a copy and holds files. Nothing is written to it. | Pick your copy, or an empty folder to set one up. |
| `This folder is no longer empty, so nothing was copied into it.` | The folder gained a file between the question and **Set up**. | Pick an empty folder. |
| `Setting up stopped part-way: <reason>. The folder may hold a partial copy: delete it, or pick another empty folder.` | A file could not be written, for example a full disk, or a file that appeared meanwhile (`<path> already exists, so the copy stopped.`). | Delete what was copied and try an empty folder. |
| `Nothing was copied: the starter files could not be loaded (<reason>). Reload and try again.` | The page's own copy of the scripts could not be fetched, which happens to a tab left open across an update of the page. | Reload the page. |
| `The folder <name> is no longer available. Open it again.` | The remembered folder was moved, deleted or became unreadable. | Open it again with **Open folder**. |
| `The folder could not be opened: <reason>` | Reading the folder failed. | Check the folder's permissions, then try again. |
| `<path> is missing.` and `<file> is not valid JSON: <reason>` and `<file> must hold a JSON object.` and `<file> has no "fn" object.` and `<file> has no "keys" list.` and `<file>: key <n> in "keys" is not an object.` | The layout file cannot be read as a layout. The configurator does not guess. | Fix the file by hand. Its copy of the example, `config.json`, is a model. |
| `<path> is not UTF-8 text, so the configurator will not edit it.` and `<path> is not UTF-8 text; its commands are listed, but the configurator will not edit it.` | A command file or the `ahk/config.ahk` list is in another encoding. Editing it could damage it, so the editor shows it read only. | Save the file as UTF-8 in your own editor. |
| Folder name errors: `Give the folder a name.`, `A folder name cannot contain \ / : * ? " < > \|`, `A folder name cannot start with a space or end with a dot or a space.`, `"<name>" is a name Windows reserves.`, `That name is too long.` | **Create new folder…** checks the name against Windows rules. | Choose another name. |

### Saving the layout

| Message | Cause | What to do |
| --- | --- | --- |
| Dialog **Can't save yet**, with a list | The layout has errors. Examples: `layers[0]: icon folder "<name>" not found in local/img/ or img/`, `keys[0]: needs a "key" name`, `layers: <n> layers for <m> keys`, `layers[<i>].macros[<j>]: action "<Command>" is not defined in ahk/commands` (or `powershell/commands`), `default: must be a whole number from 1`, `Key name "<key>" is used twice.` | Fix each line and save again. Nothing was written. A command missing from a version you do not run is a warning after the save, under **Saved, with notes about the other language**. |
| `Layer "<title>": <n> macros past the last key` (`1 macro` for one) | A layer has more macros than the pad has keys. | **Drop the macros past the last key**, or add keys on **Pad shape**. |
| Dialog **config.json changed on disk since you opened it.** | Something else edited the file after the configurator loaded it, and nothing was saved. | **Reload from disk** (drops your edits) or **Overwrite anyway** (keeps the other version as `local/config.json.bak`). |
| Bar `config.json changed on disk.` | The same, noticed on focus or by the file watch. | **Reload from disk**, or **Dismiss** and keep your edits. |
| `<path> was not saved: <reason>` | The write failed: a locked file, no permission, a full disk. | Fix the cause and save again. |
| `Your languages were not saved: <reason>` | `local/configurator.json` could not be written. | Check that `local/` is writable. |

### Pad shape, Layers and Macros

- **`That key has no AutoHotkey name here; type it instead.`** **Capture by pressing it** found no name for the key you pressed. Type the name into **Keyboard key it sends**.
- **Capture does not work while the macropad runs.** A running macropad takes the key before the configurator sees it. Exit it, capture the keys, then start it again.
- **`The Fn key cannot be removed.`** and **`A pad needs at least one macro key.`** These are limits of **Remove**.
- **`Select a key first, then press Enter on a command to put it there.`** and the same for a parked layer. The keyboard route needs a selected key.
- **`Layer "<title>" has more macros than keys. Saving needs the extra ones dropped (Save offers this) or more keys added.`** The notice you get when opening a file with more macros than keys.
- **A key reads `not in AHK` or `not in PS`, or the right panel shows `✗`.** The command is not defined in that version. Red means a version you run, amber one you do not.

### Commands

| Message | Cause | What to do |
| --- | --- | --- |
| Dialog `<file> changed on disk since you opened it.` | Someone else edited the command file. | **Reload from disk**, or **Overwrite anyway**, which keeps the other version as `<file>.bak`. |
| `<path> changed on disk; reload it first.` | You tried to delete a file that changed on disk. | **Reload from disk**, then delete. |
| `<path> was not deleted: <reason>` | The delete failed. The include line is put back when it was taken out. | Fix the cause and try again. |
| `Enter a name.`, `Use letters, digits, _ and - only.`, `Choose at least one language.`, `<path> already exists.` | **New file** refuses the name or the choice. | Fix it. A name is refused as taken only when every chosen language has its file. |
| `<Language> defines <name> with the parameter "<param>" instead of "Macro", so it does not count as a command.` | The function's single parameter is not named `Macro`. | **Rename the parameter to Macro**. |
| `There is no <Language> file for <pair> yet. Its commands will not load in <Language>, which you run.` | The pair has a file in the other language only. | **Create an empty file**, and add the commands. |
| `<file> is not included by <list>, so <language> does not load it.` | A file the runtime does not load, for example an AutoHotkey file without an `#Include` line. | Add the line, or use **New file**, which adds it. |
| `The <Language> macropad will not start while your layout runs these commands, which no other file defines:` | You are deleting a file whose commands the layout still runs. | Clear those keys first, or keep the commands in another file. |

The syntax check after a save in the desktop app can say, instead of a result:

| Message | Cause |
| --- | --- |
| `No syntax errors found.` | The file parsed. |
| `Line <n>: <message>` | A problem, each a button that jumps to the line. |
| `AutoHotkey is not installed, so the syntax was not checked.` | No AutoHotkey v2 in the usual places ([Installation](Installation#install-the-version-you-run)). |
| `The syntax check needs Windows.` | The desktop app runs elsewhere. |
| `The syntax check did not finish within 10 seconds.` and the same with `AutoHotkey may be showing an error window.` | The check gave up after 10 seconds. |
| `The syntax check wrote more than the app can read, so its result is not shown.` | Too much output. |
| `AutoHotkey could not be started, so the syntax was not checked.` | The checker did not run. |
| `The syntax check could not run: ...` | PowerShell could not start or its answer could not be read. |
| `The desktop app can also check the syntax when you save.` | You are in a browser, which cannot run a checker. |

**Reload macropad** can answer `No running macropad was found to reload.` (no macropad runs from this folder; one started from another copy is not found) or `The macropad was not reloaded: <reason>`.

### Icons

| Message | Cause | What to do |
| --- | --- | --- |
| `Give the set a name.`, `Use only a to z (lower case), 0 to 9 and _.`, `"template" is where the frames are kept.` | The name is not allowed. | Choose another. |
| `There is already an icon set called <name> in <dir>; choose it on the left to change it.` | A set of that name exists in `local/img` or `img`. A set of the same name in the other folder would hide one of them. | Choose another name, or change the set that exists. |
| `The browser could not read this picture.` | The file is not an image the browser can decode. | Try a PNG. |
| `Wrote <n> files to <where>, but the icon sets could not be read again; open the folder again to see them.` | The files were written and the list could not be refreshed. | Open the folder again. |
| Dialog **Replace existing files?** | Files with those names exist. | **Replace** or cancel. |
| Dialog **Leave the icon set unsaved?** | You are leaving the tab, or choosing another set, with a drawn set not saved. | **Leave without saving**, or stay and save. |

### Updating

See [Updating the scripts](Updating-the-Scripts) for what each does. The messages:

| Message | What it means |
| --- | --- |
| `Save or discard your changes in the Commands tab first.` | **Update** is off while a shared command file has unsaved changes. |
| `The update could not start: <reason>. Nothing was changed.` | The app's copy or the folder could not be read, or the folder gained a `.git` entry, or is now newer than the app. |
| `The update stopped at <path>: <reason>. This folder now has scripts of two versions. Run the update again to finish it.` | A write failed part-way. Nothing is rolled back. |
| `The scripts were updated, but omb-manifest.json could not be written: <reason>. Run the update again to finish it.` | Only the record is missing. |
| `The update stopped: <reason>. Some scripts may already be the new ones. Run the update again to finish it.` | An unexpected error. |
| `<path>.before-update.bak and <path>.before-update.1.bak to .9.bak are all in the way, so <path> cannot be backed up. Move some of them away, then update again.` | Ten backups of that file already exist. |
| `<path> is not UTF-8 text, so its list of command files cannot be brought up to date.` | `ahk/config.ahk` is not UTF-8 and needs a list change. Save it as UTF-8. |
| `This folder was last updated by version <x>, which is newer than this app (<y>).` | The folder came from a newer app; nothing is offered. |

### Files left behind

- `<file>.omb-tmp`: a save the desktop app did not finish. Delete it ([Your own files](Your-Own-Files#omb-tmp-files)).
- `<file>.bak` and `<file>.before-update.bak`: backups ([Your own files](Your-Own-Files#backup-and-temporary-files)).

## When none of this fits

Look at the file the message names, in the code, with the file and function in the table: the messages above are quoted from the source, so a search for the text finds where it is raised. [How the AutoHotkey version works](How-the-AutoHotkey-Version-Works) and [How the PowerShell version works](How-the-PowerShell-Version-Works) describe the startup of each version. [CONTRIBUTING.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CONTRIBUTING.md) says how to report a problem. Give the message and the version of the scripts (`omb-manifest.json` has it in a folder the configurator set up).
