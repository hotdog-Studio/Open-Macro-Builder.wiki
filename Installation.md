This page covers getting the scripts and the configurator, installing what the version you choose needs, and starting the macropad with Windows. For the steps after it, from a keypad to a working pad, see [Getting started](Getting-Started).

## What you are installing

Open Macro Builder has three parts:

| Part | What it is | What it needs |
| --- | --- | --- |
| The AutoHotkey version (`ahk/`) | The macropad: a program that sits in the background and runs the macros. The original version. | [AutoHotkey v2](https://www.autohotkey.com/download/). Version 1 does not work. |
| The PowerShell version (`powershell/`) | The same macropad, as a port. | Windows PowerShell 5.1, which is part of Windows. Nothing to install. |
| The configurator (`configurator/`) | A visual editor for the layout and the command files. It presses no keys itself. | The desktop app, Chrome or Edge, or the Docker image. |

Both macropad versions read the same layout file, use the same icons and have the same command names, so you can switch between them without touching your layout. The macropad is Windows only. The [Roadmap](Roadmap) describes the plan for macOS.

## Get a copy of the project

The macropad runs from a folder that holds `ahk/`, `powershell/`, `img/` and `config.json`. You can get that folder in three ways.

**Clone the repository.** This gives you everything, including the tests and the developer tools:

```
git clone https://github.com/hotdog-Studio/Open-Macro-Builder.git
```

**Download a release's source.** Take the source archive of the [latest release](https://github.com/hotdog-Studio/Open-Macro-Builder/releases/latest) and unzip it.

**Let the configurator set one up.** Start the configurator, press **Open folder** and pick an empty folder, or press **Create new folder…**. The configurator copies the scripts, the icons and the example layout into it. The [Configurator](Configurator#starting-the-configurator-and-opening-a-folder) page describes this.

A folder the configurator sets up is a plain copy. It holds `config.json` (the example layout) and the `ahk/`, `powershell/` and `img/` folders, without any folder named `tests` and without image sources (`.xcf`). Compared with a clone it has no `scripts/` folder (so no `node scripts/validate-config.mjs`; the configurator makes the same checks before it saves), no `qmk/` folder, no `docs/`, no `.git` and no tests. It gets an `omb-manifest.json`, the record the configurator uses to [update its scripts](Updating-the-Scripts). A folder made with `git clone` never gets an update from the configurator, because git updates it. The list of what a set-up folder gets is `isStarterFile` in [`configurator/scripts/starter.mjs`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/configurator/scripts/starter.mjs).

## Install the configurator

The configurator comes three ways:

| | Where | Notes |
| --- | --- | --- |
| **Desktop app** (Windows) | [Releases](https://github.com/hotdog-Studio/Open-Macro-Builder/releases/latest) | `Open-Macro-Builder-Setup-<version>.exe` is the installer. `Open-Macro-Builder-<version>-portable.exe` runs without installing. |
| **Docker image** | `ghcr.io/hotdog-studio/open-macro-builder` | The browser version on a small web server. See [Docker](Docker). |
| **From source** | `cd configurator && npm install && npm run dev` | Serves the browser version while you work on it. See [Development](Development). |

### The desktop app

The installer (built with NSIS, see `configurator/electron-builder.yml`) is not a one-click installer. It installs for the current user, not for the machine, and lets you change the installation folder. The portable `.exe` needs no installation at all.

The desktop app is unsigned, so Windows SmartScreen asks for confirmation the first time you run it. Choose **More info**, then **Run anyway**.

Compared with the browser version, the desktop app can also reload the running macropad after you save, check a command file's syntax, and remember the last folder without asking again. [Configurator](Configurator#what-the-desktop-app-adds) lists all of it.

### The browser version

The browser version needs Chrome or Edge, because it opens folders with the File System Access API. Firefox and Safari cannot open folders, so they cannot run it. Over `http://` to anything but `localhost`, the browser also hides the folder picker, and the page says it needs Chrome or Edge ([Docker](Docker) covers this).

### From source

```
cd configurator
npm install
npm run dev        # the browser version; open the address it prints in Chrome or Edge
npm run electron   # the desktop app, built and started
```

`npm run dist` builds the installer and the portable `.exe` into `configurator/release/`. [Development](Development) lists what you need to install first.

## Install the version you run

**AutoHotkey.** Download AutoHotkey v2 from [autohotkey.com/download](https://www.autohotkey.com/download/) and run the installer. It does not come with Windows or with the configurator. If you double-click `ahk\main.ahk` and Windows opens Notepad, or asks which app to use, AutoHotkey is not installed. The desktop app's **Get started** tab says whether it found AutoHotkey v2 on the PC. It looks for `AutoHotkey64.exe` in `%ProgramFiles%\AutoHotkey\v2` and in `%LOCALAPPDATA%\Programs\AutoHotkey\v2`.

**PowerShell.** Nothing to install. The version needs Windows PowerShell 5.1 (`powershell.exe`), which Windows includes, and WinForms and `System.Drawing`, which come with the .NET Framework. PowerShell 7 is not needed. The tests need [Pester](https://pester.dev/) 6.2.0 or newer, and only in a clone; [Testing](Testing) has the details. [powershell/README.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/README.md) is the guide that stays in every folder the configurator sets up.

## Run one version at a time

Both versions claim the macro keys (F13 to F24) and the Fn key (ScrollLock), so run one at a time.

- The PowerShell version refuses to start while the AutoHotkey macropad runs, from any folder, and says so in a message box: *The AutoHotkey macropad is running. Exit it (tray icon, Exit) before starting the PowerShell version: both cannot use the macro keys at once.* (`powershell/main.ps1`, `Test-AhkMacropadRunning` in `powershell/lib/Instance.ps1`).
- The AutoHotkey version makes no such check. Exit the PowerShell macropad (its tray icon, then **Exit**) before you start it.

Starting a version again from the same folder replaces the copy that runs: the AutoHotkey version has `#SingleInstance force`, and the PowerShell version stops the old instance (it keeps its process id in `%TEMP%\LayeredMacropad.pid`).

## Start the macropad

| Version | How to start it |
| --- | --- |
| AutoHotkey | Double-click `ahk\main.ahk`. |
| PowerShell | Run `wscript powershell\launch.vbs`, or double-click `launch.vbs`. It starts `main.ps1` with no console window. |

Windows may hide file endings and show the files as `main` and `launch`. A hotdog icon appears beside the clock, at the right-hand end of the taskbar. It may be hidden behind the small `^` arrow. While the icon is there, the macropad runs. The PowerShell version's tray menu has **Reload** and **Exit**.

## Start it with Windows

A shortcut in your Startup folder starts the macropad when you sign in. Open the folder with <kbd>Windows</kbd> + <kbd>R</kbd>, then type `shell:startup` (it is `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`). Point the shortcut at one version only, because they cannot run together.

**By hand.** Drag `main.ahk` (or `launch.vbs`) into that folder with the right mouse button and choose **Create shortcuts here**.

**With PowerShell.** These commands make the shortcut `LayeredMacropad.lnk` for the PowerShell version, or point an existing one at it. Replace `<folder>` with the folder that holds `ahk` and `powershell`: your clone, or the folder the configurator set up.

```powershell
$lnk = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\LayeredMacropad.lnk"
$s = (New-Object -ComObject WScript.Shell).CreateShortcut($lnk)
$s.TargetPath = 'C:\Windows\System32\wscript.exe'
$s.Arguments = '"<folder>\powershell\launch.vbs"'
$s.WorkingDirectory = '<folder>\powershell'
$s.Save()
```

For the AutoHotkey version, run the same commands with `TargetPath` set to `<folder>\ahk\main.ahk`, `Arguments` to `''` and `WorkingDirectory` to `<folder>\ahk`.

If you move the folder, the shortcut stops working. Make it again from the new place.

## Next

[Getting started](Getting-Started) takes you from a new keypad to a first key press.
