# Prompt: OpenECraft EDZ-import javítása (Festo CMMT-AS)

Az alábbi szöveget egy új Claude Code munkamenet első üzeneteként kell beküldeni,
az OpenECraft repóban (`nilres/OpenECraft`, vagy annak saját forkjában).
A kódhivatkozások az `e64306c` commitra vonatkoznak.

---

You are working in the OpenECraft repository (Rust, EPLAN-style electrical CAE editor).
Read `AGENTS.md` and the area rules it links (`docs/agents/crates.md` at least) before you
change anything, and follow them: tests in `<module>/tests.rs`, never inline; user-visible
texts through `tr` / `tr_fmt!`; a regression test for every bug fix; a `changelog.d/` entry;
`cargo test --workspace` and both `cargo clippy` commands of `AGENTS.md` without warnings.

## Background

Importing the EPLAN Data Portal EDZ of the Festo servo drive `FES.8143163`
(CMMT-AS-C2-3A-MP-S1, macro saved with EPLAN 2025.0.23616) gives a part without a usable
schematic. Investigating the file found four separate defects in the import. The EDZ
itself is valid: EPLAN reads it. Do **not** add the Festo file to the repository (vendor
licence); build small synthetic fixtures in the tests instead, as
`crates/openecraft-edz/src/archive/tests.rs` already does with its `archive()` helper and
as `crates/openecraft-analysis/tests/it/model_crate/symlib_ema.rs` does for macros.

Facts about the file, for the fixtures:

- `manifest.xml` lists the macro as
  `<item type="macro" name="groupsymbolmacro" locator="Festo\CMMT-AS-C2-3A-MP-S1.ems"/>`;
  the part XML has `P_ARTICLE_GROUPSYMBOLMACRO="$(MD_MACROS)\Festo\CMMT-AS-C2-3A-MP-S1.ems"`.
- The `.ems` is an ordinary PXF window macro: `<EplanPxfRoot Name="CMMT-AS-C2-3A-MP-S1"
  Type="WindowMacro" ...>` with 15 `MacroVariant`s (10 of `MacroFuncType="1"`).
- Its libraries: `<ESymLib Name="SPECIAL" ID="0"/>`, `<ESymLib Name="IEC_symbol" ID="1"/>`.
- A terminal (77 of them in the schematic variants) looks like this, trimmed:

  ```xml
  <O17 A1="17/198663" A185="5" A186="L1" A194="X9A" A1261="0" A1262="391" A1263="0"
       A1381="1302" A1382="1" A1383="1">
    <S61x183 A14="0" A1061="1" A1063="0">
      <S16x1062 A14="0" A161="1" A162="3" A164="0" A168="2"/>
    </S61x183>
    <S40x1201 A762="88/88"><S39x761 A751="1" A752="0" A753="0" A754="1"/></S40x1201>
    <S53x5 A771="20406" A501="-2/0" .../>   <!-- plug designation field -->
    <S53x5 A771="20036" A501="2/0" .../>
  </O17>
  ```

  `A1262` is `391` (variants `A1263` 0, 2, 4) or `392` (variant 2). On the first pin of a
  connector, `A194` (plug designation) is empty in the vendor data.
- Plug pins of the mating connector: `O17` with `A1261="1"` (IEC_symbol), `A1262="234"` or
  `"238"`, `A185="2:1i;2:1"` (two ends: internal `…i` and external), two `S16x1062`.
  Shield / PE: `IEC_symbol` `297` (`A185="SH"` or `"FE"`) and `298` (`A185="PE"`).
- Images: `<O91 A1651="113/58.5" A1652="126/61.5" A1671="$(IMG)\Logo_big_10x2(1).png"
  A1674="1181" A1675="236"/>` with the picture embedded as
  `<ExternalFile Path="$(IMG)\Logo_big_10x2(1).png" Coding="Hex" ...>…hex…</ExternalFile>`.

## Defects to fix, in this order

Make one commit per defect, each with its regression test. Stop after each one, show me
the diff summary and the test output, and wait for my go before the next.

### 1. `.ems` window macros are skipped, and reported as missing

- `crates/openecraft-edz/src/archive.rs:176`:
  `if !file.name.to_ascii_lowercase().ends_with(".ema") { continue; }` — only `.ema` is
  decoded. `crates/openecraft-edz/src/folder.rs` has the same filter (lines 32, 302, 316).
- The report then says "The EPLAN macro … of the part is not in the file"
  (`report.rs:169`, `Problem::MacroMissing`), which is wrong: the file is there.
- Fix: decode every macro item whose content is an `EplanPxfRoot` window macro, whatever
  the extension (at least `.ema` and `.ems`; decide by content, as
  `symlib/ema/definitions.rs` already does for project exports). Keep vendor-folder
  lookup consistent. If a macro item is present but cannot be decoded, report that
  (a new `Problem` variant with a translated text), not "not in the file".
- Test: an EDZ fixture whose macro is named `.ems` yields representations; the report
  has no `MacroMissing`.

### 2. SPECIAL 391 / 392 device connection points are not mapped

- `crates/openecraft-model/src/symlib/ema/contact.rs:20` accepts only
  `13 | 17 | 20 | 34 | 35 | 37 | 22 | 40`; everything else ends in
  `Reader::function` → `unresolved(…, "function master or pin layout unavailable")`
  (`symlib/ema.rs`, around line 420). The pins never exist, only their texts are drawn.
- Verified workaround: rewriting `A1262` 391/392 → 17 (keeping `A1263`) makes all 77
  terminals pins, at the right places and directions, named `X9A.1`, `X1A.24`, … which
  match the part's function templates (`terminalNr` + `connectionDesignation`).
- Fix: treat 391 and 392 as single device connection points (one pin at the insertion
  point, direction from `contact::axis`). Check EPLAN's drawing of 391/392 if the repo has
  a reference for it (`docs/`, the IEC symbol overview the module cites) and draw the
  ring and stem accordingly; if there is no reference, reuse the form of 17 and say so in
  the code comment. Also update the `static_contact` list in `Reader::object`
  (`ema.rs`, the `"O17"` arm) and the list in `docs/features/parts.md` ("Its built-in
  SPECIAL mappings cover …").
- Test: a window macro fixture with 391 / 392 terminals in variants 0 and 2 gives one pin
  each, named `<plug>.<pin>`, pointing up / down.

### 3. EPLAN images (`O91`) are dropped

- `Reader::object` / `Reader::graphic` in `symlib/ema.rs` have no `O91` case; it only adds a
  warning. `Prim::Image { name, data, corners }` already exists in `symbols.rs:357`.
- Fix: decode `O91` into `Prim::Image`: corners from `A1651` / `A1652` through the frame,
  data from the `ExternalFile` with the same `Path` (hex-coded; find out what encoding
  `Prim::Image::data` expects and convert). Skip images over a sensible size limit with a
  warning rather than bloating the symbol. Mind `A406="1"` (hidden), as other records do.
- Test: a macro with one `O91` and its `ExternalFile` gives one `Prim::Image` with the
  right corners and data.

### 4. A reimport that adds pins never reaches the project symbol

- `refreshes()` (`symlib/ema.rs`, around line 1180) replaces a stored definition only if
  `old.pins == new.pins`; `part_symbol` / `part_symbol_ready` return the project symbol of
  the key first (`project_symbol`) without comparing `ema_revision`. So after fix 2, a
  project that already placed the part keeps the old, pinless symbol until the macro file
  is renamed. Deleting the part does not remove the stored definition either.
- Fix: when the stored definition is unedited and the new revision keeps every old pin
  at the same place (adding pins is fine), replace it, in line with the doc comment of
  `import_project` ("Explicit reimport can add newly understood pins to an unedited
  definition"). Keep the existing guarantees: edited definitions and placed instances
  whose wire ends would move are never changed.
- Test: install a pinless definition, then a revision with pins under the same key →
  the project holds the new one; an edited definition stays as it was.

## Not in scope

- The remaining unresolved connection symbols of this macro (SPECIAL 66 / 70 / 75 / 78,
  240, 390) need definitions from an EPLAN project export (`import_eplan_symbols`); leave
  them.
- The plug pin symbols IEC_symbol 234 / 238 / 297 / 298: note them in the summary as a
  possible follow-up, do not map them now.
- No 3D-model work: the EDZ has no 3D macro (`EDS.Part.ItemDoesNotNeed3DMacro`).

## Done means

- All four defects fixed with regression tests, one commit each.
- `cargo test --workspace`, `cargo clippy --workspace --all-targets` and the wasm clippy
  command pass without warnings.
- `changelog.d/` entries, `docs/features/parts.md` updated where behaviour changed.
- A short summary per defect: what changed, which files, which test proves it, and
  anything you could not verify.
