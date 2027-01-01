# `msi_installer` (`Blood-Libs/msi-installer`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/msi-installer/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/msi-installer/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/msi-installer@v0.1.0 --name msi_installer`
> **Docs & Benchmarks:** [blood-libs.github.io/msi-installer/](https://blood-libs.github.io/msi-installer/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.296 ms | 0.464 ms | **Blood 1.57× faster** |
| WASM32 `Oz` gz | 16.5 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 189.8 KiB / 1852 KiB | 649.8 KiB / 2876 KiB | -71% ELF |
| LLVM Tests | 41/41 passed (1.03s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) zero-allocation codec for **Microsoft Windows Installer** packages
(`.msi`, `.msm`, `.msp`, `.mst`): embedded zero-dependency MS-CFB / OLE2 v3 & v4 container,
6-bit compressed stream name codec (`0x3800..0x4840`), `_StringPool` + `_StringData` (16-bit &
24-bit long string refs, `> 64 KiB` extended strings, UTF-8 / Windows-1252 / US-ASCII /
ISO-8859-1), `_Tables` + `_Columns` typed relational schema, transposed columnar row cursor
(`MsiTableCursor`), OLE `\x05SummaryInformation` property set codec, embedded binary stream
reader, and canonical `MsiWriter` producing packages readable by Windows `msiexec` and Rust
`msi 0.11.1`.

- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies.
- **Portable:** runs identically on Native LLVM, the Blood BIR VM, and freestanding
  `wasm32-unknown-unknown` (**0 host imports**, unlike upstream Rust `msi 0.11.1` which inherits
  `wasm-bindgen` imports via `cfb -> web-time`).
- **Zero-Allocation Read Path:** `MsiPackageView.open`, `SummaryInfoView`, `StringPoolView`
  (`build_index_into` + O(1) `decode_indexed_into`), `list_tables_sorted_into`,
  `open_table_cursor_into`, `MsiTableCursor.read_cell`, `list_binary_streams_sorted_into`,
  stream name encoding/decoding, and codepage decoders are proven heap-free via
  `@budget(max_heap_allocs: 0)`.

## Quick Start

Add `msi_installer` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "msi_installer", caps: [] }
    ]
    caps: []
}
```

### Reading an MSI package with zero heap allocations (`MsiPackageView`)

```blood
namespace my_app

pub fn count_property_rows(msi_bytes: [u8]) -> u64 fails { msi_installer.MsiError } {
    let view: msi_installer.MsiPackageView = msi_installer.MsiPackageView.open(msi_bytes)?
    let offsets: [u32; 2048] = [0u32; 2048]
    let lens: [u32; 2048] = [0u32; 2048]
    let _ = view.string_pool.build_index_into(view.cfb, mut offsets, mut lens)?

    let specs: [msi_installer.ColumnSpec; 32] = [msi_installer.ColumnSpec.empty(); 32]
    let cur: msi_installer.MsiTableCursor = view.open_table_cursor_into(
        "Property",
        offsets,
        lens,
        mut specs,
    )?
    cur.num_rows
}
```

### Creating and reading an MSI package (`MsiWriter` + `MsiPackage`)

```blood
namespace my_app

pub fn build_and_read_msi() -> str fails { msi_installer.MsiError } {
    let w: msi_installer.MsiWriter = msi_installer.MsiWriter.new(.Installer)
    w.summary.subject = .Some("Demo App 1.0")
    w.summary.author = .Some("Blood-Libs")
    w.summary.creating_application = .Some("Blood-Libs MSI Builder 1.0")
    w.summary.set_arch_and_languages("x64", [1033u16])?

    w.create_table("Property", [
        msi_installer.Column.with_flags("Property", .Str { max_len: 72u16 }, msi_installer.ColumnFlags.pk()),
        msi_installer.Column.with_flags("Value", .Str { max_len: 0u16 }, msi_installer.ColumnFlags.localizable()),
    ])?
    w.insert_row("Property", [
        .Str { value: "ProductName" },
        .Str { value: "Demo App 1.0" },
    ])?
    w.add_stream("Icon.App.ico", [0u8, 0u8, 1u8, 0u8])?

    let bytes: Vec<u8> = w.build()?
    let pkg: msi_installer.MsiPackage = msi_installer.MsiPackage.open(bytes.view_of())?
    pkg.summary_info.subject ?? ""
}
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `MsiError`, anti-DoS `MsiLimits`, checked arithmetic, LE helpers, pure-Blood `CodePage` codecs (UTF-8, Windows-1252, US-ASCII, ISO-8859-1) |
| `cfb_mini.blood` | Embedded zero-dep MS-CFB / OLE2 v3 & v4 reader (`CfbView`, cycle-safe FAT/DIFAT/MiniFAT, O(1) `CfbStreamMap`, Red-Black BST lookup) + canonical v3 `CfbBuilder` |
| `streamname.blood` | Zero-alloc & owned MSI 6-bit stream name codec (`0x3800..0x4840`), UTF-16LE fast path, special `\x05*` stream detection, identifier validation |
| `stringpool.blood` | `_StringPool` + `_StringData` reader & writer (16-bit & 24-bit long refs, `> 64 KiB` extended lengths, `StringPoolView` O(1) stack indexing, `SecureMap` interning) |
| `summary.blood` | OLE Property Set (`\x05SummaryInformation`) zero-alloc `SummaryInfoView`, owned `SummaryInfo`, template (`arch;languages`) helpers, canonical serializer |
| `table.blood` | `_Tables` / `_Columns` schema bitfields (`Int16`, `Int32`, `Str`, `Binary` + `ColumnFlags`), biased XOR integer codec, zero-alloc transposed `MsiTableCursor` |
| `reader.blood` | `PackageType` CLSIDs (`Installer`, `Patch`, `Transform`), zero-alloc `MsiPackageView`, and high-level owned `MsiPackage` |
| `writer.blood` | Canonical `MsiWriter` producing spec-compliant `.msi`/`.msm`/`.msp` packages with sorted transposed columnar tables & embedded binary streams |
| `msi_tests.blood` | 32 unit & integration tests covering upstream vectors, 6-bit names, codepages, 24-bit & `> 64 KiB` strings, transposed layout, SummaryInfo, CFB v3/v4, and error cases |
| `property_tests.blood` | 9 tests: `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trips, and zero-trap wire fuzzing |

## Feature Parity vs Upstream (`mdsteele/rust-msi` `0.11.1`)

| Feature | `msi` 0.11.1 (Rust) | `msi_installer` 0.1.0 (Blood) | Notes |
|---|---|---|---|
| Embedded MS-CFB v3 (512B) & v4 (4096B) read | Via `cfb 0.16` | Built-in (`cfb_mini.blood`) | Zero external deps; cycle-safe FAT/DIFAT/MiniFAT |
| Package types (`Installer`, `Patch`, `Transform` CLSIDs) | Yes | Yes | Exact Windows mixed-endian GUIDs |
| 6-bit MSI stream name codec (`0x3800..0x4840`) | Yes | Yes (0 heap allocs) | Direct UTF-16LE <-> UTF-8 zero-alloc path |
| `_StringPool` & `_StringData` (16-bit & 24-bit long refs) | Yes | Yes | Plus `> 65535`B extended strings & `0xFFFF` refcount split |
| CodePages (`UTF-8`, `Windows-1252`, `US-ASCII`, `ISO-8859-1`) | Via `encoding_rs` | Built-in (0 deps) | Exact WHATWG Windows-1252 `0x80..0x9F` mapping |
| `_Tables` & `_Columns` typed schema & flags | Yes | Yes | `Int16`, `Int32`, `Str(n)`, `Binary`, nullable/localizable/PK |
| Transposed columnar table read (XOR bias + `NULL`) | Allocates `Vec<Vec<ValueRef>>` | Zero-alloc `MsiTableCursor` + owned `MsiPackage` | O(1) cell access without transposing into heap |
| `\x05SummaryInformation` OLE Property Set | Yes | Yes (0-alloc view + owned) | All standard PIDs + `arch`/`languages` + `FILETIME` |
| Embedded binary streams (`streams`, `read_stream`) | Yes | Yes | Skips `\x05*` and table streams; mini & regular CFB streams |
| Canonical MSI package writer (`MsiWriter`) | `Package::create` | `MsiWriter` | Sorted transposed rows, balanced RB-tree CFB v3 |
| Freestanding `wasm32-unknown-unknown` (0 host imports) | No (`cfb` -> `web-time` -> `wasm-bindgen`) | **Yes (0 host imports)** | `caps: []`, `0 unsafe`, pure Blood |
| SQL query engine (`Select::with`, `Inner`/`Left` joins, `Update`/`Delete`) | Yes | Phase 2 | Direct cursor/row access implemented; SQL AST planned for Phase 2 |
| `_Validation` table range/category/FK enforcement | Yes | Phase 2 | Schema & data read/write complete; `_Validation` rules planned for Phase 2 |
| East Asian multibyte codepages (Shift-JIS / GBK / Big5 / EUC-KR) | Via `encoding_rs` | Phase 2 | UTF-8, Windows-1252, ISO-8859-1, and US-ASCII supported natively |

## Known Limitations (Phase 2)

- SQL-style expression filtering, `INNER JOIN` / `LEFT JOIN`, and in-place `UPDATE` / `DELETE`
  queries over an open package are planned for Phase 2 (`MsiWriter` builds packages from scratch
  with full primary-key, type, nullability, and integer-range validation).
- `_Validation` table metadata (value ranges, foreign-key references, category regexes) is read as
  a standard database table rather than automatically enforcing cross-table foreign keys.
- Legacy CJK multibyte codepages (`932`/`936`/`949`/`950`) are not yet decoded; modern UTF-8
  (`65001`), Windows-1252 (`1252`), ISO-8859-1 (`28591`), and US-ASCII (`20127`) are fully
  supported.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `msi` 0.11.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`2206727659997372678`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 230-msi-installer Benchmark Workload (Microsoft Windows Installer `.msi` Database Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.296 ms/call | 0.464 ms/call | **Blood 1.57× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1852 KiB | 2876 KiB | -36% |
| **Native ELF binary** (stripped release) | 189.8 KiB | 649.8 KiB | -71% |
| **Release build time** (cold) | 2.7s | 6.9s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.430 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 55.6 KiB / **21.1 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 37.7 KiB / **16.5 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=41 executed=41 passed=41 failed=0 skipped=0 refused=0` (1.03s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.57× faster natively** (`0.296 ms` vs `0.464 ms`) and Blood runs **100% freestanding in WASM32** (`0.430 ms`, `16.5 KiB` `Oz` gz, `0` host imports), whereas `msi` 0.11.1 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -71% native ELF, and -36% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Independent pure Blood implementation inspired by [`mdsteele/rust-msi`](https://github.com/mdsteele/rust-msi)
(`MIT`, Copyright (c) 2017 Matthew D. Steele) and the Microsoft Windows Installer / MS-CFB / OLE
Property Set specifications. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) (MIT).
