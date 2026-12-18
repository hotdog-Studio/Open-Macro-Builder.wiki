<p align="center">
  <img src="https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/img/logo.png" alt="Open Macro Builder logo: a hotdog on a macropad key" width="96" height="96">
</p>

Open Macro Builder turns a spare keypad into layers of macros on Windows. Bind its keys to F13 to F24 and pick one key as Fn. Hold Fn to see an overlay of your layers and tap a key to choose one. Let go, and each key runs the macro in its slot of that layer.

![The overlay on a numpad](https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/img/showcase.png)

The project has three parts that share one layout file:

- **The AutoHotkey version** (`ahk/`), which runs with [AutoHotkey v2](https://www.autohotkey.com/download/).
- **The PowerShell version** (`powershell/`), which runs with the Windows PowerShell 5.1 that comes with Windows, so you install nothing.
- **The configurator** (`configurator/`), a visual editor for the layout and the command files. It runs as a Windows desktop app, in Chrome or Edge, or from a Docker image.

These pages describe the latest release, and the [changelog](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CHANGELOG.md) says what changed in each version.

## Using it

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Getting the scripts and the configurator, and starting the macropad with Windows. |
| [Getting started](Getting-Started) | From a new keypad to a working macropad. |
| [Configurator](Configurator) | Every tab of the visual editor, and its keyboard equivalents. |
| [Updating the scripts](Updating-the-Scripts) | What the configurator's update does to a folder it set up. |
| [Layout file](Layout-File) | Every field of `config.json`. |
| [Commands](Commands) | Every command the project ships. |
| [Writing commands](Writing-Commands) | Your own commands, in AutoHotkey and in PowerShell. |
| [Icon sets](Icon-Sets) | The pictures on the overlay's keys, and making your own. |
| [Your own files](Your-Own-Files) | The `local/` folder, which git ignores. |
| [Docker](Docker) | Running the configurator from a container. |
| [Troubleshooting](Troubleshooting) | Messages you may see, and what to do. |
| [Roadmap](Roadmap) | What is planned. |

## Changing it

Start with [CONTRIBUTING.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CONTRIBUTING.md), which says how to propose a change and what a change needs.

| Page | What it covers |
| --- | --- |
| [Development](Development) | What you need, the repository's layout, and where to change what. |
| [Testing](Testing) | Every test suite, and where a new test goes. |
| [How the AutoHotkey version works](How-the-AutoHotkey-Version-Works) | The inside of `ahk/`. |
| [How the PowerShell version works](How-the-PowerShell-Version-Works) | The inside of `powershell/`. |
| [Configurator architecture](Configurator-Architecture) | The inside of `configurator/`. |
| [Adding a command](Adding-a-Command) | A new shared command, in both versions. |
| [Adding a layout option](Adding-a-Layout-Option) | A new field in the layout file. |
| [Continuous integration](Continuous-Integration) | The Jenkins pipeline and the quality gate. |
| [Releasing](Releasing) | Versions, the changelog and how a release is made. |

> [!WARNING]
> **Photosensitivity warning.** Running the test suites opens, moves and closes windows in quick succession, which makes the screen flash and flicker. If you have photosensitive epilepsy, or flashing affects you, do not watch the screen while they run: look away, switch the monitor off, or let CI run them. [Testing](Testing) says which suites do it.
