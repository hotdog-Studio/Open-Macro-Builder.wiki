An icon set is the group of pictures the overlay shows for one layer: a folder of PNG files. This page says which files a set has, how the macropad picks the picture for a key, where it looks for a set, and how to make one, with the **Icons** tab or by hand.

## What a set is

An icon set is a folder that holds a `layer.png`. The folder's name is the set's name, and it is what the layout's `icon` field holds (`"icon": "media"`). The folder can hold up to four pictures for each key size:

| File | What it shows |
| --- | --- |
| `layer.png` | The layer's picture on a transparent background. The key of a layer that is not selected. |
| `macro.png` | The same, with an outline: the key's slot has a macro on the selected layer (used when `showMacroMarkers` is on). |
| `selected.png` | The layer's picture on a coloured background: the key of the layer that is selected. |
| `selected_macro.png` | The selected layer's key with the outline. |

When the layout has `showMacroMarkers` on, a key whose slot holds a macro on the selected layer shows the `macro` pair of pictures (`macro.png`, or `selected_macro.png` if it is the selected key), and any other key the plain pair (`layer.png`, `selected.png`). With `showMacroMarkers` off, the plain pair is always used. The choice is made in `Get-ButtonState` (`powershell/lib/Overlay.ps1`) and in the `Layout` class (`ahk/lib/layout.ahk`).

`useMacroIcons` lets a macro name a set of its own in its `icon` field. The key then shows that set's pictures for the macro in place of the layer's.

A folder without a `layer.png` is not a set. The configurator and the macropads treat it as no set at all, and the validator reports a layout that names it (`icon folder "<name>" not found in local/img/ or img/`).

The shipped sets are in `img/`: `chrome`, `cli`, `debugger`, `default_commands`, `godot`, `icon`, `intellij_idea`, `intellij_idea_debug`, `media`, `mt_putty`, `portainer`, `programs`, `putty`, `vs_code`, `vs_code_debug`, `vs_studio`, `window_management` and `windows`.

## Key sizes

A key is `width` by `height` units in the layout (default 1 by 1). The pictures for a key of w by h units have `_<w>x<h>` before `.png`:

| Key size | File of the `layer` picture | Pixels |
| --- | --- | --- |
| 1 by 1 | `layer.png` | 64 × 64 |
| 1 wide, 2 high | `layer_1x2.png` | 64 × 145 |
| 2 wide, 1 high | `layer_2x1.png` | 128 × 64 |
| 2 by 2 | `layer_2x2.png` | 128 × 145 |

The rule for the pixels is 64 per unit across, and 64 per unit down plus a 17 px label strip between rows (`pixelSize` in `configurator/src/core/icons/frames.ts`). The other states follow the same pattern: `selected_1x2.png`, `macro_2x1.png`, `selected_macro_2x2.png`.

A key of a size shows `<state>_<w>x<h>.png` when the set has it, and `<state>.png` otherwise (`Icon.Sized` in `ahk/lib/icon.ahk`, `Get-SizedAssetPath` in `powershell/lib/Assets.ps1`). The 1 by 1 files are therefore always needed, and a set only needs a sized file for a size where the plain one would look wrong.

## Where the macropad looks

A set's folder is `local/img/<name>` when that folder holds a `layer.png`, and `img/<name>` otherwise. So your own sets in `local/img/` come first and hide a shared set of the same name. `Assets.IconSetDir` in `ahk/lib/assets.ahk` and `Get-IconSetDir` in `powershell/lib/Assets.ps1` are the only places that decide this, and the validator and the configurator follow the same rule (`configurator/src/core/iconIndex.ts`). The configurator refuses a new set whose name a set in `local/img` or `img` already has, because a set of the same name in the other folder would hide one of them without a word.

`local/` is your own folder and git ignores it ([Your own files](Your-Own-Files)). Put a set in `img/` only when it should be shared, for example in a contribution.

## Empty key frames

A key that has a macro but no layer has no set to show, so it shows an empty frame, an outline of the key:

- With `showMacroMarkers` on, a key of w by h units shows `img/empty_<w>x<h>.png` when that file exists, and `img/empty.png` when it does not.
- With it off, the key shows `img/blank.png`.

The frames are looked up in `img/` only, not in `local/img/` (`LayerSelectGui.GetEmptyIcon` in `ahk/lib/ui.ahk`, `Get-EmptyIconPath` in `powershell/lib/Overlay.ps1`). The shipped frames are `empty_1x1.png`, `empty_1x2.png`, `empty_2x1.png` and `empty_2x2.png`. The **Icons** tab makes more.

## Making a set with the Icons tab

The tab draws all four pictures, at every size you tick, from one picture. Choose it in the left list:

- **Icon sets** lists every set, marked **yours** (`local/img`) or **shared** (`img`). Choose one to redraw it.
- **+ New icon set** starts a new one.
- **Empty key frames** (under **Generated**) writes the frames above.

For a new set:

1. Choose or drop a PNG, JPG or SVG under **Picture**.
2. Under **Name (the folder)** type a name: lower-case `a` to `z`, `0` to `9` and `_` only. `template` is not allowed, because `img/template` holds the frames. The tab refuses a name a set already has.
3. Under **Where it goes**, choose **Yours** (`local/img`) or **Shared** (`img`).
4. Choose how the picture fits the key:

| Choice | Meaning |
| --- | --- |
| **Fit** (`contain`) | All of the picture is inside the key. |
| **Fill** (`cover`) | The picture covers the key and is cut to it, centred. |
| **Stretch** | The picture is stretched to the key's shape. |

5. Set **Padding (px)**, the space between the picture and the edge of the key (0 to 200, default 8).
6. Set **Background (selected states)**, the fill of `selected.png` and `selected_macro.png` (default `#8e8cd8`), and **Outline colour**, the line of the macro states (default `#000000`). Swatches are offered, and a colour picker.
7. Tick **Key sizes to make**. The tab offers 1×1, 1×2, 2×1 and 2×2, the sizes the layout uses (marked *used by the layout*) and any size you add with **Wide**, **High** and **Add size** (1 to 8 units each). 1×1 is *always made*. A new set starts with the sizes of the pad ticked.
8. Check the previews. They show the four pictures of each size as they will be written, and under them a row, **On disk now**, with the files the set has now.
9. Press **Create icon set** (**Save icon set** for an existing one). The tab asks before it replaces a file (**Replace existing files?**).

The tab writes, in `local/img/<name>/` or `img/<name>/`:

| File | What it is |
| --- | --- |
| `layer.png`, `macro.png`, `selected.png`, `selected_macro.png` | The four pictures at 1×1. |
| `<state>_<w>x<h>.png` | The same four for each other size you ticked. |
| `source.png` | The picture you chose, as PNG. |
| `icon.json` | The recipe: `fit`, `padding`, `background`, `outline` and `sizes`. |

`source.png` and `icon.json` let the tab draw the set again for another size or colour. A set made by hand has neither: the tab then starts from its `layer.png` with no padding, and the right panel says *No icon.json: the set was not made with this tab.* The set's `layer.png` is written last, because it is what makes the folder a set, so a write that fails part way never leaves a set the macropads would load with pictures missing.

The frames come from the templates in `img/template/` when a template of the right pixel size exists (`macro`, `selected` and `selected_macro`, at 1×1, 1×2, 2×1 and 2×2): the tab recolours the template's `#8e8cd8` fill and black line to your colours. Where there is none, the tab draws the frame in code, with the same inset, corners and line widths (`configurator/src/core/icons/frames.ts` and `frameTiles.ts`). The tab reads a template named like the set's own pictures: `macro.png`, `selected.png` and `selected_macro.png` at 1×1, `macro_1x2.png` and so on at other sizes (`loadTemplates` in `configurator/src/ui/iconFiles.ts`).

The right panel shows **Used by** (the layers and macros that use the set, and their key sizes) and the **Saved recipe**. Leaving the tab, or choosing another set, with a set drawn and not saved asks **Leave the icon set unsaved?**.

A set in `img/` is shared: an [update of the scripts](Updating-the-Scripts) may replace its files. The tab says so under a shared set.

### Empty key frames, from the tab

**Empty key frames** draws `img/empty_<w>x<h>.png` for the sizes you tick (the pad's sizes at first), in your **Outline colour**, and writes them to `img/` with **Write empty key frames**.

## Making a set by hand

1. Make a folder `local/img/<name>/`.
2. Draw `layer.png`, `macro.png`, `selected.png` and `selected_macro.png` at 64 × 64. Copy the shipped sets in `img/` to see the frames. The editable sources of the shipped frames are `img/template/*.xcf`.
3. For a key larger than 1 by 1, add the sized files from the table above for each size the layout uses.
4. Use the set: in the **Layers** tab pick it as a layer's icon, in the **Macros** tab as a macro's icon, or set `icon` in `local/config.json`.
5. Check it. In a clone, `node scripts/validate-config.mjs` reports a name that has no folder with a `layer.png`. The configurator makes the same check when you save.

The set is found by the next start of the macropad.

## Where to look in the code

| What | Where |
| --- | --- |
| Which set and which file a macropad uses | `ahk/lib/assets.ahk`, `ahk/lib/icon.ahk`, `ahk/lib/layout.ahk`; `powershell/lib/Assets.ps1`, `powershell/lib/Overlay.ps1` |
| The configurator's index of sets | `configurator/src/core/iconIndex.ts` (`scanIcons`, `iconImage`, `emptyImage`) |
| Drawing the pictures | `configurator/src/core/icons/` (`recipe.ts`, `generate.ts`, `frames.ts`, `frameTiles.ts`, `usage.ts`) |
| The tab | `configurator/src/ui/IconsTab.tsx`, `IconSetEditor.tsx`, `IconControls.tsx`, `IconEmptyFrames.tsx`, `IconPreviews.tsx`, `iconFiles.ts` |
| The end-to-end proof that the macropads show the right picture | [Testing](Testing) |
