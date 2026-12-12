# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

slate0vator is an Adobe After Effects ExtendScript (`.jsx`) ScriptUI panel for managing broadcast "slates" (the info card placed before a spot): inserting slate comps into compositions, filling slate text fields and tag switches, and renaming compositions from the slate's generated file name. The whole tool is a single file: `js_slateOvator.jsx`.

## Running / debugging / releasing

There is no build system, package manager, linter or automated test runner. Everything runs inside After Effects.

- **Run:** in AE, File > Scripts > Run Script File… → `js_slateOvator.jsx` (opens as a floating palette). Copied into AE's `Scripts/ScriptUI Panels` folder, it runs as a dockable panel. The code handles both cases (`thisObj instanceof Panel`).
- **Debug:** VS Code with the Adobe ExtendScript Debugger extension. `.vscode/launch.json` has "Attach to ExtendScript Engine" and "Launch Script in ExtendScript Engine" configs (host app is chosen interactively). `$.writeln` output goes to the debug console.
- **Release:** export to binary (`release/js_slateOvator.jsxbin`) with the ExtendScript Debugger's "Export as Binary" command. `release/` is gitignored.
- **`dev/test/*.jsx`:** standalone experiment scripts (UI prototypes, search algorithms), each run by hand in AE. They are not a test suite and are not imported by the main script.

## Versioning conventions

- Bump `var VERSION = '…'` inside `newPanel()`. It shows in the window title and the footer.
- The header comment at the top of the file holds the date as `YYMMDD`.
- Add an entry to `CHANGELOG.md`. Newest is on top; older entries are terse and in Czech.
- Commit message format: `<version> FEAT|FIX: <summary>` (e.g. `16.4.0 FEAT: duration switch`).

## Architecture of `js_slateOvator.jsx`

The whole file is wrapped in one IIFE `(function (thisObj) { … })(this);`. Only `mkRow()` is global. Function declarations are hoisted, so the UI code at the top binds handlers to functions defined much further down.

1. **UI (`newPanel`)**: builds panels: slate insert (Complete / Simple / Out radio buttons), "Fill the slate", Fields (Media / SoundLevel / Operator edittexts), "Comp name from slate" with Date / Version / Reset checkboxes, and the Tags checkboxes. Each control calls a `trigger*` / `checkTag*` function, which calls one of the four entry points below.
2. **Array polyfills**: `myIncludes`, `myFilter`, `myMap` on `Array.prototype`. ExtendScript is ES3, so use these (or plain loops), not native `filter` / `map` / `includes` / arrow functions / template literals.
3. **Four entry points.** Each wraps its work in `app.beginUndoGroup` / `app.endUndoGroup` and acts on `app.project.selection`:
   - `slateOvator1(callback, …)` → `compNameFromSlate`: reads the text of the `fileNameDuo` layer in the slate, swaps spaces for underscores, applies date/version (`newCompNameWithDateAndVersion`), checks for duplicate names, then renames the parent comp and calls `app.project.autoFixExpressions`.
   - `slateOvator2(callback, fieldLayerName, input, effectName)`: a generic "do something to the slate" dispatcher. `compOrSlate` accepts either a slate comp or a comp that contains exactly one slate layer. `compNamesMultiSlate` checks that the slate is used in exactly one parent comp (`usedIn.length == 1`) and then calls the **callback**:
     - `renameField`: sets the text of a named layer (`Media`, `SoundLevel`, `Operator`).
     - `compNameVkladOvator`: sets an expression `comp("<parent>").name` on the slate's `compName` layer.
     - `tlacitkovatOr`: sets the Checkbox of effect `<tag>_Switch` on the slate layer named `controls`. Effect names are case-inconsistent (`brand_switch`, `title_switch`), so match them exactly.
   - `slateOvator3(switch_slateShift)` → `insertSlateEngine`: finds the master slate (`slateSearchAdvanced`), duplicates it into the comp, and scales and centers it (`fitToCompSize`). In "Complete" mode, `slateShift` first extends the comp by 1 s and shifts all layers, unlocking locked ones while it does. `displayStartTime` is set to -1.
   - `slateOvator4()` ("Out" mode): for each selected comp, creates a new output comp. The original is renamed `<name>_master` and nested at t=1, and a slate is inserted. The output comp goes into an `out` folder that mirrors the master's folder path (`folderPath` → `folderStructure` → `makeFolder`). The `out` folder's level is found by locating a folder matching `/comp|comps/`, or root otherwise.
4. **Slate search** (`slateSearchAdvanced`): `searchLocal` finds slate comps that share a folder ancestor with the selected comp (`cesta` builds the folder-id path; `commonArray` intersects paths). `searchGlobal` scans the whole project. `theNewest` / `theBlueprint` pick the newest date version and its lowest-numbered copy. Project-local slates win ties.

### Naming conventions the code depends on

- Master slate comps: `slate_(vYYMMDD)_NN`. `slateRegex()` = `/^slate_\(v\d{6}\)/` is used for insert/search. `slateRegexSimple()` = `/^slate_/` is used for detecting slates in comps.
- Slate layers are matched **by source comp name**, not layer name (`layerInspectToComp`). `layerInspection` matches layer names.
- Comp names end in `_YYMMDD_vNN` (e.g. `Client_Brand_ISO_JobNo_Campaign_Title_20s_TV_XdB_yymmdd_v01`). `newCompNameWithDateAndVersion` replaces the last two `_` segments.
- Slate template layer names the script relies on: `Media`, `SoundLevel`, `Operator`, `compName`, `fileNameDuo`, `controls`, `slateBg_DuoLogo`.

## Notes

- Code comments and older CHANGELOG entries are mostly in Czech, with some Portuguese.
- The file holds commented-out UI blocks and functions from earlier versions (e.g. `logoTlacitkovatOr` / logo switch, `prebalovatorBtn`, `inputFolderLevel`). Check whether something is live before relying on it.
- `documentation/` holds working notes and AI-chat transcripts. `backup_in_git/` holds zipped archives of older dev and test iterations.
