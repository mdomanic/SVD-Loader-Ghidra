# Changes in this fork

This is a fork of [leveldown-security/SVD-Loader-Ghidra](https://github.com/leveldown-security/SVD-Loader-Ghidra)
(GPLv3) that ports the script to run under **Ghidra's Python 3 (PyGhidra)** interpreter.
The upstream project targeted Ghidra's Jython 2.7 and has not been updated in some time;
on a modern PyGhidra install the original script fails partway through.

All original functionality and behavior are preserved; only Python-2-isms were fixed.

## 2026-06 — Python 3 compatibility

`SVD-Loader.py`
- Peripheral structure length must be an `int`: `int(length)` before
  `StructureDataType(name, length)` (Python 3 `/` yields `float`, which the
  Java constructor rejects).
- Register/struct sizes use integer division (`//`) instead of `/`
  (`register_size // 8`, `calculate_peripheral_size`).
- Memory-block creation is now idempotent: the original `except` clause referenced
  an undefined `ghidra` name, so a block conflict raised `NameError` instead of being
  handled. It now catches generically and **skips** already-existing blocks, so the
  script can be safely re-run.

`cmsis_svd/model.py` (vendored fork of posborne/cmsis-svd, Apache-2.0)
- `xrange` → `range` (two sites, register-array `dim` expansion).
- `dict.iteritems()` → `dict.items()`.

## Result

On PyGhidra, the loader now completes for SVDs that use dimensioned register arrays
(`<dim>`), including peripherals like CRC/RNG/CRYPT that previously triggered the
`xrange` crash, and can be re-run without manually deleting existing memory blocks.

## Licensing

This fork remains **GPLv3** (see `LICENSE`). The vendored `cmsis_svd` library remains
under the **Apache License 2.0**. Modified files carry in-file change notices as required
by both licenses. Original authors: Thomas Roth, Ryan Pavlik (SVD-Loader); Paul Osborne (cmsis-svd).
