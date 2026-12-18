The configurator is a visual editor for the layout (the pad's shape, its layers and its macros), for the icon sets and for the command files in both languages. It runs as a Windows desktop app, in Chrome or Edge, or from a Docker image. This page describes every tab, how saving works, the keyboard equivalents, and what the desktop app can do that the browser cannot.

## Starting the configurator and opening a folder

Press **Open folder** and pick your copy of the repository. What happens next depends on the folder:

| The folder | What the configurator does |
| --- | --- |
| Holds `config.json` and an `ahk` or `powershell` folder, and `local/config.json` | Opens it and edits `local/config.json`. |
| Holds `config.json` and an `ahk` or `powershell` folder, but no `local/config.json` | Asks, in **This folder has no local/config.json yet**, and **Edit a copy in local/** copies the example `config.json` there byte for byte. The example itself is never edited. |
| Is empty | Asks **Set up a fresh Open Macro Builder here?** and **Set up** copies the scripts, the icons and the example layout into it. |
| Holds other files but is not a copy | Refuses with *This folder doesn't look like Open Macro Builder: it needs config.json and an ahk or powershell folder.* Nothing is written to it. |

**Create new folder…** asks for a name, then for where to put it (**Choose where…**), makes the folder and sets it up without asking again. The name is checked against the rules for a Windows folder name: not empty, none of `\ / : * ? " < > |`, no leading space, no trailing space or dot, not a name Windows reserves (`CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`), at most 100 characters (`configurator/src/core/folder/name.ts`).

The configurator edits `local/config.json` and ignores `OMB_CONFIG`.

Set-up writes the scripts first, then `omb-manifest.json`, and `config.json` last, so a folder that holds `config.json` is a finished setup. It never writes into a folder that holds anything and never replaces a file that appeared meanwhile (`configurator/src/core/starter.ts`). A folder that has just been set up opens on the **Get started** tab.

### Which version you run

The first time you open a folder, the configurator saves your choice under **I run** in `local/configurator.json`. The desktop app picks it by itself: AutoHotkey when AutoHotkey v2 is installed, else PowerShell. In a browser, which cannot tell what is installed, the configurator asks **Which version do you run?** first.

**I run** is in the header. Tick one or both. At least one stays ticked. The setting changes how strict the checks are: a command that the version you run does not define is an error, and in a version you do not run it is a warning. See [Saving](#saving-the-layout).

### Remembered folder

The desktop app remembers the last folder you opened (in `omb-electron.json` in the app's user data) and opens it again at the next start. A folder that is gone gives *The folder `<name>` is no longer available. Open it again.* In a browser the start screen offers **Reopen `<name>`** instead, because a browser asks for permission to a remembered folder on a click.

## The tabs

The header holds six tabs, the **I run** boxes, **Open folder** and **Save config.json**. Opening another folder with unsaved changes asks first (**Discard unsaved changes?**), and so does closing or reloading the window.

On **Pad shape**, **Layers** and **Macros** the right panel holds the details of the selected key, with a live preview of the overlay under it. That preview shows the layer selected on the **Layers** tab, else the layer chosen on **Macros**, else the start layer, else the first layer on a key.

| Pad shape | Layers |
| --- | --- |
| ![Pad shape tab](https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/docs/img/configurator-shape.png) | ![Layers tab](https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/docs/img/configurator-layers.png) |
| Place and size the keys of your pad. | Choose which layer each key selects while Fn is held. |

| Macros | Commands |
| --- | --- |
| ![Macros tab](https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/docs/img/configurator-macros.png) | ![Commands tab](https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/docs/img/configurator-commands.png) |
| Drag commands onto the keys of a layer. | Read and edit the command files, in AutoHotkey and PowerShell. |

### Get started

A guide for someone who has never seen code: what to install, how to set up the keypad, how to start the macropad, and how to share a command. It adapts to the versions ticked under **I run**, and in the desktop app it says whether AutoHotkey v2 is installed on this PC. Before a folder is open, the start screen's **Get started** button shows the same guide. [Getting started](Getting-Started) is the longer version of it.

### Pad shape

The physical pad. One grid square is one key unit. The tab edits the `fn` and `keys` entries of the layout and the overlay options.

- **Select** a key to see it in the right panel. **Keyboard key it sends** is its name (`key` in the layout). **Capture by pressing it** names the key by the next key you press. A key with no AutoHotkey name here gives *That key has no AutoHotkey name here; type it instead.* Capture works only while the macropad is not running, because a running macropad takes the key before the configurator sees it.
- **Move** a key by dragging it to an empty square. **Resize** it by dragging its corner. Sizes are whole units, at least 1 by 1 (`width` and `height`).
- **+ Add key** adds a macro key, named with the first of F13 to F24, then F1 to F12, that no key has.
- **Remove** takes a macro key away and asks first. It lists what else changes: the layer on that key moves to **Parked**, and the key's macros on other layers are cleared. The Fn key cannot be removed, and a pad needs at least one macro key.
- **Overlay options** edit the options of the layout:

| Control | Layout field | Meaning |
| --- | --- | --- |
| **Show labels above keys** | `showLabels` | Shows each macro's name above its key. |
| **Outline keys that have a macro** | `showMacroMarkers` | Outlines the keys that have a macro on the selected layer. |
| **Show the Fn key** and **Fn label** | `showFn` | Shows the Fn key on the overlay. The label is the text above it; empty shows the key's name. |
| **Use per-macro icons** | `useMacroIcons` | Lets a macro show its own icon. |
| **Clicking an icon** | `iconAction` | **switches layer** (`Layer`) or **runs the macro** (`Macro`). |

[Layout file](Layout-File) has the full meaning of each field.

### Layers

What each key selects while Fn is held.

- Every macro key holds one layer, or none. Select a key to edit the layer on it: **Title**, **Icon** (pick any icon set), **Start on this layer** (`default`), **Edit macros →** (jumps to **Macros** with the layer shown) and **Park layer**.
- A star marks the layer the pad starts on.
- Drag a layer to another key to move or swap it, or focus it and press <kbd>Alt</kbd> + an arrow key.
- **Parked** holds layers that have no key. They are saved as `"disabled": true` and the macropad does not load them. Drag a layer there to park it, or drop a parked one on a key. **+ New layer** adds a layer, titled *New layer*, with the `default_commands` icon, to Parked.

When a layout file has more layers than keys, the extra ones are parked on load with the notice *Layer "`<title>`" had no key, so it was parked.*

### Macros

What each key of a layer does.

- Choose the layer with the buttons above the pad. Only layers on a key are shown.
- The **Commands** list on the left holds every command, grouped by file, with yours marked. **Search commands** filters by name and description. Drag a command onto a key, or select a key and press <kbd>Enter</kbd> on a command. Hover a command for its description.
- A key turns red and says `not in AHK` or `not in PS` when its command is not defined in a version you run, and a command in the list shows `no AHK` or `no PS` in the same case.
- The right panel shows the key's **Command**, whether each version defines it (`AutoHotkey ✓`), **Open in Commands** (jumps to the definition), **Label (shown on the overlay)** (`name`), **Description (tooltip)** (`description`), an optional **Icon** (`icon`, used when **Use per-macro icons** is on) and **Clear key**.
- Drag a key onto another to swap their macros, or focus it and press <kbd>Alt</kbd> + an arrow key.

A layer that has more macros than keys keeps the extra ones in the file. Saving is refused until you drop them (the save dialog offers **Drop the macros past the last key**) or add keys.

### Icons

Makes icon sets from one picture, for any key size, and writes the empty key frames. [Icon sets](Icon-Sets) describes the tab, the files it writes and how to make a set by hand.

### Commands

The command files of both languages, side by side.

- The left list shows each **Yours** and **Shared** file pair with the number of commands in each language (`AHK 3 · PS 3`, a dash for a missing file). A dot marks a pair with unsaved changes, with a file that changed on disk, or whose two languages define different commands.
- **AutoHotkey** and **PowerShell** switch the language of the pair shown. A language with no file for the pair offers **Create an empty file**.
- The editor highlights the code, hover shows the documentation of a command or function (the `/** ... */` block in AutoHotkey, the comment help in PowerShell), and <kbd>Ctrl</kbd> + <kbd>S</kbd> saves. **Save `<name>`** is off until you change something. **Reload from disk** and **Delete this file** are beside it. A file that is not UTF-8 is listed but read only; the configurator will not edit it.
- The right panel lists **Commands in this file**, with which language defines each one (`AHK ✓ PS ✗`), the line in each, and which keys use it (**Used by**). A function whose parameter is not named `Macro` is not a command; the panel says so and offers **Rename the parameter to Macro**. **Other commands available** lists what your commands can call, with its docs.
- **New command** adds a command with the `Macro` parameter to the file shown, in that language, and jumps to it.
- **New file** makes a file pair. Choose a name (letters, digits, `_` and `-` only), **Yours** or **Shared**, and the languages.

| Where | AutoHotkey | PowerShell |
| --- | --- | --- |
| **Yours** | `local/ahk/<name>.ahk`, listed in `local/ahk/commands.ahk` | `local/powershell/commands/<name>.ps1` |
| **Shared** | `ahk/commands/custom/<name>.ahk`, listed in `ahk/config.ahk` | `powershell/commands/custom/<name>.ps1` |

AutoHotkey needs an `#Include` line for each file; the configurator adds it, and removes it when you delete the file. PowerShell loads every file in its command folders, so it needs none. A **Shared** file is meant for a command other people could use, so keep personal details out of it.

Deleting a file asks first. When the layout runs a command that only this file defines, the dialog names it and where it runs, because the macropad does not start while a key runs an undefined command. A shared file you delete stays deleted when you [update the scripts](Updating-the-Scripts), unless you tick it there.

After you save a command file in the desktop app, the status line offers **Reload macropad** and shows the result of the syntax check ([below](#what-the-desktop-app-adds)).

## Saving the layout

**Save config.json** writes `local/config.json`. It is on when you have unsaved changes (a dot shows it).

1. The layout is checked first. A command that a version you run does not define, a missing icon set, a bad `default`, a key name used twice (*Key name "F13" is used twice.*), more layers or macros than keys and the other structural errors stop the save. The dialog **Can't save yet** lists them and writes nothing. For a version you do not run, the same findings are warnings, shown after the save under **Saved, with notes about the other language**.
2. The file as it was is copied to `local/config.json.bak`.
3. The new text is written. If `config.json` changed on disk since you opened it, nothing is written and the dialog says so: **Reload from disk** shows the other version and drops your edits, **Overwrite anyway** replaces it and keeps the other version as `.bak`.

The configurator also checks `config.json` and the command files when its window gets the focus back, and the bar *config.json changed on disk.* offers **Reload from disk** or **Dismiss**. The desktop app also watches `local/config.json` and the command files, and notices a change a moment after it happens (`configurator/electron/watch.ts`).

A saved command file has no `.bak`, except when you overwrite an outside change: then the other version is kept as `<file>.bak`.

## Keyboard equivalents

Everything you can drag you can also do from the keyboard:

| Keys | On | Does |
| --- | --- | --- |
| <kbd>Alt</kbd> + arrow | a key on **Pad shape** | moves it one square |
| <kbd>Shift</kbd> + <kbd>Alt</kbd> + arrow | a key on **Pad shape** | resizes it |
| <kbd>Alt</kbd> + arrow | a key on **Layers** or **Macros** | swaps its layer or macro with the key beside it |
| <kbd>Enter</kbd> | a command, or a parked layer | puts it on the selected key |

## Browser support

The browser version needs Chrome or Edge: Firefox and Safari cannot open folders, so they cannot run it. The page says *Open Macro Builder needs Chrome or Edge to open a folder on your PC.* and links to the desktop app. The folder picker is available only on `https://` or `localhost` ([Docker](Docker) covers what that means for a container).

## What the desktop app adds

| | Desktop app | Browser |
| --- | --- | --- |
| **Reload macropad** after a save, a saved command file or an update | Yes, while a macropad started from the open folder runs. It finds the macropad by its command line and starts it again. A macropad from another copy is not found. | No. Start the macropad again by hand. |
| Syntax check when you save a command file | Yes. AutoHotkey: `AutoHotkey64.exe /Validate` on `ahk\main.ahk`. PowerShell: the language parser. It gives up after 10 seconds. | No. |
| Which version is installed | Finds AutoHotkey v2 and sets **I run** on its own the first time. | Asks. |
| The remembered folder | Opens again by itself. | **Reopen `<name>`**, with a permission prompt. |
| Changed-on-disk notice | Watches the files, and also checks on focus. | Checks on focus. |
| Safe writes | Writes `<file>.omb-tmp`, then renames it over the file ([Your own files](Your-Own-Files#omb-tmp-files)). | The browser keeps a swap file itself. |
| Links | Opens only two fixed addresses (the AutoHotkey download and CONTRIBUTING.md) in the default browser, and no other window. | Normal links. |

The syntax check skips itself, and says why in the status line, when AutoHotkey is not installed (*AutoHotkey is not installed, so the syntax was not checked.*), when it is not on Windows, or when it does not finish in time.

## Where to look in the code

| What | Where |
| --- | --- |
| The tabs | `configurator/src/ui/` (`ShapeTab.tsx`, `LayersTab.tsx`, `MacrosTab.tsx`, `IconsTab.tsx`, `CommandsTab.tsx`, `GetStarted.tsx`, `Header.tsx`) |
| Opening and the start screen | `OpenScreen.tsx`, `NewFolderDialog.tsx`, `state/actions.ts`, `core/repo.ts` |
| Saving | `SaveFlow.tsx`, `state/actions.ts`, `core/config/validate.ts`, `scripts/validate-config-core.mjs` |
| Command files | `core/languages/` (one file per language), `core/commands/`, `state/commandActions.ts` |
| Keyboard and drag and drop | `ui/dnd.ts`, `PadGrid.tsx` |
| The desktop app | `configurator/electron/` (`main.ts`, `ipc.ts`, `macropad.ts`, `syntax.ts`, `nodeFolder.ts`, `watch.ts`, `store.ts`) |
| The two platforms | `src/platform/` (`electron.ts`, `browser.ts`, `detect.ts`) |

[Configurator architecture](Configurator-Architecture) explains how these fit together.
