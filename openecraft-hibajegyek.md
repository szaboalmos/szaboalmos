# OpenECraft hibajegyek – Festo CMMT-AS EDZ import

Négy külön hibajegy, mindegyiket külön issue-ként érdemes beküldeni a
https://github.com/nilres/OpenECraft/issues oldalon. A kódhivatkozások az
`e64306c` commitra vonatkoznak.

---

## 1. issue

**Cím:** EDZ import skips window macros with the `.ems` extension (and reports them as missing)

**Szöveg:**

### What happens

Importing the Festo EDZ for part `FES.8143163` (CMMT-AS-C2-3A-MP-S1 servo drive, from the EPLAN Data Portal) brings in the part data and the picture, but no macro representations. The import dialog says:

> The EPLAN macro CMMT-AS-C2-3A-MP-S1.ems of the part is not in the file

The macro *is* in the file: `manifest.xml` lists it as
`<item type="macro" name="groupsymbolmacro" locator="Festo\CMMT-AS-C2-3A-MP-S1.ems"/>`,
and the part references it in `P_ARTICLE_GROUPSYMBOLMACRO="$(MD_MACROS)\Festo\CMMT-AS-C2-3A-MP-S1.ems"`.

### Cause

`crates/openecraft-edz/src/archive.rs`, line 176:

```rust
if !file.name.to_ascii_lowercase().ends_with(".ema") { continue; }
```

Only `.ema` files are decoded. The `.ems` file here is an ordinary PXF window macro
(`<EplanPxfRoot Name="CMMT-AS-C2-3A-MP-S1" Type="WindowMacro" ...>`, 15 `MacroVariant`s),
which `symlib::ema::decode_source` accepts. Renaming the file to `.ema` (and the two
references) makes the import read all 15 representations.

`folder.rs` (vendor folders) has the same `.ema`-only filter (lines 32, 302, 316).

### Expected

Decode every macro item of the manifest whose root is `EplanPxfRoot Type="WindowMacro"`,
whatever its extension (`.ema`, `.ems`, …), or at least accept `.ems` too. When a macro
item is present but cannot be read, the report should say so instead of
"is not in the file".

### Environment

OpenECraft desktop, EDZ from the EPLAN Data Portal (macro saved with EPLAN 2025.0.23616).

---

## 2. issue

**Cím:** SPECIAL 391 / 392 (device connection points) are not mapped: macro pins stay unresolved

**Szöveg:**

### What happens

After the macro of `FES.8143163` (Festo CMMT-AS-C2-3A-MP-S1) is read, none of its
representations has pins. Each terminal shows only its texts (plug designation and
description), no connection point; the import reports them under *Unresolved placements*.

### Cause

All 77 terminals of the macro are `O17` functions placed with the SPECIAL symbols
**391** (variants 0, 2, 4) and **392** (variant 2), e.g.:

```xml
<O17 ... A185="5" A186="L1" A194="X9A" A1261="0" A1262="391" A1263="0" A1381="1302" ...>
```

(`ESymLib ID="0"` is `SPECIAL`; `A1381="1302"` is the device connection point category.)

`crates/openecraft-model/src/symlib/ema/contact.rs` only handles the SPECIAL forms
13, 17, 20, 22, 34, 35, 37 and 40:

```rust
if !matches!(id, "13" | "17" | "20" | "34" | "35" | "37" | "22" | "40") {
    return false;
}
```

so `Reader::function` falls through to `unresolved(…, "function master or pin layout unavailable")`.

### Workaround that confirms it

Changing `A1262="391"` / `"392"` to `"17"` (keeping `A1263`) in the macro makes all 77
terminals appear as pins, at the right places and with the right directions
(`X9A.1`…`X9A.7`, `X1A.1`…`X1A.24`, `X6A.1`…, matching the part's function templates).

### Expected

Map SPECIAL 391 and 392 like the other single device connection points (one pin at the
insertion point, direction from the variant as in `contact::axis`). They are the
standard device connection points of EPLAN window macros and appear in the macros of
many vendors, not only Festo.

Related: the plug pin symbols `IEC_symbol` 234 / 238 (two-sided, designations
`1:1i;1:1`) and 297 / 298 (shield / PE) of the same macro also stay unresolved.

---

## 3. issue

**Cím:** EPLAN macro images (`O91` + `ExternalFile`) are dropped by the EMA decoder

**Szöveg:**

### What happens

Images placed in a window macro (the vendor logo and a warning sign in the Festo
CMMT-AS macro) do not appear in the imported representations.

### Cause

The macro places them as `O91` records with the picture embedded in the file:

```xml
<O91 ... A1651="113/58.5" A1652="126/61.5" A1671="$(IMG)\Logo_big_10x2(1).png" A1674="1181" A1675="236"/>
...
<ExternalFile Path="$(IMG)\Logo_big_10x2(1).png" Coding="Hex" ...>…</ExternalFile>
```

`Reader::object` / `Reader::graphic` in `crates/openecraft-model/src/symlib/ema.rs`
have no case for `O91`, so it only ends up as a warning. The symbol model already has
`Prim::Image { name, data, corners }`.

### Expected

Turn `O91` into `Prim::Image`, with the corners from `A1651` / `A1652` and the data from
the matching `ExternalFile` (hex-coded PNG).

---

## 4. issue

**Cím:** Re-importing a part does not update a project symbol when the new macro has more pins

**Szöveg:**

### What happens

1. Import an EDZ whose macro yields a representation without pins (see the issue about
   SPECIAL 391), place the device.
2. Fix the macro so the same representation now has pins, import the EDZ again
   (the import merges into the known part and reports the pins).
3. Place the device again: the project still uses the old, pinless symbol.

Only renaming the macro file (so the symbol key `user:ema:<path>:<type>:<variant>`
changes) and removing the part from the project brings the new symbol in.

### Cause (as far as I can see)

`refreshes()` in `crates/openecraft-model/src/symlib/ema.rs` only replaces a definition
when `old.pins == new.pins`, and `part_symbol` returns the project symbol of that key
first (`project_symbol`) without checking the revision. A definition that gains pins is
therefore never refreshed.

### Expected

When the stored definition is unedited and the new revision only *adds* pins (all old
pins kept at the same places), replace it, as `import_project` already describes
("Explicit reimport can add newly understood pins to an unedited definition").
