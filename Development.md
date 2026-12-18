How to set the project up, where things are, and where to change what. For how the configurator's code is organised, see [Configurator architecture](Configurator-Architecture). For every test suite, see [Testing](Testing), and for the Jenkins pipeline, see [Continuous integration](Continuous-Integration).

## What you need

| For | Install |
| --- | --- |
| The configurator, the validator and the script tests | [Node.js](https://nodejs.org/) 24 |
| The AutoHotkey version | [AutoHotkey v2](https://www.autohotkey.com/download/) on Windows |
| The PowerShell version and its tests | Windows PowerShell 5.1 (in Windows) and [Pester](https://pester.dev/) 6.2.0 or newer, the version CI runs and the only one the suite is run on (`run.ps1` stops with exit code 1 before any test when an older one, or none, is installed) |
| The end-to-end test | Windows PowerShell 5.1, Pester 6.2.0 or newer, [AutoHotkey v2](https://www.autohotkey.com/download/) and [Python](https://www.python.org/downloads/) on `PATH`, on a Windows desktop you can give up for a few minutes |
| The browser tests | Chromium for Playwright: `npx playwright install chromium` in `configurator/` |
| The Docker images | Docker with buildx |

The macropad itself only runs on Windows. The configurator, the validator and their tests also run on Linux and macOS, except the desktop-app tests, which need the Electron binary and, on Linux, a display (requiring the `electron` module downloads the binary the first time, as `npm ci` does not; they skip themselves when it cannot be had, and on Linux without a display), and the tests that need Windows, which skip themselves elsewhere: the pictures of the pad and the header tests among the browser tests ([the pictures of the pad](Testing#the-pictures-of-the-pad)), and a few unit tests in `configurator/electron` that need Windows paths, the real process list or the real PowerShell (in `ipc.test.ts`, `macropad.test.ts` and `syntax.test.ts`).

## Repository layout

The files at the top level and each folder, with the main files in it.

| Path | What it is |
| --- | --- |
| `config.json` | The example layout. Both versions read it, unless `OMB_CONFIG` names another file or `local/config.json` exists ([Layout file](Layout-File)). |
| `ahk/` | The AutoHotkey version. |
| `ahk/main.ahk`, `ahk/config.ahk` | The entry point, which includes the overlay's libraries (`ui`, `io`, `assets`) and `config.ahk`; and the file that includes the other libraries and the command files, reads the layout and registers the layout's hotkeys and hotstrings (`RegisterConfigHotkeys`). |
| `ahk/lib/` | The classes and functions behind the macropad: `ui.ahk` (the overlay, `LayerSelectGui`), `io.ahk` (Fn and the macro keys), `layout.ahk`, `layer.ahk`, `macro.ahk`, `key.ahk`, `label.ahk`, `icon.ahk` and `assets.ahk` (icon sets), `json.ahk` (the JSON parser), `create_image_button.ahk` (`CreateImageButton()`, which draws the images on the buttons). [How the AutoHotkey version works](How-the-AutoHotkey-Version-Works) maps it. |
| `ahk/commands/` | The commands: `helper.ahk`, `media.ahk`, `power.ahk`, `windows.ahk`, and `custom/` for the programs and examples (`chrome.ahk`, `ssh.ahk`, `vscode.ahk`, `vsstudio.ahk`, `automation.ahk`, `examples.ahk`). [Commands](Commands) lists them. |
| `ahk/tests/` | Scripts the Pester tests run (`json_check.ahk`, `dump_config.ahk`, `automation_check.ahk`) and `e2e/`, the stand-in windows, helper scripts and launcher of the end-to-end test. |
| `powershell/` | The PowerShell version, its tests and its docs. |
| `powershell/main.ps1`, `launch.vbs`, `config.ps1` | The entry point, the launcher that starts it with no console window, and the loader of the layout. |
| `powershell/lib/` | The engine and everything under it: `Engine.ps1` (modes, Fn, layers), `Overlay.ps1`, `Model.ps1` (the layout classes and the DSL), `ConfigJson.ps1`, `Hotkeys.ps1`, `AhkSyntax.ps1`, `Input.ps1` and `Send.ps1` (keys), `Pump.ps1` (waits that keep the UI alive), `Instance.ps1`, `Tray.ps1`, `Assets.ps1`, `Native.ps1` and `Interop.ps1` (Win32), the window and screen helpers (`Window.ps1`, `WindowOps.ps1`, `WinTitle.ps1`, `Screen.ps1`, `Sound.ps1`), and `cs/`, the C# that `Interop.ps1` compiles. [How the PowerShell version works](How-the-PowerShell-Version-Works) maps it. |
| `powershell/commands/` | The same commands as `ahk/commands`, in PowerShell, with the same file names. |
| `powershell/tests/` | The Pester suite (`*.Tests.ps1`), `run.ps1` that runs it, `helpers/` and `tools/`. |
| `powershell/README.md`, `powershell/docs/ahk-builtins.md` | The offline guide to the PowerShell version, and the table of AutoHotkey built-ins it ports (tests read it). Both are copied into every folder the configurator sets up, so they stay in the repository. |
| `img/` | Icon sets, one folder per icon (a set in `local/img/` of the same name is used first; `ahk/lib/assets.ahk` and `powershell/lib/Assets.ps1` resolve both, with the sized pictures and empty frames). Also `template/` (the frame pictures the configurator's frames are measured from), the `empty*.png` frames, `icon.svg` and `logo.svg`, and the `icon.ico`, `logo.ico` and `logo.png` made from them. [Icon sets](Icon-Sets) describes them. |
| `qmk/` | The VIA/QMK layout of the EPOMAKER EK21 keypad this was built for. |
| `scripts/` | The config validator (`validate-config.mjs`, and `validate-config-core.mjs` that the configurator imports too), the private-details check (`check-private.mjs`), the version and release scripts that CI runs (`ci-version.mjs`, `ci-release.mjs`, see [Releasing](Releasing)) and a test beside each. |
| `configurator/` | The web and desktop configurator (React, Vite, TypeScript, Electron). `src/` is the page, `electron/` the desktop shell, `scripts/` the build scripts, `test/` the test helpers, `e2e/` the desktop-app tests. [Configurator architecture](Configurator-Architecture) maps it. |
| `Dockerfile`, `docker/` | The configurator's Docker images. See [Docker](Docker). |
| `docs/` | The pictures the wiki and the readme show (`docs/img/`). The documents themselves are this wiki. |
| `Jenkinsfile`, `sonar-project.properties`, `ci/` | CI and the Jenkins job definition. See [Continuous integration](Continuous-Integration). |
| `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE` | The changelog (Jenkins reads it), the contribution guide, and the licence. |
| `local/` | Yours, ignored by git ([Your own files](Your-Own-Files)). |
| `results/`, `coverage/` | Test and coverage output of CI and local runs, ignored by git. |

## Where do I change X?

| To change | Start in |
| --- | --- |
| A command, in both versions | `ahk/commands/<file>.ahk` and `powershell/commands/<file>.ps1`, the function with the same name in each. Then the end-to-end table `powershell/tests/helpers/EndToEndCases.ps1`. [Adding a command](Adding-a-Command) has the steps. |
| Which command files AutoHotkey loads | The `#Include` lines of `ahk/config.ahk`. The PowerShell version loads `powershell\commands`, then `local\powershell\commands`, itself (`powershell/main.ps1`). |
| What a PowerShell command may call from AutoHotkey | `powershell/lib/` (the ports) and `powershell/docs/ahk-builtins.md`, which `BuiltinMap.Tests.ps1` and `HelpBlocks.Tests.ps1` read. [Writing commands](Writing-Commands) says how ports are used. |
| The overlay (what each key shows) | AutoHotkey: `ahk/lib/ui.ahk`, `label.ahk`, `key.ahk`. PowerShell: `powershell/lib/Overlay.ps1`. The configurator's preview: `configurator/src/core/overlay.ts` and `configurator/src/ui/OverlayPreview.tsx`. |
| What Fn and the macro keys do | AutoHotkey: `ahk/lib/io.ahk`. PowerShell: `powershell/lib/Engine.ps1`. |
| A field of the layout file | Both readers, the validator and the configurator. [Adding a layout option](Adding-a-Layout-Option) lists them all. |
| What counts as a valid layout | `scripts/validate-config-core.mjs`. It has no Node imports, so the command line (`scripts/validate-config.mjs`) and the configurator (`configurator/src/core/config/validate.ts`) share one set of rules. |
| Hotkeys and hotstrings | AutoHotkey: `RegisterConfigHotkeys` in `ahk/config.ahk`. PowerShell: `powershell/lib/Hotkeys.ps1` and `AhkSyntax.ps1` (the AutoHotkey spelling of keys, hotkeys and hotstrings). |
| Where an icon is looked for | `ahk/lib/assets.ahk` and `icon.ahk`, `powershell/lib/Assets.ps1`, and `configurator/src/core/iconIndex.ts`; `Assets.Tests.ps1` tests the PowerShell rules. |
| A configurator tab | `configurator/src/ui/<Name>Tab.tsx`, and `TABS` in `Header.tsx` for the tab list. The edits it makes are functions in `core/config/ops.ts`. |
| What a configurator edit does to the layout | `configurator/src/core/config/ops.ts`. |
| The Commands tab: what a function's card shows | `core/languages/ahk.ts` and `ps.ts` (the doc-block parsers) and `core/commands/dictionary.ts`. |
| A name a new command may not take | `configurator/src/core/commands/reservedNames.ts`. |
| The update rules (what is replaced, kept or removed) | `configurator/src/core/update/plan.ts` and `apply.ts`. |
| Which files a fresh folder gets | `isStarterFile` in `configurator/scripts/starter.mjs`. |
| How the desktop app reaches the disk | `configurator/electron/` (`ipc.ts`, `nodeFolder.ts`) and the bridge type in `configurator/src/platform/electron.ts`. |
| The installer's name and icon | `configurator/electron-builder.yml`. |
| The hotdog and the logo | `img/icon.svg` and `img/logo.svg`, then [Icons and logo](#icons-and-logo). |
| The version number rules | `scripts/ci-version.mjs` ([Releasing](Releasing#the-version-number)). |
| The pipeline | `Jenkinsfile` ([Continuous integration](Continuous-Integration#changing-the-pipeline)). |
| What SonarQube analyses | `sonar-project.properties`. |
| The Docker image or its web server | `Dockerfile` and `docker/Caddyfile` ([Docker](Docker#what-is-in-the-image)). |
| The keypad's firmware layout | `qmk/`. |

## Running the configurator

```
cd configurator
npm install
npm run dev          # the browser version; open the address it prints in Chrome or Edge
npm run electron     # the desktop app, built and started
npm run dist         # the Windows installer and portable exe, into configurator/release/
```

Press **Open folder** and pick this repository.

Other scripts in `configurator/package.json`: `npm run build` (the type check and the production build, into `configurator/dist/`), `npm run preview` (serves that build), `npm run lint` (ESLint) and `npm test`, `npm run test:browser` and `npm run test:electron` ([Testing](Testing)).

The page carries the repository's scripts and icons as the starter copy it sets up new folders from. The Vite plugin `configurator/scripts/starter.mjs` reads them from the repository root at build time, so a change to `ahk/`, `powershell/`, `img/` or `config.json` shows in the configurator after the next build.

## Icons and logo

`img/icon.svg` is the hotdog; `img/logo.svg` is the hotdog on a key. Three files are made from them: `img/icon.ico`, the hotdog, is the tray icon of both macropad versions; `img/logo.ico`, the logo, is the icon of the desktop app (its program, its installer, its window and its taskbar button: `configurator/electron-builder.yml` and `configurator/electron/main.ts`); and `img/logo.png` is the logo at 512 px, which the web page shows beside `img/logo.svg` as its icon (`configurator/index.html`). The page and the desktop app have the same icon, and a running macropad keeps another, so the two are told apart in the taskbar and the tray. After editing an SVG:

```
cd configurator && node scripts/make-icon.mjs
```

The script draws with the Chromium that Playwright installs for the browser tests (`npx playwright install chromium`), so there is nothing else to install.

`docs/img/icon.png` is the hotdog at 400 by 400 pixels: the picture of the hotdog Studio organisation on GitHub. Nothing in the project reads it, and `make-icon.mjs` does not remake it. It lies in `docs/img`, not `img`, so a folder the configurator sets up does not get it.

## Keeping private details out of git

`local/denylist.txt` lists strings that must never be committed, one per line. `scripts/check-private.mjs` fails when one would reach git. Run it from git hooks so nothing slips through:

```
printf '#!/bin/sh\nexec node scripts/check-private.mjs --staged\n' > .git/hooks/pre-commit
printf '#!/bin/sh\nexec node scripts/check-private.mjs --pre-push\n' > .git/hooks/pre-push
node scripts/check-private.mjs --history          # check every commit
```

The list is case-insensitive substrings, one per line, with `#` starting a comment; without a list the script checks nothing. `--staged` checks the staged files, `--pre-push` what a push sends, and `--history` every file, message and author email in the commits `git rev-list` lists (every commit by default: `--all`). It exits 0 when clean and 1 with one line per finding.
