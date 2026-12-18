This page is the checklist for adding a new field to the layout file, `config.json`: every file to change in the AutoHotkey version, the PowerShell version, the validator and the configurator, in the order that keeps the tests passing. For what the fields mean today, see the [Layout file](Layout-File) page. For how each version reads the file, see [How the AutoHotkey version works](How-the-AutoHotkey-Version-Works#how-a-layout-becomes-objects) and [How the PowerShell version works](How-the-PowerShell-Version-Works#startup-step-by-step).

The rule behind the list: both versions read the same file and must build the same layout from it, the validator checks the file without Windows, and the configurator reads and writes the file without losing a field it does not know. A new field has to be handled in all four places, or one of them goes out of step.

## Where a field lives

| Kind of field | Examples | Notes |
| --- | --- | --- |
| A **layout option**: a field of the file's top level that changes how the overlay looks or behaves | `default`, `showFn`, `showMacroMarkers`, `showLabels`, `useMacroIcons`, `iconAction` | This page's main example. Each is a `Layout` constructor argument in both versions. |
| A field of an **entry**: on a key, a layer or a macro | `row`, `width`, `disabled`, `description`, a macro's `icon` | The steps are the same files, at the functions that read keys, layers and macros: see "A field on a key, a layer or a macro" below. |
| A **list** of definitions | `hotkeys`, `hotstrings` | Read by both versions into their own definitions, checked by the validator, kept by the configurator as raw values. See "A list field". |

A field the configurator does not know is not lost: it stays in the `extra` of the object it was in and is written back after the known fields (`configurator/src/core/config/parse.ts`, `write.ts`). So you can add the runtime and the validator first and the editor later, and nobody's file loses the field in between.

## The worked example

The steps below add an invented option, `compactTooltips`, a boolean that is `false` when the file leaves it out, like `showLabels`. Replace the name and the type as you go. Use an existing option as your guide at every step: search the repository for `showLabels` (or `iconAction`, if your option takes a fixed set of words) and you find each place to change.

## The checklist

### 1. Decide the field

Write down, before you change a file:

- the name, in `camelCase` like the others;
- the type, and the default when the field is absent (an absent field must behave as it did before, so no existing layout changes);
- what each version does with it, and whether one of them cannot (then say so in the docs, as the differences list in `powershell/README.md` does);
- whether the value is constrained (`iconAction` must be `"Layer"` or `"Macro"`, `default` a whole number from 1). A constrained value needs a check in step 5.

### 2. The AutoHotkey version

1. **`ahk/config.ahk`, `Config()`.** Read the field with its default and pass it to `Layout` as a new last argument:

   ```autohotkey
   return Layout(ConfigKey(data["fn"]), keys, layers, data.Get("default", 1), showFn,
       data.Get("showMacroMarkers", false), data.Get("showLabels", false), data.Get("useMacroIcons", false),
       data.Get("iconAction", "Layer"), data.Get("compactTooltips", false))
   ```

   The JSON reader (`ahk/lib/json.ahk`) turns `true` and `false` into `1` and `0` and `null` into `""`, so compare accordingly. Do not change `ConfigRunner` or the other functions in this file without need: the configurator's update compares `ahk/config.ahk` by content (it leaves out only the `#Include commands\...` lines), so any edit to the file makes it a changed file in every folder that has the old one. See [Updating the scripts](Updating-the-Scripts).
2. **`ahk/lib/layout.ahk`, `Layout.__New`.** Add the parameter at the end with its default, document it with `@param`, and keep it as a property (`this.compactTooltips := CompactTooltips`). Throw an `Error` there for a value the option does not take, as `IconClickAction` does.
3. **Use it.** The overlay's drawing and tooltips are in `ahk/lib/ui.ahk` (`LayerSelectGui`), `ahk/lib/layout.ahk` (the `Set...` methods) and `ahk/lib/io.ahk` (`OnMouseEvent`). Read the property where the behaviour changes.

### 3. The PowerShell version

1. **`powershell/lib/Model.ps1`.** Add the property to the `Layout` class (`[bool]$CompactTooltips`), add the parameter at the end of the `Layout` function with its default, validate it there if it is constrained (as `IconAction` is), and assign it (`$l.CompactTooltips = $CompactTooltips`). The comment at the top of the file says the functions mirror the AutoHotkey classes argument for argument, which is why the new parameter goes last in both.
2. **`powershell/lib/ConfigJson.ps1`, `Import-MacropadConfig`.** Add the argument to the call to `Layout`, read with `Get-JsonValue` (which gives the default for an absent property):

   ```powershell
   ([bool](Get-JsonValue $json 'compactTooltips' $false))
   ```

   Cast to the type the parameter has, as the others are.
3. **Use it.** What a key shows and does on a click is decided in one pure function, `Get-ButtonState` in `powershell/lib/Overlay.ps1`; the window itself is built in `New-Overlay` and drawn by `Update-Overlay`. Add the behaviour there, so a test can reach it with plain values.
4. **`powershell/config.ps1` needs no change**: it only calls `Import-MacropadConfig`.

### 4. Make the two loaders prove they agree

`powershell/tests/Config.Tests.ps1` loads the example layout and your own `local/config.json` in both versions and compares a text dump of each. The test is in the `Integration` tag and needs AutoHotkey; it skips itself without it. The dump has to carry your field or the test cannot see it:

1. **`ahk/tests/dump_config.ahk`**: add it to the `flags` line (or write a line of its own):

   ```autohotkey
   out .= "`nflags " (loaded.showMacroMarkers ? 1 : 0) " " (loaded.showLabels ? 1 : 0) " " (loaded.macroIcons ? 1 : 0) " " (loaded.iconAction ? "Macro" : "Layer") " " (loaded.compactTooltips ? 1 : 0)
   ```
2. **`powershell/tests/helpers/ConfigDump.ps1`** (`Get-MacropadConfigDump`): print the same line, character for character.
3. **`powershell/tests/ConfigJson.Tests.ps1`**: the fixture at the top is a layout with several options; add the field to it and a test that the loader reads it (`passes the options to Layout` is the model), and one for the default.
4. **`powershell/tests/Overlay.Tests.ps1`** (and `Model.Tests.ps1` for a value `Layout` refuses): test the behaviour with `Get-ButtonState` or `Layout` and plain values. The AutoHotkey drawing has no unit test; the end-to-end test is where it is proven (step 7).

### 5. The validator

`scripts/validate-config-core.mjs` (`validateConfig`) checks the file without Windows. It does not reject a field it does not know, and it checks a layout option only when the value is constrained (`default` and `iconAction`). Add a check only when your field has a constraint:

```javascript
if (config.compactTooltips !== undefined && typeof config.compactTooltips !== 'boolean') {
  ctx.errors.push('compactTooltips: must be true or false');
}
```

`iconAction` and `default` are the models. Add a test in `scripts/validate-config.test.mjs` (`checks default and iconAction` is the model) that a bad value gives the message and a good one gives none. The configurator imports this same file for its save checks (`configurator/src/core/config/validate.ts`), so the message shows there with no further change. Run `node --test "scripts/*.test.mjs"` for these.

### 6. The configurator

The configurator reads the file into a `Workspace`, edits it, and writes it back with the same layout. Five files take part, and the unit tests next to them:

1. **`configurator/src/core/config/model.ts`**: add the field to the `Options` interface, optional (`compactTooltips?: boolean`). Optional means "was not in the file", which is how the writer knows to leave it out.
2. **`configurator/src/core/config/parse.ts`, `takeOptions`**: read it. A boolean goes in the list the `for` loop walks (`for (const f of ['showMacroMarkers', 'showLabels', 'useMacroIcons', 'compactTooltips'] as const)`); a string uses `take(rest, 'name', isString)` as `iconAction` does. `take` moves a field out of the raw object only when it has the wanted type, so a value of another type stays an extra and is written back unchanged.
3. **`configurator/src/core/config/write.ts`, `writeConfig`**: add a row to the `fields` list, in the place you want the field to take in the file:

   ```typescript
   ['compactTooltips', o.compactTooltips === undefined ? undefined : JSON.stringify(o.compactTooltips)],
   ```

   An option that was not in the file stays out of it. The order of the rows is the order in the written file.
4. **`configurator/src/ui/ShapeTab.tsx`, `OverlayOptions`**: add the control. A checkbox:

   ```tsx
   <Check label="Compact tooltips" checked={o.compactTooltips ?? false} onChange={(on) => set({ compactTooltips: on })} />
   ```

   `set` calls `setOptions` (`configurator/src/core/config/ops.ts`), which merges any `Partial<Options>`, so `ops.ts` needs no change.
5. **`configurator/src/core/overlay.ts`**, if the option changes what the pad looks like: the preview draws the overlay from the workspace with `overlayCells`, `keyImage` and `keyLabel`, which repeat the rules of `Get-ButtonState` and the AutoHotkey `Layout` methods. Change all three together or the preview shows something else than the macropad does.

Tests for this step, next to the code: a round trip in `configurator/src/core/config/config.test.ts` (parse, set the field, write, parse again; the `showLabels` tests there are the model, including a value of the wrong type that stays as it was), `setOptions` in `ops.test.ts`, the preview in `overlay.test.ts` (it reads the real example `config.json`), and the control in `configurator/src/ui/shape.test.tsx`. A change to what the preview draws can also change the pictures of the pad: see [Testing](Testing#the-pictures-of-the-pad). Run `npm test` and `npm run lint` in `configurator/`, and `npm run test:browser` if you added a control a person drags or focuses.

### 7. The end-to-end test

The end-to-end test draws the overlay with the display options of the example `config.json`, so the overlay under test looks like a person's. `Get-E2eLayoutOptions` in `powershell/tests/helpers/EndToEnd.ps1` copies a named list of options (`showFn`, `showMacroMarkers`, `showLabels`, `useMacroIcons`, `iconAction`) from the example into the test layout. If your option changes what the overlay does or draws, add its name to that list. `EndToEnd.Tests.ps1` (`draws the overlay with the display options of the example layout, labels and markers among them`) shows how the list is checked.

Some cases count on particular values (`Assert-E2eOverlayOptions` in `EndToEnd.ps1` throws a message that names the options a case needs). If your option changes what a click or a hover does, add a case, or extend `E2eOverlayLabel` or `E2eOverlayIcon`, in `powershell/tests/helpers/EndToEndCases.ps1`, and check that the example `config.json` still has the values those cases assume.

### 8. The example, the guides and the changelog

- **`config.json`** (the example layout): add the field only if the example should show it. The configurator's tests and the end-to-end test read this file, so the value you set here is the value they run with.
- **`powershell/README.md`**, the **Configure** section: it has a complete example file and a list of what each field does. It is copied into every folder the configurator sets up, so it is the offline guide: add the field to both.
- **The wiki**: the [Layout file](Layout-File) page lists every field with its type, default and how each version reads it. Add a row. If the configurator has a control for it, add it to the [Configurator](Configurator) page.
- **[CHANGELOG.md](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CHANGELOG.md)**: a line under **Unreleased**, naming the field and the versions that read it.

## A field on a key, a layer or a macro

The steps are the same; the functions change.

| Step | Key (`row`, `col`, `width`, `height`) | Layer (`title`, `icon`, `disabled`) | Macro (`action`, `name`, `description`, `icon`) |
| --- | --- | --- | --- |
| AutoHotkey reads it | `ConfigKey` in `config.ahk` | the `for entry in data["layers"]` loop in `Config()` | the `for m in entry.Get("macros", [])` loop in `Config()` |
| AutoHotkey holds it | `Key` (`ahk/lib/key.ahk`) | `Layer` (`ahk/lib/layer.ahk`) | `Macro` (`ahk/lib/macro.ahk`) |
| PowerShell reads it | `ConvertFrom-KeyJson` in `ConfigJson.ps1` | `Import-MacropadConfig` | `ConvertFrom-MacroJson` |
| PowerShell holds it | class `Key` and function `Key` in `Model.ps1` | class and function `Layer` | class and function `Macro` |
| Dumps | the `fn` and `key` lines of both dumps | the `layer` lines | the `macro` lines |
| Validator | `checkKey` | `checkLayer` | `checkMacro` |
| Configurator reads | `parseKey` | `parseLayer` | `parseMacro` |
| Configurator writes | `keyText` | `layerText` | `macroText` |

In `parse.ts` a field is taken out of the raw object with `take` or `takeText`; whatever is left stays in `extra`, and `withExtra` and `extraFields` in `write.ts` write the extras after the typed fields. So a field the configurator does not read yet is kept, and one it does read has to be added to the matching `...Text` function, or the writer drops it.

## A list field

`hotkeys` and `hotstrings` are the precedent. Each version turns an entry into its own definition (`RegisterConfigHotkeys` in `ahk/config.ahk`; `Import-MacropadHotkeys` in `powershell/lib/ConfigJson.ps1`, then `Hotkey` and `Hotstring` in `powershell/lib/Hotkeys.ps1`), the validator checks each entry (`checkHotkey`, `checkHotstring`, which also collect the actions that must exist in both versions), and the configurator keeps the list as raw values (`ws.hotkeys`, `ws.hotstrings`, written by `rawList` in `write.ts`) without an editor. The dumps print a line per entry (`hotkey ...` and `hotstring ...`). A new list follows the same path, including a dump line in both files.

## Which tests to run

> [!WARNING]
> **Photosensitivity warning.** The PowerShell tests open, move and close windows in quick succession, which makes the screen flash and flicker, and the end-to-end test flashes more. If you have photosensitive epilepsy, or flashing affects you, do not watch the screen while they run: look away, switch the monitor off, or let CI run them.

| What you changed | Run | From |
| --- | --- | --- |
| The validator | `node --test "scripts/*.test.mjs"` and `node scripts/validate-config.mjs config.json` | the repository root |
| A loader, the model or the overlay in PowerShell | `powershell -NoProfile -File powershell\tests\run.ps1 -ExcludeTag Integration` | the repository root |
| The AutoHotkey loader or the dumps | `powershell -NoProfile -File powershell\tests\run.ps1` (the `Integration` test `reads the same way in ahk/config.ahk` compares the two loaders; it needs AutoHotkey v2) | the repository root |
| Overlay behaviour in either version | `powershell -NoProfile -File powershell\tests\run.ps1 -EndToEnd -Case 'E2eOverlay'` (takes the keyboard, the mouse and the screen; see [Testing](Testing#the-end-to-end-test)) | the repository root |
| The configurator | `npm run lint`, `npm test`, `npm run test:browser`, `npm run build` | `configurator/` |

CI runs all of them on every branch (see [Continuous integration](Continuous-Integration)).
