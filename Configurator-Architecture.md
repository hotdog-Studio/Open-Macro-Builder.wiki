How the configurator's code is put together. The configurator (`configurator/`) is one React app that runs two ways: in a browser tab, and inside an Electron window as the desktop app. This page is the map. [Development](Development) covers setup and running it, and [Testing](Testing) covers its tests.

## The layers

```
src/ui        what you see: the tabs, the pad grid, the dialogs
src/state     what is open and what has changed: one reducer, and the actions that load and save
src/platform  how a folder is opened and remembered: one interface, a browser and an Electron version
src/core      the rules: reading, checking, editing and writing the layout and the command files
electron/     the desktop shell: the window, and file access on behalf of the page
```

Each layer of `src/` uses only the ones below it. `electron/` is apart: it is the desktop shell, not a layer of the page, and it uses `src/core` (folder names and paths, the `FolderAccess` type, the allowed links, the language ids, `messageOf`) and types of `src/platform` (the bridge and the syntax report), but never `src/state` or `src/ui`.


```mermaid
flowchart TD
    UI["src/ui: tabs, pad grid, dialogs"] --> STATE["src/state: reducer and actions"]
    STATE --> PLATFORM["src/platform: browser or Electron folder access"]
    STATE --> CORE["src/core: parse, check, edit, write"]
    UI --> CORE
    PLATFORM --> CORE
    SHELL["electron/: window, file access, macropad control"] -. "uses core and platform types" .-> CORE
    PLATFORM -- "window.omb bridge" --> SHELL
    CORE --> VALIDATOR["scripts/validate-config-core.mjs, the repository's validator"]
```

Reading the arrows: an arrow from A to B means A imports B. `src/ui` may import `src/state`, `src/platform` types and `src/core`; `src/state` imports `src/platform` and `src/core`; `src/platform` imports `src/core`; `src/core` imports nothing above it. `src/ui` and `src/state` import only the types of `src/platform`: the entry file, `src/main.tsx`, is the one file of the page that imports its code, and it calls `detectPlatform` to choose the platform the rest is handed. The one arrow that is not an import is the bridge: in the desktop app `src/platform/electron.ts` calls `window.omb`, which the preload script of `electron/` exposes.

## A map of `configurator/src`

One line for each folder and its main files. Test files sit beside the file they test and are left out.

### `src/core/config`: the layout

| File | What it holds |
| --- | --- |
| `model.ts` | The types: `Workspace` (`fn`, `keys`, `slots`, the `parked` layers, `options`, `hotkeys`, `hotstrings`, `extra` for unknown fields kept in source order, and the load `notices`), `PadKey`, `Layer`. |
| `parse.ts` | `parseConfig(text, path)`: `config.json` into a `Workspace`; throws `ConfigError`. |
| `ops.ts` | Every edit as a function from one workspace to the next (`addKey`, `moveKey`, `addLayer`, `parkLayer`, `removeKey`, `setMacro` and so on), and the lookups the UI uses (`findLayer`, `layerOnKey`, `macroLabel`, `removalImpact`). An op that can be refused returns `{ ok: false, reason }`. |
| `validate.ts` | `checkWorkspace(ws, context)`: the errors that block a save and the warnings that do not. It wraps `scripts/validate-config-core.mjs` and adds what needs the folder (icon sets, command lists). |
| `write.ts` | `writeConfig(ws)`: the workspace back into JSON, in the layout file's own style (one line for a short object). |

### `src/core/folder`: files without a file system

| File | What it holds |
| --- | --- |
| `types.ts` | `FolderAccess`: `readBytes`, `writeBytes`, `list` and `remove`. |
| `memory.ts` | `MemoryFolder`, the in-memory `FolderAccess` the tests use. |
| `path.ts` | `normalizePath` (relative, forward slashes, no `..`), `PathError`, `compareText`, `byName`. |
| `name.ts` | `folderNameError`: what a new folder's name may not be (reserved Windows names, forbidden characters, length). |
| `textFile.ts` | `TextFile` (text, line endings, the version it was read at) with `readTextFile`, `writeTextFile`, `newTextFile`; `ConflictError` when the file changed meanwhile and `EncodingError` for a file that is not UTF-8. |
| `hash.ts` | `hashBytes`: SHA-256 as hex, which is a file's version. |

### `src/core/languages`, `src/core/commands`: command files

| File | What it holds |
| --- | --- |
| `languages/types.ts`, `index.ts` | `LangId` (`ahk`, `ps`), the `Language` shape and `LANGUAGES`: for each language its file extension, its shared and personal command folders, its library folder, the files to ignore, the function finder, the starter text of a new file or command, and the editing of the include list. |
| `languages/ahk.ts`, `ps.ts` | One language each: finding the command functions in a file and reading a function's doc block. |
| `languages/scan.ts` | `scanCommands`, `scanLibrary`, `commandCatalog`, `commandFileAt`, `commandFilePath`: reading a folder's command files and library into the catalog. |
| `commands/pairs.ts` | `commandPairs`: the AutoHotkey file and the PowerShell file of one name, in the `yours` or `shared` group. |
| `commands/files.ts` | `newFilePath`, `checkNewFile`: where a new command file goes and why a name is refused. |
| `commands/newCommand.ts` | `COMMAND_NAME` and the starter block that **New command** adds to a file's unsaved text. |
| `commands/outline.ts` | The outline of a file pair: each command, its line and description in each language. |
| `commands/usage.ts` | `keysUsing`: the keys of the layout that run a command. |
| `commands/dictionary.ts` | `buildDictionary`, `listSections`: what a command file can call, for the card and the right panel. |
| `commands/reference.ts`, `ahkReference.ts`, `reference/autohotkey.ahk` | The bundled reference of AutoHotkey's own functions. |
| `commands/reservedNames.ts` | Names a command cannot have because AutoHotkey already uses them. |

### `src/core/icons`, `src/core/iconIndex.ts`: icon sets

| File | What it holds |
| --- | --- |
| `iconIndex.ts` | `scanIcons`: the icon sets (`local/img` before `img`) and the `empty_<w>x<h>.png` files of a folder; `STOCK_ICONS` before one is read. |
| `icons/recipe.ts` | `IconRecipe`, what a set's `icon.json` saves so it can be drawn again, `Fit`, size names, `parseRecipe` and `writeRecipe`, and `iconSetNameError`. |
| `icons/frames.ts`, `frameTiles.ts` | Drawing a key's frame in each state; `frameTiles.ts` holds the frames of the shipped `img/template` pictures, measured from them. |
| `icons/generate.ts` | Drawing a set's files from a picture and a recipe (`renderSet`, `renderSize`) and the empty frames (`renderEmptyFrame`). |
| `icons/rgba.ts` | A picture as plain 8-bit RGBA, with `blank`, `crop`, `over` and `resize`. |
| `icons/usage.ts` | Which layers use an icon set. |

[Icon sets](Icon-Sets) describes the files and the lookup order.

### `src/core/update`: bringing a folder up to date

| File | What it holds |
| --- | --- |
| `fingerprint.ts`, `canonical.mjs` | A file's fingerprint and the byte rule behind it (`canonical.mjs` is plain JavaScript because the build script uses it too). |
| `manifest.ts` | Reading and writing `omb-manifest.json`. |
| `history.ts`, `knownReleases.json` | The fingerprints of the releases before the manifest. |
| `version.ts` | Comparing versions (`-dev` adds nothing). |
| `plan.ts` | `planUpdate`: what an update would replace, add and remove. Writes nothing. |
| `apply.ts` | `applyUpdate`: carries a plan out. |
| `includeList.ts` | Reading and editing the `#Include` lines of `ahk/config.ahk`. |
| `lostCommands.ts` | Which commands the layout runs that an update would leave undefined. |

### The other `src/core` files

| File | What it holds |
| --- | --- |
| `starter.ts` | `writeStarter`: the starter files, then the manifest, then `config.json`. |
| `repo.ts` | `inspectFolder`: is this folder a setup, empty, or something else. |
| `overlay.ts` | Where each key sits on the overlay, shared by the grid and the preview. |
| `keyNames.ts` | `ahkKeyName`: a browser key code to an AutoHotkey key name, which the Pad shape tab uses when you press a key. |
| `settings.ts` | `local/configurator.json`: the versions you run (`languages`). |
| `links.ts` | The fixed list of outside addresses the desktop app may open, and `isAllowedLink`. |
| `message.ts` | `messageOf`: the message of whatever was thrown. |

### `src/platform`

| File | What it holds |
| --- | --- |
| `types.ts` | `Platform`: opening and restoring a folder, and in the desktop app watching files, finding and reloading the macropad, checking syntax. |
| `detect.ts` | `detectPlatform`: picks the Electron platform when `window.omb` exists, the browser one when the folder picker exists, else the `UNSUPPORTED` message. |
| `browser.ts` | `BrowserFolder` over the File System Access API; the remembered handle is in IndexedDB. |
| `electron.ts` | The desktop platform over `window.omb`, and the `OmbBridge` type. |

### `src/state`

| File | What it holds |
| --- | --- |
| `store.tsx` | The reducer, its state types (one per screen) and the action types, with the `useApp` and `useEditor` hooks. |
| `actions.ts` | `createActions`: everything that takes time (open, restore, save, reload, command files, icons). |
| `commandsSlice.ts`, `commandActions.ts` | The command files' own state (drafts, the catalog) and the actions on them (create, delete, save). |
| `updateActions.ts` | The update: the background check, the plan and the apply. |
| `macropad.ts` | Finding and reloading the running macropad (Electron only). |
| `starter.ts`, `ahkReference.ts` | Loading the starter and the AutoHotkey reference on demand, as chunks of their own. |

### `src/ui`

| File | What it draws |
| --- | --- |
| `main.tsx` (in `src/`) | Detects the platform and renders `App`. |
| `App.tsx` | Chooses the screen from the state, and stacks the floating bars and the message. |
| `Header.tsx` | The folder name, the tabs (`TABS`), **Open folder**, the save button and the **I run** choice. |
| `OpenScreen.tsx`, `GetStarted.tsx` | The start screen and the guide for newcomers. |
| `ShapeTab.tsx`, `LayersTab.tsx`, `MacrosTab.tsx`, `IconsTab.tsx`, `CommandsTab.tsx` | One file per tab. |
| `PadGrid.tsx`, `dnd.ts` | The pad on the three pad tabs, and what a drop means. |
| `Panels.tsx` | The three panels of a tab (`LeftPanel`, `CentrePanel`, `RightPanel`) and the shared classes (`STYLE`). |
| `OverlayPreview.tsx` | A preview of the overlay. |
| `SaveFlow.tsx` | The dialogs of saving, and the changed-on-disk bar. |
| `UpdateNotice.tsx`, `UpdateDialog.tsx` | The update bar and its dialog. |
| `IconSetEditor.tsx`, `IconControls.tsx`, `IconPreviews.tsx`, `IconEmptyFrames.tsx`, `iconCodec.ts`, `iconFiles.ts`, `useIconWrite.ts`, `useDiskImage.ts`, `useAsset.ts` | The Icons tab's editor, previews, picture decoding and the writing of a set's files. |
| `NewCommandDialog.tsx`, `NewFolderDialog.tsx`, `ConfirmDialog.tsx`, `Toast.tsx` | Dialogs and the message. |
| `DocHover.tsx`, `OtherCommands.tsx`, `UnsetCommands.ts` | The right panel of the Commands tab, and the wording that names the commands the layout runs and no file defines. |
| `code/` | The code editor: `CodeEditor.tsx` (CodeMirror), `highlight.ts` and `ahkMode.ts` (highlighting), `hoverDocs.tsx` and `DocCard.tsx` (the docs card). |
| `DownloadLink.tsx`, `prose.tsx`, `floating.ts`, `useUnsavedGuard.ts` | Small shared pieces. |

### `electron/` and `scripts/`

| File | What it holds |
| --- | --- |
| `electron/main.ts` | The window and its protections. |
| `electron/preload.ts`, `channels.ts` | `window.omb` and the names of its IPC channels. |
| `electron/ipc.ts` | Answers the channels, for the app's own window and paths inside the opened folder only. |
| `electron/nodeFolder.ts` | `FolderAccess` over the real file system (writes through a `.omb-tmp` file). |
| `electron/store.ts` | Remembers the last folder, in `omb-electron.json` in the app's data folder. |
| `electron/macropad.ts`, `syntax.ts`, `watch.ts` | Finding and reloading the running macropad, checking a command file's syntax, and reporting files that change on disk. |
| `scripts/starter.mjs` | The Vite plugin behind `virtual:omb-starter`. |
| `scripts/starter-history.mjs` | Makes `knownReleases.json` from the release tags. |
| `scripts/build-electron.mjs`, `run-electron.mjs` | Bundle and start the desktop shell. |
| `scripts/make-icon.mjs` | Remakes the icons from the SVGs ([Development](Development#icons-and-logo)). |

## How state flows, from opening a folder to saving

The state is one reducer in `src/state/store.tsx`, and the `screen` field says what shows: `open` (the start screen), `pick-config` (no `local/config.json` yet), `setup` (an empty folder), `pick-language` (which version do you run?) or `edit` (the editor). Everything that takes time is in `createActions` (`src/state/actions.ts`), which dispatches the plain actions the reducer handles.

1. **Opening.** On start the app calls `restore()`, which reopens the folder from last time or offers **Reopen** when the browser needs a click to grant permission again. **Open folder** calls `openFolder()`, which asks the platform for a folder. Both end in `load(folder)`.
2. **Inspecting.** `inspectFolder` (`core/repo.ts`) tells an empty folder (the `setup` screen asks to set up a fresh copy, then `writeStarter` copies it in and the folder is loaded), a folder that is not a setup (the start screen says why), a setup that has only `config.json` (the `pick-config` screen offers to make `local/config.json` as a copy of it) and a setup with a layout to edit.
3. **Reading.** `readSession` reads `config.json` or `local/config.json` (`readTextFile`), parses it (`parseConfig`), scans the command files (`scanCommands`), the icon sets (`scanIcons`) and the library (`scanLibrary`), and builds the catalog (`commandCatalog`). A command file that is not UTF-8 is listed but never edited, and the load notices say so.
4. **Settings.** `loadSettings` reads `local/configurator.json`. Without it, the desktop app asks the platform which macropad versions are installed (`installedLanguages`) and takes the first; the browser cannot tell, so the `pick-language` screen asks.
5. **Opened.** `opened()` dispatches `loaded`, which puts the session in the state (the workspace being edited, `ws`, and the workspace as last saved, `saved`, are the same object). It then holds the folder and the config file, starts watching the files (desktop only) and begins the update check in the background, which never delays opening.
6. **Editing.** The UI calls an op from `core/config/ops.ts` and dispatches `{ type: 'edit', ws }`. The Save button is on while `ws` differs from `saved`. Edits to command files are separate: `editCommand` keeps a draft per file, so a save or a reload sees it before React does.
7. **Saving.** `save()` runs `trySave`: `checkWorkspace` (errors open the `blocked` dialog and nothing is written); then it reads the file on disk and compares its hash with the version the app holds (a difference opens the `conflict` dialog, unless the person chose **Overwrite anyway**); then it writes the disk's old bytes to `<file>.bak` and the new text (`writeConfig`) through `writeTextFile`, which refuses again if the file changed in between. The `saved` action stores the new file version and makes `saved` equal `ws`. Warnings show in the after-save dialog, and in the desktop app `offerReload` looks for the running macropad and adds **Reload macropad**.
8. **Changes from outside.** The desktop shell's `watch` reports a changed file; an event for the config file calls `recheck()`, any other calls `recheckCommands()`. A file with unsaved edits keeps them and gets a changed-on-disk bar. **Reload from disk** (`reloadFromDisk`) drops the edits and reads everything again.

A file written by the app goes through `FolderAccess.writeBytes`, which replaces the file atomically: the desktop shell writes a `.omb-tmp` file and renames it, and a stop in between leaves that file behind ([Your own files](Your-Own-Files) lists it).

## Where to change what

| To change | Look in |
| --- | --- |
| What a layout edit does (a new operation on keys or layers) | `core/config/ops.ts`, then the tab in `src/ui` that calls it, then `core/config/ops.test.ts`. |
| What the configurator accepts or refuses in `config.json` | `scripts/validate-config-core.mjs` (shared with the command line), `core/config/validate.ts` for what needs the folder, `core/config/parse.ts` and `write.ts` for reading and writing a new field ([Adding a layout option](Adding-a-Layout-Option)). |
| What the Commands tab shows for a function | `core/languages/ahk.ts` and `ps.ts` (the doc-block parsers), `core/commands/dictionary.ts`, `ui/code/DocCard.tsx`. |
| What an update replaces, keeps or removes | `core/update/plan.ts` and `apply.ts`, and `configurator/scripts/starter.mjs` for which files are in the starter at all. |
| A new way to reach a folder (a platform) | `platform/types.ts`, then a file like `platform/browser.ts`, and `detect.ts`. |
| A new thing the desktop shell does for the page | `electron/channels.ts`, `electron/ipc.ts`, `electron/preload.ts`, `src/platform/electron.ts` (the bridge type) and `src/platform/types.ts`. |
| The look of a tab | The tab's file in `src/ui`, and the pictures in `src/ui/__screenshots__` ([Testing](Testing#the-pictures-of-the-pad)). |

## `src/core`: the rules

Plain TypeScript with no React, no browser and no Node in it. ESLint enforces that (`eslint.config.js`), which is why all of it can be unit-tested without a screen.

- `config/`: the layout. `parse.ts` reads `config.json` into a `Workspace` (`model.ts`), `ops.ts` holds every edit as a function from one workspace to the next (move a key, swap two layers, set a macro), `validate.ts` checks it, and `write.ts` turns it back into JSON.
- `folder/`: `FolderAccess`, the four things the app needs from a folder: read a file, write a file, list a directory, remove a file. Everything above reads and writes through it. `memory.ts` is the in-memory version the tests use.
- `languages/`: what the app knows about AutoHotkey and PowerShell: finding the command functions in a file, and building the catalog of commands from both languages' folders. The parsers also read a function's doc block (`/** */` in AutoHotkey, `<# #>` or a run of `#` notes in PowerShell) and build its usage line, and `scanLibrary` reads the library: the `.ps1` files directly in `powershell/lib`, not its subfolders (the configurator does not read AutoHotkey's library, `ahk/lib`: its language has no `libraryDir`). It reads each file's functions with the same parser as a command file, and takes the file's title from its first line when that is a `#` comment other than `#requires`, `#region` or `#endregion`, else from the file name. Command files come in pairs: the AutoHotkey file and the PowerShell file of the same name, such as `media.ahk` and `media.ps1`. Library files are not matched up that way; each is read on its own.
- `commands/dictionary.ts`: what a command file can call. `buildDictionary` lists the functions of the file shown, then your other command files, then the shared ones, then the library, then the bundled reference of the language's own functions, and a name resolves to the first of them (unsaved text stands in for its file). So a function of the folder named like a built-in wins in the card, as it does in AutoHotkey, which calls the script's function in place of its own. `listSections` groups the same entries for the right panel: the folder's functions to call, the commands of other files, and the reference's groups last. An entry's source (`DictSource`) is a file and a line, or the reference, with the function's page and what the PowerShell version uses in its place.
- `commands/reference.ts`, `commands/ahkReference.ts` and `commands/reference/autohotkey.ahk`: the bundled reference of AutoHotkey's own functions that a macropad uses: the ones `powershell/docs/ahk-builtins.md` names, except the 12 that `reference.test.ts` lists with the reason each has none; every one the shared command files call or the reference's own examples call; and everyday text functions. A built-in that a function of the shared scripts hides is one of those 12, since the scripts can never reach it: `Shutdown`, hidden by the `Shutdown` command of `ahk/commands/power.ahk`. The `.ahk` file is a declarations file, never run: an empty function per built-in under a `/** */` block, read by the same parser as a command file, so it comes with the app and never goes into a folder, whatever the folder's age. It has three tags of its own: `@group` (the heading it is listed under, one of `REFERENCE_GROUPS`), `@powershell` (what the PowerShell version uses, from `ahk-builtins.md`) and `@see` (its page at autohotkey.com/docs/v2). `readReference` (`reference.ts`) reads it, ordered by group. `ahkReference.ts` imports the file as text (`?raw`) and holds the result, `AHK_REFERENCE`; only `loadAhkReference` (`state/ahkReference.ts`) imports that module, on demand, as `loadStarter` does the starter, so the reference is a chunk of its own that the page fetches when the Commands tab first shows. Until it has come, the card and the list go without it; when it cannot be fetched, they stay without it. `state/ahkReference.test.ts` fails when a static import from `main.tsx` reaches it, and `reference.test.ts` checks every entry and fails when a shared command file, or an example, starts to call a built-in that has none.
- `overlay.ts`: where each key sits on the overlay, shared by the grid and the preview.
- `links.ts`: the addresses the desktop app may hand to the default browser, and `isAllowedLink`, which the desktop shell asks before it opens one.
- `starter.ts`: `writeStarter` copies the starter files into an empty folder through `FolderAccess`, then the manifest (below), and `config.json` last, so a copy that stopped part-way is not mistaken for a finished one. `repo.ts` (`inspectFolder`) tells an empty folder apart from a setup and from anything else.
- `update/`: bringing the scripts of a folder up to date from the app's copy. `fingerprint.ts` gives a file's fingerprint: the SHA-256 of its bytes with each CRLF read as LF (`.png` and `.ico` files as they are), and for `ahk/config.ahk` without the lines that include a shared command file. `canonical.mjs` holds those bytes' rule in plain JavaScript, because the build script uses it too. `manifest.ts` reads and writes the manifest, `history.ts` reads the known releases, and `version.ts` compares versions. `plan.ts` (`planUpdate`) compares a folder with the app's copy and says what an update would replace, add and remove, and which files the person changed or deleted; it writes nothing. `apply.ts` (`applyUpdate`) carries a plan out, and `includeList.ts` reads and edits the `#Include` lines of `ahk/config.ahk`. That file counts as changed by the person when its body differs, or when an AutoHotkey command file in the folder (a shared one or one of the person's own) has no `#Include` line in it: the person switched that command off. Two are not counted: a command file the update removes, which the folder will not hold afterwards, and a command file of the app's copy that the folder holds as the app has it but had no record of (the manifest names it as deleted, or in neither its files nor its offers; without a manifest, no release shipped it), which mainly an update that stopped before writing `ahk/config.ahk` leaves without its line; the update puts that line in. An untouched `ahk/config.ahk` is rewritten with a line for each command file the folder will hold; a changed one is kept, and only gets a line for each command file the update adds and loses the line of each it removes. `apply.ts` reads the file again just before writing, and keeps it when a line was taken out since the plan.

The starter is `config.json`, `ahk/`, `powershell/` and `img/` of the repository, without any `tests` or `local` folder and without `.xcf`, `.bak` and `.omb-tmp` files. `configurator/scripts/starter.mjs` is a Vite plugin that reads them at build time and serves them as the virtual module `virtual:omb-starter`; `state/starter.ts` (`loadStarter`) imports it on demand, so the page fetches that separate chunk (about 1.2 MB of files, carried as base64 in the chunk) only when a folder is set up or updated. A second module, `virtual:omb-starter-index` (`loadStarterIndex`), holds only the version of the app's copy and the fingerprint of each file, which is all a check needs. The version is `APP_VERSION` when the build is given one, else `<MAJOR>.<MINOR>.0-dev` from `configurator/package.json`.

The checks in `validate.ts` are the repository's own validator, `scripts/validate-config-core.mjs`, imported from outside `configurator/`. The configurator and `node scripts/validate-config.mjs` therefore cannot disagree about what a valid layout is.

### The manifest and the known releases

A folder the configurator set up or updated holds `omb-manifest.json` in its root: the version of the app that last wrote its shared files; for each shared file, the fingerprint of the app's copy it last wrote or found there (a changed file the person kept keeps its earlier entry, if it had one); the command files the person deleted (through the Commands tab, or, in a folder from before the manifest, missing at its first update and not ticked), and those the update found gone when it looked again just before writing; and, for each changed file the person kept at an update, the fingerprint of the app's copy they were offered then. A file that still has the manifest's fingerprint is untouched. The Commands tab records there a delete of any file in `ahk/commands` or `powershell/commands`, whether or not the manifest names that file among its files (`state/commandActions.ts`), and takes the entry out when the file is created again. The starter never carries a manifest, and `.gitignore` names it.

Folders set up by 1.0.2 to 1.0.5 have no manifest. For them, `update/knownReleases.json` holds the fingerprints of every file those releases shipped, made from the release tags by `node configurator/scripts/starter-history.mjs`. A file with one of them is an untouched file of that release, and a missing command file that a release shipped counts as deleted by the person.

Versions compare as three numbers, and `-dev` adds nothing, so a development build counts as the first release of its line (`<MAJOR>.<MINOR>.0`) and older than every later one. It never offers its scripts to a folder a later release of its line wrote: a folder whose manifest names a version newer than the app's, or, without a manifest, whose files are of a newer release and differ from the app's copy, gets a notice saying so and no update. A folder the `.0` release wrote counts as the same version, so where its files differ from the build's they are offered.

## `src/platform`: opening a folder

`Platform` (`types.ts`) is what differs between the two ways of running: opening a folder, restoring the one from last time, and, in the desktop app only, watching files, finding and reloading the running macropad, and checking a command file's syntax. `detect.ts` picks the version at startup.

- `browser.ts` uses the File System Access API (`showDirectoryPicker`) and remembers the folder handle in IndexedDB. Only Chromium browsers have that API, and only on `https://` or `localhost`.
- `electron.ts` talks to the desktop shell through `window.omb`, the bridge the preload script exposes.

`createFolder(name)` makes a new folder and opens it: the browser version asks for the place with `showDirectoryPicker` and creates `<place>/<name>`, the desktop app shows a native folder picker and does the same (`electron/ipc.ts`).

## `src/state`: what is open

`store.tsx` holds the state in one reducer: which screen is showing, the workspace being edited, the workspace as last saved, the selected key and layer, and the dialogs. `actions.ts` has everything that takes time: opening and restoring a folder, saving with a check that the file has not changed on disk, reloading. The command files have their own slice and actions. The `loaded` action carries the tab the editor opens on: Pad shape, or Get started straight after a fresh setup.

An edit is always `dispatch({ type: 'edit', ws: someOp(ws, ...) })`: an operation from `core/config/ops.ts` makes the next workspace, and the reducer keeps it.

`updateActions.ts` holds the update. Once a folder has opened, `opened` in `actions.ts` starts its check in the background, so opening never waits for it: it runs `planUpdate` against the app's copy and sets the state's `update` when there is something new to offer, or shows a notice when the folder is newer than the app. A folder with a `.git` entry in its root is never checked. Pressing **Update** waits for the Commands tab's work in flight, makes the plan again, loads the app's files and runs `applyUpdate`; nothing may open, close or reload a folder until the outcome is shown. When the update may have changed the shared files, they are scanned again, as after a change from outside, before the outcome shows, so the dialog checks the layout against the command lists the update left. The outcome also records (`after`) the commands the layout runs that what was carried out took away, told by the command lists of the press and the app's files, and whether the scan of the command lists landed (`recheckCommands` says so; a scan that throws, or is dropped for a save in flight, did not). `appCommandFiles` reads the command files of the app's copy (`commandFilesIn` in `core/languages/scan.ts`, from the files `loadStarter` gives) for the dialog's warning.

## `src/ui`: what you see

One file per tab (`GetStarted`, `ShapeTab`, `LayersTab`, `MacrosTab`, `CommandsTab`), plus the pieces they share.

`GetStarted.tsx` is the guide for newcomers. `OpenScreen.tsx` shows it too, before any folder is open, so it reads only what `useApp()` gives and takes the folder's name and the versions to describe as props.

`Toast.tsx` shows the one message the store holds (`banner`) as a floating toast. A notice or a refused action leaves by itself. A failure stays until dismissed, and so does a notice raised while a folder loads.

`UpdateNotice.tsx` is the bar that says a folder's scripts are older than the app's, with **Review the update** and **Not now**. It floats at the top of the content area, under the changed-on-disk bar (`OutsideChangeBar` in `SaveFlow.tsx`) and above the message: the three stand in one stack in `App.tsx` that takes no room and no clicks (only the bars and the message in it do), so nothing in the page moves when one comes or goes. `UpdateDialog.tsx` is the dialog behind it: what the update would replace, add and remove, a tick box for each file the person changed or deleted, then what came of it. When the layout runs a command (on a key of a layer on a key, a hotkey, or a hotstring with the X option, as the layout check counts them) that a file defines now and none would after the update with the ticks as they are (`lostCommands` and `commandFilesAfter` in `core/update/lostCommands.ts`, with the layout check's `definedNames`), the plan names it, where it runs, and the language that loses it when the person runs both and only one does. **Update** is off until the app's command files have been read and the layout checked against them (`useAppCommandFiles` in `UpdateDialog.tsx`), and stays off, with a line that says so, when they could not be read. The outcome names every command the layout runs that the rescanned lists leave undefined (`undefinedCommands`) and those the update took away, and offers no **Reload the macropad** while there is one, while the scan did not land, or while what the update took away could not be compared with the layout (`after.rescanned` and `after.compared` of the offer). While the dialog is open, everything behind it is `inert` (`App.tsx`).

`DocCard` (`code/DocCard.tsx`) is the one card of a function's docs; for a function of the reference it ends with what the PowerShell version uses and the page's address, as text. `hoverDocs` shows it over a name in the code editor. In the right panel, `DocHover.tsx` owns the one card for both of its lists, the outline of the file's commands and `OtherCommands` (what a command can call): `CommandsTab` wraps both in its `DocHoverProvider`, each row asks for the card through `useDocHover`, and the card is shown beside the panel, so a row of one list never leaves a card of the other up.

`PadGrid.tsx` draws the pad on all three pad tabs and owns the drag and drop, built on [dnd-kit](https://dndkit.com/):

- `dnd.ts` decides what a drop means (`dropAction`) and carries it out (`applyDrop`). It is plain functions, tested without a browser. The keyboard goes through the same functions (`nudgeAction`), so a drag and its keyboard equivalent cannot drift apart.
- `collide` in `PadGrid.tsx` decides what the pointer is over. A key being moved lands on the square nearest its top-left corner; anything else lands on what is under the pointer, counting a key's label strip and the small gap around it, and ignoring anything scrolled out of sight behind a side panel.

## `electron/`: the desktop shell

- `main.ts` creates the window: sandboxed, context-isolated, no Node in the page, navigation and new windows refused. A link on the list in `src/core/links.ts` is passed to the default browser, and its window is refused like any other.
- `preload.ts` exposes `window.omb`, a small fixed set of functions, and nothing else.
- `ipc.ts` answers them. It accepts calls only from the app's own window, and file paths only inside the folder the user opened.
- `nodeFolder.ts` is `FolderAccess` over the real file system. `macropad.ts` finds and reloads the running macropad, `syntax.ts` checks a command file with its own interpreter, and `watch.ts` reports files that change on disk.

## Following one drag through

Dragging a command onto a key on the Macros tab:

1. dnd-kit reports the drop to `onDragEnd` in `PadGrid.tsx`, with the ids of what was dragged (`cmd:shared/power/Lock`) and what it was dropped on (`key:k4`), the latter chosen by `collide`.
2. `dropAction('macros', ...)` in `dnd.ts` turns the two ids into `{ type: 'setMacroFromCommand', command: 'Lock', key: 'k4' }`.
3. `applyDrop` calls `setMacro` from `core/config/ops.ts`, which returns a new workspace.
4. `dispatch({ type: 'edit', ws })` stores it. The grid redraws, and the header's Save button turns on because the workspace now differs from the saved one.
5. **Save** runs `actions.save()`: validate, check the file on disk is still the one that was loaded, keep the old file as `.bak`, write the new one through `FolderAccess`.

## What the page may not do

The page never touches the file system or the macropad directly. In the browser it has only the folder handle the user granted. In the desktop app it has only `window.omb`, and `ipc.ts` refuses paths outside the opened folder. The image served by the Docker container adds a Content-Security-Policy that allows the page to load only its own files (`docker/Caddyfile`). The desktop window never leaves the app's own page. The only way out is a link on the fixed list in `src/core/links.ts`, which the shell hands to the default browser.
