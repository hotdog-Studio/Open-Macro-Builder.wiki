This page says what is planned. At the moment that is one thing: a macOS version.

## A macOS version

A third version beside `ahk/` and `powershell/`, written in Lua for [Hammerspoon](https://www.hammerspoon.org/), reading the same layout file and icons.

It is not started. It waits on a Mac to build and test it on, so nothing here is decided beyond what is known so far.

### What is known

- macOS key codes stop at F20, and a PC keyboard's ScrollLock arrives as F14, so a Mac needs its own choice of macro keys and Fn key.
- Most of the commands are Windows shortcuts, so the Mac version needs its own command files, not translations.
- The configurator needs a third language beside AutoHotkey and PowerShell, and a Mac build of the desktop app.

### What it builds on

The layout file and the icon sets are shared by the two versions that exist, and the Mac version would read the same ones ([Layout file](Layout-File), [Icon sets](Icon-Sets)).

The configurator already treats a language as one entry in a list. A language in `configurator/src/core/languages/` (`ahk.ts` and `ps.ts` today) says where its command files live (`sharedDir` and `personalDir`), what its file extension is, how to find its functions, how to make a new command and a new file, and whether an include file lists its command files (`listedIn`). A third language would be a third file there, plus an entry in `LANG_IDS`, the **I run** boxes and the validator's command sets (`scripts/validate-config-core.mjs`). [Configurator architecture](Configurator-Architecture) describes how the pieces fit.

The desktop app's helpers are Windows only today: finding the running macropad (`configurator/electron/macropad.ts`, which asks Windows for its processes), starting it again, and the syntax check (`configurator/electron/syntax.ts`, which says *The syntax check needs Windows.* elsewhere). A Mac build needs a version of each.

## Suggest something

[CONTRIBUTING.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CONTRIBUTING.md) says how to propose a change.
