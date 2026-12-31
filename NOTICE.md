# NOTICE

`msi_installer` (`Blood-Libs/msi-installer`) is an independent, clean-room pure Blood (`v0.0.26`)
implementation of a Microsoft Windows Installer (`.msi`, `.msm`, `.msp`, `.mst`) database codec,
zero-allocation package/table view, and canonical in-memory MSI writer.

## Upstream Reference Studied

- **Project:** `mdsteele/rust-msi` (crate `msi` `0.11.1`)
  - **Repository:** <https://github.com/mdsteele/rust-msi>
  - **Release SHA studied (`msi 0.11.1` on crates.io):** `d9d54af0a1682de73052e115b7729122a8bbf4b2`
  - **Repository HEAD inspected:** `656d5ed44bd90ae1a023d0481c9a3c6e0f5b1342`
  - **Original Copyright:** Copyright (c) 2017 Matthew D. Steele `<mdsteele@alum.mit.edu>`
  - **Original License:** `MIT`

## Specifications Implemented

- **Microsoft Windows Installer Database Format (`.msi` / `.msm` / `.msp` / `.mst`):**
  - Embedded zero-dependency MS-CFB / OLE2 v3 (`512` B) and v4 (`4096` B) container reader
    (FAT, DIFAT, MiniFAT, MiniStream, UTF-16LE shortlex Red-Black directory tree, cycle
    detection) and canonical v3 writer with balanced Red-Black trees.
  - Windows Installer Root Storage CLSIDs (`Installer` `000C1084-...`, `Patch` `000C1086-...`,
    `Transform` `000C1082-...`).
  - MSI 6-bit compressed stream name codec (`0x3800..=0x47FF` pairs, `0x4800..=0x483F` singles,
    `0x4840` table prefix, 64-symbol alphabet `[0-9A-Za-z._]`, Unicode passthrough).
  - `_StringPool` and `_StringData` storage with 16-bit and 24-bit long string references
    (header bit `0x8000_0000`), extended `> 65535`-byte string entries `(0, refcount, u32)`,
    and Windows codepages (`UTF-8`, `Windows-1252`, `US-ASCII`, `ISO-8859-1`, etc.).
  - `_Tables` and `_Columns` relational schema bitfields (`Int16`, `Int32`, `Str(n)`, `Binary`,
    `nullable`, `localizable`, `primary_key`) and transposed columnar row storage with signed
    XOR bias (`^ 0x8000` / `^ 0x8000_0000`, raw `0` = `NULL`).
  - OLE Property Set (`\x05SummaryInformation`, FMTID `F29F85E0-4FF9-1068-AB91-08002B27B3D9`)
    with `VT_I1`, `VT_I2`, `VT_I4`, `VT_LPSTR`, and `VT_FILETIME`.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see [LICENSE](LICENSE)).
