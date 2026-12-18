When you open a folder that the configurator set up and the configurator carries newer scripts than the folder holds, a bar offers to update them. This page says what the update does to each kind of file, what happens when it takes away a command your layout runs, and what to do afterwards. A folder made with `git clone` never gets the bar: git updates it.

## What counts as a script

The update covers every file a folder the configurator sets up gets, not only the scripts. That is the example `config.json`, the icons in `img/`, and the files under `powershell/` that are not scripts, such as its `README.md`. On this page, a **script** is any of these files. [Installation](Installation#get-a-copy-of-the-project) lists what a set-up folder holds.

## The bar and the dialog

On opening a folder, in the background, the configurator compares it with its own copy of the scripts. When there is something to offer, a bar says so:

| The folder | The bar says |
| --- | --- |
| Is from an older version | *The scripts in this folder are from version 1.0.4. This app has 1.0.6.* |
| Is from an older version that cannot be told | *The scripts in this folder are from an older version. This app has 1.0.6.* |
| Is from this version but a script is missing or differs | *Some of the scripts in this folder are missing or differ from this app's (1.0.6).* |
| Was last updated by a newer version than the app | A passing message: *This folder was last updated by version 1.0.7, which is newer than this app (1.0.6).* Nothing is offered. |
| Has a `.git` entry | Nothing. A folder kept with git is left to git. |

**Review the update** opens the dialog **Update the scripts in this folder**, and nothing is written until you press **Update**. **Not now** hides the bar until the folder is opened again. A check that fails shows nothing, and the next opening checks again.

## What happens to each kind of file

The dialog counts the files that are replaced, added and removed whatever you tick. Each row has **show** to list its paths. The files you changed or deleted come after, each with a tick box, none ticked at the start.

| Kind of file | What the update does | In the dialog |
| --- | --- | --- |
| One you have not changed | **Replaced** with the new one. | **Replaced N files you have not changed** |
| One the new version has and the folder lacks | **Added**. | **Added N files** |
| One the new version no longer has, and you have not changed | **Removed**. | **Removed N files** |
| One you changed | **Kept**, unless you tick it. A ticked one is replaced, and yours is kept beside it as `<name>.before-update.bak`. | A tick box under *You changed these. They are kept as they are unless you tick them.* |
| One you changed, that the new version no longer has | **Kept**. | Named under **Kept as they are:** after the update, not before |
| A command file you deleted in the **Commands** tab | Stays **deleted**, unless you tick it, which brings it back. | A tick box under *You deleted these. They stay deleted unless you tick them.* |
| Anything under `local/` | Never changed. | *Nothing under local/ is changed.* |

A command file counts as deleted only in the shared command folders, `ahk/commands/` and `powershell/commands/`, through every folder below them.

### `ahk/config.ahk` and its list of command files

`ahk/config.ahk` lists the shared AutoHotkey command files, one `#Include` line each, so it needs more care than the others.

- If you keep your own `ahk/config.ahk`, its list still gets a line for each command file the update adds, and loses the line of each it removes. The dialog says so: *ahk/config.ahk: yours is kept, and its list of command files was brought up to date.*
- If that file is not UTF-8 text and its list needs such a change, the update does not start. It says so and changes nothing. Save the file as UTF-8 and update again.
- Taking out the `#Include` line of a command file that is still in the folder counts as a change to `ahk/config.ahk`, so a command you switched off that way stays off. Ticking `ahk/config.ahk` puts back the `#Include` lines you took out (the dialog says so).
- When the update replaces `ahk/config.ahk` whole, it rebuilds the list so that it names exactly the command files the folder holds afterwards, your own ones in the shared folder included.

## How the update tells what you changed

The configurator keeps a record of what it wrote, `omb-manifest.json` in the folder's root. It writes it when it sets a folder up (since 1.0.6) and again at every update.

```json
{
  "version": "1.0.6",
  "files": { "ahk/commands/media.ahk": "<fingerprint>" },
  "deleted": [ "ahk/commands/custom/ssh.ahk" ],
  "offered": { "powershell/commands/media.ps1": "<fingerprint>" }
}
```

| Field | Meaning |
| --- | --- |
| `version` | The version of the scripts the folder holds. |
| `files` | Each file the app wrote, with the fingerprint of what it wrote. A file whose fingerprint still matches is one you have not changed. |
| `deleted` | Command files you deleted in the **Commands** tab. |
| `offered` | For a changed file you kept at an update: the fingerprint of the app's copy you were shown. The bar does not come back for the same copy. |

The fingerprint is the SHA-256 of a file's bytes, with these exceptions: a text file's CRLF line ends count as LF, `ahk/config.ahk` leaves out the lines that include a shared command file (the app adds those itself when you make a command), and pictures are compared as they are (`configurator/src/core/update/canonical.mjs`).

A manifest that is missing, cut short, edited or not valid counts as none. A folder unzipped from a release's source archive has no record, so its files are recognised only if they are as one of the releases 1.0.2 to 1.0.5 shipped them (`knownReleases.json`). A file the app's copy has in another form that none of those releases shipped either (one that changed in 1.0.6 or later, for example) counts as changed by you, and is kept unless you tick it. Without a record, a command file missing from the folder counts as deleted by you when a release shipped it.

## When your layout runs a command the update removes

Some updates remove a command, for example `SnapThirdsLeft` in 1.0.6. When your layout runs a command that no file would define after the update, the macropad will not start, in either version. The layout can run a command from a key, a hotkey or a hotstring with the `X` option.

Before you press **Update**, the dialog names the command and where it runs, for example `VS Studio · F15` or `Hotkey ^!e`. It does so for the versions ticked under **I run**; a version you run but did not tick there gets no such warning. What to do:

1. **Clear those keys** in the **Macros** tab, and take such hotkeys and hotstrings out of the layout file. Then update.
2. **Or keep the command.** Copy its text before you update. After the update, add it to a file of your own (**Commands** tab, **New file**, **Yours**).

Add the command after the update, not before. Until the update the shared file still defines the name, and AutoHotkey stops on a name defined twice.

The dialog checks your layout against the new scripts before it offers **Update**. **Update** stays off while it checks (*Checking your layout against the new scripts…*), and if it cannot read the new scripts it says *The new scripts could not be read, so nothing can be updated now. Close this and open the folder again to try again.* and updates nothing.

**Update** is also off while a shared command file has unsaved changes: *Save or discard your changes in the Commands tab first.* Unsaved changes in your own files under `local/`, the layout among them, do not block it, because the update never touches `local/`.

## What the update does when you press Update

1. It makes the plan again, because the folder may have changed since the bar appeared, and loads the app's copy.
2. It reads every path it may write or remove once more, just before the first write. A path that changed since the plan is kept, and one that went is left out.
3. It writes in this order: the backups, the files (replaced and added), `ahk/config.ahk`, then the removals. The manifest is written last.

A backup never replaces a file. It is named `<name>.before-update.bak`, then `<name>.before-update.1.bak` up to `.9.bak`, and never plain `<name>.bak`, because the configurator's own saves write that name over and over. If all ten names are taken the update stops before it writes anything and says which ones are in the way.

The first write or removal that fails ends the update with what was done until then. Nothing is rolled back and the manifest is not written, so the folder can hold scripts of two versions. The dialog says where it stopped, and **Try again** carries out the same ticks. When the scripts were written but the manifest could not be, it says that, and running the update again finishes it. **Close** brings the bar back when something is still to offer.

While the update runs, closing or reloading the window asks first, because the update would stop part-way.

## After the update

The dialog says *Updated to 1.0.6: 12 replaced, 1 added, 2 removed.* and then, as they apply:

- **Kept as they are:** the changed files you did not tick, and the changed files the new version no longer has.
- The line about `ahk/config.ahk`, when only its list was brought up to date.
- **Your versions, kept beside the new ones:** the `.before-update.bak` files.
- The commands your layout runs that no file defines, with where they run, and what to clear.

Start the macropad again to use the new scripts. While a macropad started from this folder runs, the desktop app offers **Reload the macropad**. A macropad started from another copy is not found. It is not offered while:

- your layout still runs a command that no file defines;
- the configurator could not read the command files again after the update;
- it could not compare what the update took away with your layout.

In each case the dialog says to open the folder again, or to clear the keys, first.

After the update the configurator reads again what it loads from the shared files: the command lists, the library and the icon sets. It does not read your layout again.

## Where to look in the code

| What | Where |
| --- | --- |
| The check after a folder opens, Update, the outcomes | `configurator/src/state/updateActions.ts` |
| Deciding what happens to each path | `configurator/src/core/update/plan.ts` (`planUpdate`, `stateOf`) |
| Writing it | `configurator/src/core/update/apply.ts` (`applyUpdate`) |
| The record | `configurator/src/core/update/manifest.ts` |
| The fingerprints, and what earlier releases shipped | `fingerprint.ts`, `canonical.mjs`, `history.ts` and `knownReleases.json` (made by `configurator/scripts/starter-history.mjs`) |
| The `#Include` list of `ahk/config.ahk` | `configurator/src/core/update/includeList.ts` |
| Commands the update takes away from the layout | `configurator/src/core/update/lostCommands.ts` |
| The bar and the dialog | `configurator/src/ui/UpdateNotice.tsx`, `UpdateDialog.tsx` |
| What goes into the app's copy | `isStarterFile` in `configurator/scripts/starter.mjs` |

[Configurator architecture](Configurator-Architecture) describes how the app's copy of the scripts is built into the page.
