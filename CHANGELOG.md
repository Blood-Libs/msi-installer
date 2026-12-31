# Changelog

All notable changes to `msi_installer` (`Blood-Libs/msi-installer`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Anti-DoS Limits & CodePages (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `MsiError` and `MsiLimits`.
  - Overflow-checked `u64` arithmetic, little-endian load/store helpers, and pure-Blood
    `CodePage` codecs (`Utf8` 65001, `Windows1252` 1252 with full `0x80..0x9F` table,
    `Iso88591` 28591, `UsAscii` 20127) with both zero-alloc `decode_into` and owned APIs.
- **Embedded Zero-Dependency MS-CFB / OLE2 Container (`cfb_mini.blood`):**
  - Zero-allocation `CfbView` supporting MS-CFB v3 (`512` B sectors) and v4 (`4096` B sectors),
    FAT, DIFAT, MiniFAT, MiniStream, Brent cycle detection, O(1) inline `CfbStreamMap`,
    O(log N) shortlex uppercase UTF-16LE BST lookup, and in-order `CfbRootChildIter`.
  - Canonical MS-CFB v3 `CfbBuilder` generating balanced Red-Black directory trees compatible
    with Windows `ole32` / `msiexec` and Rust `cfb 0.16`.
- **MSI 6-Bit Compressed Stream Name Codec (`streamname.blood`):**
  - Zero-alloc UTF-16LE <-> UTF-8 encoder/decoder (`0x3800..=0x47FF` pairs, `0x4800..=0x483F`
    singles, `0x4840` table prefix, `[0-9A-Za-z._]` alphabet, Unicode passthrough), owned string
    helpers, validation, and `\x05*` reserved stream detection.
- **`_StringPool` & `_StringData` Codec (`stringpool.blood`):**
  - Zero-alloc `StringPoolView` with O(1) stack index builder (`build_index_into`), 16-bit and
    24-bit long string references (`0x8000_0000` header bit), `> 65535`-byte extended string
    entries `(0, refcount, u32)`, and owned `StringPool` with SipHash `std.SecureMap` interning
    and `0xFFFF` refcount ceiling handling.
- **OLE `\x05SummaryInformation` Property Set (`summary.blood`):**
  - Zero-alloc `SummaryInfoView` and owned `SummaryInfo` supporting `VT_I1`, `VT_I2`, `VT_I4`,
    `VT_LPSTR`, and `VT_FILETIME`, template `arch`/`languages` parsing, `PID_CODEPAGE` unsigned
    `u16` handling (`65001`), and canonical OLE Property Set serializer.
- **Schema & Transposed Columnar Tables (`table.blood`, `reader.blood`):**
  - `_Tables` and `_Columns` schema bitfield codec (`Int16`, `Int32`, `Str(n)`, `Binary`,
    `ColumnFlags`), biased XOR integer codec (`^ 0x8000` / `^ 0x8000_0000`, `0` = `NULL`),
    zero-alloc `MsiTableCursor`, zero-alloc `MsiPackageView`, and high-level `MsiPackage`.
- **Canonical MSI Writer (`writer.blood`):**
  - `MsiWriter` building valid `.msi` / `.msm` / `.msp` packages with Root CLSID,
    `\x05SummaryInformation`, `_StringPool`/`_StringData`, `_Tables`/`_Columns`, canonically
    sorted transposed columnar table streams, and embedded binary streams.
- **Verification Suite (`msi_tests.blood`, `property_tests.blood`):**
  - 41 tests passing in the BIR VM (`32` unit & integration tests + `9` budget/property/fuzz
    tests) including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trips,
    and zero-trap wire fuzzing.
