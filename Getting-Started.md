This page takes you from nothing to a working macropad: a keypad that sends F13 to F24, a layout, a running macropad and your first layer change. It assumes you have read nothing else. Where a step needs more, it links to the page that has it.

## How it fits together

Open Macro Builder has two parts that work together:

- **The macropad** is a small program that sits in the background, in the AutoHotkey or the PowerShell version. It watches the keys F13 to F24 and a key you choose as Fn, and does the work when you press one. If it does not run, your keys do nothing.
- **The configurator** is where you design the pad: its keys, its layers and what each key does. It writes a layout file (`config.json`) that both versions of the macropad read. It presses no keys itself.

How you use the pad:

1. Hold the Fn key. An overlay appears with your layers on it.
2. Still holding Fn, press the key of the layer you want, then let go.
3. Each key now runs the macro it has on that layer.

A layer is one set of macros, such as Media or Chrome. The layout gives each layer to one key, and a layer's macros are matched to the keys by position: the first macro belongs to the first key, and so on.

![The overlay on a numpad](https://github.com/hotdog-Studio/Open-Macro-Builder/raw/develop/img/showcase.png)

## 1. What you need

- A PC with Windows.
- A keypad, or a spare keyboard, whose keys can be set to send F13 to F24. Those are function keys past F12. Windows knows them but ordinary keyboards do not have them, so they are free for the macropad to use. Keypads sold as programmable can usually do this, with VIA, QMK or the maker's own software. A numpad, a QMK or VIA board and a remapped spare keyboard all work.
- A folder for Open Macro Builder to live in: a clone of the repository, or a folder the configurator sets up. [Installation](Installation#get-a-copy-of-the-project) describes both.
- One of the two versions of the macropad. AutoHotkey v2 needs installing; PowerShell is already part of Windows. [Installation](Installation#install-the-version-you-run) says which to take.

You do not need to know either language to use the pad. You need one only to write your own commands ([Writing commands](Writing-Commands)).

## 2. Set up your keypad

Open the software that came with your keypad and set each key to send one of F13 to F24. Set one more key to send Scroll Lock. That is the Fn key, the one you hold to switch layers. Another key will do: you can change it on the **Pad shape** tab, and the macropad reads its name from the layout (`fn.key`).

Two details of how the macropad uses these keys:

- Both versions swallow the Fn key, so holding it does not toggle Scroll Lock on your keyboard. The PowerShell version does this with a low-level keyboard hook ([powershell/README.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/powershell/README.md#how-the-fn-key-is-detected) explains why not `RegisterHotKey`).
- The layout's `keys` list names the macro keys, and the example uses F13 to F24 because those are free on an ordinary keyboard.

### The EPOMAKER EK21

The project was built for the EPOMAKER EK21, a numpad-sized keypad. The repository's `qmk/` folder (a clone has it; a folder the configurator set up does not) has two files for it:

| File | What it is |
| --- | --- |
| `qmk/EPOMAKER_ EK21.JSON` | The VIA definition of the keypad: its name and ids, and the menus for its lighting. |
| `qmk/epomaker_ek21.layout.json` | A saved VIA layout with four layers. Layer 0 is an ordinary numpad. Its `TO(1)` key switches to layer 1, which sends F13 to F24 and Scroll Lock (`KC_SLCK`), and `TO(0)` there switches back. |

The example `config.json` matches that layer 1: its Fn key is `ScrollLock` and two macro keys, `F22` and `F23`, are two units high.

## 3. Make your layout

The macropad loads the first of these that it finds:

1. the file named by the `OMB_CONFIG` environment variable, when it is set (a file that is not there is then an error, and the macropad does not start);
2. `local/config.json`, your own layout;
3. the example `config.json` in the folder's root.

Do not edit the example. Make your own copy:

- **With the configurator** (recommended). Press **Open folder** and pick your folder. When the folder has no `local/config.json`, the configurator offers **Edit a copy in local/**, which copies the example for you and leaves the example as it is.
- **By hand.** Copy `config.json` to `local/config.json` and edit it. [Layout file](Layout-File) describes every field.

The `local/` folder is yours: git ignores it, so your layout and commands never reach the repository ([Your own files](Your-Own-Files)).

The example layout has twelve macro keys (F13 to F24) and layers for media, programs, Chrome, VS Code, VS Code debugging, Visual Studio, examples, Windows and window management, so you can try it before you change anything.

## 4. Design your pad

The configurator's tabs follow the order of the work. The [Configurator](Configurator) page has the detail.

1. **Pad shape.** Arrange the keys the way they sit on your keypad. Select a key to say which keyboard key it sends, or press **Capture by pressing it** and then the key on your pad. Capture works only while the macropad is not running, because a running macropad takes the key before the configurator sees it.
2. **Layers.** Choose which key selects each layer. Drag a layer to another key to move or swap it. The star marks the layer the pad starts on.
3. **Macros.** Pick a layer and drag commands from the list onto its keys. A key marked in red, such as `not in PS`, runs a command that the version you run does not define.
4. Press **Save config.json**. The save is refused while the layout has errors, and the dialog lists them.

## 5. Start the macropad

Open your folder in File Explorer.

- **AutoHotkey:** open `ahk` and double-click `main.ahk`.
- **PowerShell:** open `powershell` and double-click `launch.vbs`.

A hotdog icon appears beside the clock, at the right-hand end of the taskbar. It may be hidden behind the small `^` arrow. While the icon is there, the macropad is running. If something is wrong with the layout, the macropad does not start and says why; [Troubleshooting](Troubleshooting#the-macropad-does-not-start) lists the messages.

Run one version at a time. [Installation](Installation#run-one-version-at-a-time) says why.

## 6. Use Fn and the layers

- **Hold Fn.** The overlay appears: one key picture for each pad key, with the layer that key selects.
- **Press a macro key while you hold Fn.** That picks the key's layer. Let go of Fn and the overlay hides.
- **Press a macro key without Fn.** It runs the macro in its slot of the selected layer.

The layout decides what the overlay shows:

| Layout field | What it does |
| --- | --- |
| `default` | The layer selected when the macropad starts, counted from 1. |
| `showLabels` | Shows the macro names above the keys. |
| `showMacroMarkers` | Outlines the keys that have a macro on the selected layer. |
| `showFn` | The text shown above the Fn key. |
| `useMacroIcons` | Lets a macro show its own icon. |
| `iconAction` | What clicking an icon on the overlay does: `Layer` switches layer, `Macro` runs the macro. |

You can change all of these on the **Pad shape** tab (**Overlay options**) and on the **Layers** tab (**Start on this layer**). [Layout file](Layout-File) has the exact meaning of each, and [Icon sets](Icon-Sets) explains the pictures.

## 7. After you change something

The macropad reads your layout when it starts, so it needs a restart to pick up a change. Save in the configurator, then start the macropad again as in step 5. The new one replaces the one that was running.

The desktop app does this for you. While a macropad started from your folder is running, saving offers **Reload macropad**, which restarts it. A macropad started from another folder is not found. In a browser you start it again by hand.

The same goes for a command file you save, and after an [update of the scripts](Updating-the-Scripts).

## 8. Start it with Windows

[Installation](Installation#start-it-with-windows) has the shortcut for the Startup folder.

## 9. Make your first own command

The **Commands** tab shows the code behind every command, and you can write your own there. **New file** makes a file of your own in `local/`, in AutoHotkey, in PowerShell or both, and **New command** adds a command to a file. [Writing commands](Writing-Commands) has examples. Your own commands never need to leave your machine; if one is useful to others, [CONTRIBUTING.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CONTRIBUTING.md) says how to propose it.

## If something does not work

- **A key does nothing.** Check that the hotdog icon is beside the clock, and that the key on your keypad sends one of F13 to F24 (the names in your layout's `keys`).
- **Double-clicking `main.ahk` opens Notepad, or Windows asks which app to use.** Windows does not know the file, usually because AutoHotkey is not installed.
- **You switched version and the keys still act as before.** Both versions may be running. Right-click each hotdog icon and choose **Exit**, then start the one you want.

[Troubleshooting](Troubleshooting) has more, with the messages the programs show.
