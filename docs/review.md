# Review of Plate 0.2.0

Findings from reading the sources, building `build/plate`, driving the window
offscreen, and running the command line against bad files. Nothing here changes
the app. The model, undo, atomic saves, portal file chooser, and CLI shape are
in good shape. The problems are theme and language, imports, and a few
interactions that hide or destroy data.

Checked on 2026-11-30 against `2080c1e` (Release 0.2.0).

## Data lost or corrupted

### Imports are decoded as UTF-8, and a bad decode still succeeds

`Backend::importNamesFrom` and `plate names` both do
`QString::fromUtf8(file.readAll())`. Excel's "CSV" on Windows is often
Windows-1252, and "Unicode Text" is UTF-16. Neither is detected. The command
exits 0 and writes the garbage into the plate.

Reproduced with `build/plate`:

- `Müller` saved as Windows-1252 became the label `M�ller` in A1.
- A UTF-16 file became labels like `��S\x00a\x00m\x00p\x00l\x00e\x00`.

A UTF-8 BOM is stripped by this Qt, so "CSV UTF-8" from Excel is fine. A
replacement character or a NUL in the decoded text should fail the import
instead of being saved.

### A sample named Sample, Name, or ID is thrown away

`Plate::parseTable` drops the first row when its first cell is `name`,
`sample`, `id`, `label`, or a close variant. That is documented as header
detection, but it cannot tell a header from a sample.

```text
Sample
Donor
```

imported as only `Donor` in A1. `dropped` was 0, so the status line does not
say a name was skipped.

### The window can rewrite a newer .plate file as version 1

`Plate::fromJson` reports "Unsupported version" and still returns a plate.
`Backend::openPath` treats that as a warning and loads it. Save writes version
1 and drops unknown fields (`extra` on the file, `note` on a well).

`plate check` and `plate export` correctly refuse the same file. The window
should refuse to save over a version it does not understand, or at least not
call the result a successful open of that file.

### Export ignores the chosen format when the name already ends in .csv

`Backend::exportPlate()` always suggests `something.csv`. In
`PortalFilePicker::handleResponse` a known suffix wins over the filter the
person left selected:

```cpp
QString format = QFileInfo(url.toLocalFile()).suffix().toLower();
// ... if the suffix is csv, svg, or pdf, the selected filter is never read
```

Choosing "PDF plate map" and leaving the suggested name `plate.csv` writes a
CSV. The filter is consulted only when the suffix is missing. The suffix Plate
itself suggested should not count as the person choosing CSV.

## Visible bugs

### Light themes are ignored

`Theme` reads only `accent`. `Main.qml` hard-codes `Material.theme: Material.Dark`
and `color: "#0e0e10"`. The sidebar, status line, dialogs, shortcut overlay,
and the on-screen plate palette (`screenPalette`) are the same dark colors
(`#131316`, `#17171b`, `#1b1b20`, …). Error text is Tokyo Night red
(`#f7768e`) rather than the theme's `red`.

Offscreen, against Catppuccin Latte (`mode = "light"`, background `#eff1f5`,
accent `#1e66f5`):

- `theme.accent` was `#1e66f5`, so the accent file was read.
- Window color stayed `#0e0e10`. Sampled pixels: background `#0e0e10`, sidebar
  `#131316`, status bar `#131316`.

![Plate on Catppuccin Latte, still drawn with the hard-coded dark palette](review/light-theme.png)

Stock light themes (`catppuccin-latte`, `flexoki-light`, `white`) all hit this.
The window should take `theme.background` and
`Material.theme: theme.light ? Material.Light : Material.Dark`, and the plate
should follow the same palette. `readAccent()` also misses a bare color
(`accent = #112233` falls back to `#FFD60A`). Quoted colors, including ones
with a trailing comment, work. Every theme Omarchy ships is quoted, so this
only bites a hand-edited file.

### A language switch leaves the title and the type list in English

`qsTr` bindings update. Strings translated in C++ and kept do not.

`backend.fileName` is a property notified by `fileChanged`, not by
`Translator::changed`. The window title and the sidebar heading bind it with
no `qsTr`, so "Untitled plate" stays English. `backend.typeName()` is a
`Q_INVOKABLE`. The sidebar calls it as
`(backend.revision, backend.typeName(index))`, which does not depend on
`translator.language`, so the type list stays in the language from first
evaluation. `say()` stores an already translated status line, so the last
message stays in the old language too.

Offscreen, after writing `da` to the language file and waiting for
`Translator::changed`:

- Updated, as they should: `96-brøndsplade`, `PRØVETYPE`, `Etiket`,
  `A1 valgt · 1 brønd`, `Tryk ? for genveje`.
- Left in English: window title `Untitled plate — Plate`, and the type list
  `Sample`, `Standard`, `Control+`, `Control−`, `Blank`, `Empty`.

A later C++ call returns `Prøve` and `Unavngivet plade`. The binding never
asks again. Rebuild those strings when the translator changes, or make the
QML bindings read `translator.language`.

![After a live switch to Danish. Chrome is Danish. Title and type names are still English.](review/language-switch.png)

### Highlighted buttons are white on the accent

A highlighted Material button paints its caption with
`Material.primaryHighlightedTextColor`, which follows the dark theme, not the
accent. `Theme::accentForeground()` already knows to use black on `#FFD60A`
and is not used.

Offscreen, accent set to `#FFD60A` (the fallback when Omarchy is absent, and
close to several real accents): the focused "96 wells" button's content color
was `#ffffff`, and `accentForeground()` was `black`. White on `#FFD60A` is
about 1.4:1. The Save button in the unsaved dialog is `highlighted: true`, so
the button that keeps the work has the same problem. The offscreen software
renderer does not fill Material buttons, which is why the screenshot below
does not show the yellow fill. The caption color was measured from the item.

Replace the highlighted button's `contentItem` so the caption uses
`theme.accentForeground`. Kanagawa (`#dcd7ba`), Hackerman (`#82FB9C`), and
Starship (`#ff9f0a`) are the same class of accent.

![New-plate dialog on the yellow accent. The focused size button's caption measured #ffffff.](review/yellow-accent.png)

### Shift+click paints a whole row

Shift+arrow extends the selection. Shift+drag is documented as filling rows or
columns. A Shift+click with no movement takes the same path. In
`Main.qml`, Shift sets `mode` to `"lines"`, a zero-length drag is treated as
"sideways", and `onReleased` calls `assignSelection()`. Every well in that row
becomes the current type.

That is the opposite of Shift+click in the spreadsheets this app pastes from.
Labels survive, types do not. Undo can get them back. It should not happen.
A Shift+click should extend the selection. Filling rows should require a drag.

### 384-well labels are too small to read, and hidden on screen

`paintPrintMap` forces `layout.labels = hasText(plate)` and then uses whatever
pitch fits on A4. For 384 wells that pitch is about 35px, the label font is
6px (about 4.5pt at the PDF's 96 dpi), and `Long donor name 0042` is drawn as
`Long don…`. Measured on an exported SVG: label baseline `y=159.5`, font-size
6, next row header at `y=188.6`.

On screen, labels are drawn only when `pitch >= 52`. A 384-well plate in the
default window is around 33px per well, so labels never appear. The hover line
is the only place a label shows, and it does not follow the keyboard. The
sidebar shows the selection's label and concentration, but not its type.

### The replicate buttons are clipped

At the default 1180×720 size the sidebar is 320px. Three `Layout.fillWidth`
buttons share that width, and `Replicate ↓` / `Replikér ↓` lose the arrow.
Visible in both screenshots above. The smallest-window test checks some Danish
buttons and does not check these.

### The new-plate dialog does not scroll

`NewPlateDialog` lays every template out in a `ColumnLayout` and sets no
height cap. Enough saved templates push the dialog, including Cancel, past the
window. The shortcut overlay already scrolls. This dialog should too.

## Fit with the desktop

### Rounding is polled once a second

`Theme` starts `hyprctl -j getoption decoration:rounding` on a 1000ms timer
for the life of the process, including while the window is inactive
(`src/theme.cpp`, `m_roundingPoll`). Hyprland emits `configreloaded` on its
event socket once the new value is in effect. Ask on start and on that event,
and reconnect if the socket drops. Quit can also wait up to a second on the
in-flight `hyprctl` in `Theme`'s destructor.

The test `themeFollowsHyprlandRounding` depends on the poll. It would need to
drive the event socket instead.

### The look harness cannot drive this binary

`main.cpp` does not handle `OMARCHY_LOOK_SCREENSHOT`. `grep` of `build/plate`
finds no such string, so `omarchy agent look app --theme … --language …` refuses
this binary and falls back to opening a real window. The template's `main.cpp`
draws itself offscreen, presses `--keys`, and quits.

### Smaller gaps

- Dialogs do not mirror. A `Dialog` does not inherit the window's
  `LayoutMirroring`, so Arabic, Hebrew, Persian, and Urdu keep dialogs
  left to right. Set mirroring on each dialog's content and button box.
- Type size is fixed pixels (`font.pixelSize: 13` and similar). It does not
  follow `omarchy display text size`.
- Shortcuts use `Qt.ApplicationShortcut`. Harmless with one window. The window
  context is the one that stays unambiguous if a second window appears.
- `en.json` only lists plural forms, which matches this translator. Nothing
  checks that `da.json` still covers every `qsTr` / `tr`. `da.json` has an
  unused `"Redo"` entry. The window tests do not fail on QML warnings, which
  is why the stale language bindings were not caught.

## Worth adding

- Copy and paste move labels only. Replicate only writes the adjacent block.
  A block cannot be moved to a non-adjacent place without retyping types,
  labels, and concentrations.
- The CSV has no unit. The unit exists only in the PDF and SVG subtitle. A
  label starting with `=`, `+`, or `-` is also a formula when the CSV is
  opened in Excel, which is how a lot of these files get looked at. Quoting
  rules already wrap commas. They do not neutralize a leading formula
  character, and a leading apostrophe may annoy a plate reader, so this needs
  a deliberate choice.
- `plate names` always fills empty wells as samples. The window uses the
  current type, unless that type is Empty, in which case it uses Sample.
- `plate typo` opens a window and tries to open a file named `typo`, instead
  of saying the command is unknown.

## Checked and not a bug

- `QSaveFile::directWriteFallback()` already defaults to false here, so the
  missing `setDirectWriteFallback(false)` does not truncate a file on this Qt.
- Qt Quick Controls ship inside `qt6-declarative` 6.12, so the PKGBUILD does
  not need a separate `qt6-quickcontrols2` package.
- `close()` on a dialog does not emit `rejected` on this Qt. The unsaved
  dialog's Save / Don't save buttons call `close()` and then their own
  signal, so they do not clear `pendingAction` by accident. Escape still
  rejects and cancels.
- Concentration 0 round-trips through JSON and CSV.
- Well ranges like `B3:D3` are rows B–D of column 3. `plate names` filling
  down a column and reporting that range is correct.
- A UTF-8 BOM on a names file is stripped by this Qt. The header is still
  recognized.
- Row `I` is included, which matches the 384-well SBS layout. Some liquid
  handlers skip `I`. That is a compatibility option, not a bug in the file
  format as documented.
