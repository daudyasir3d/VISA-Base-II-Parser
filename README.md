# Visa BASE II — CTF Parser

A single-file, zero-dependency Python tool that decodes a **Visa BASE II Clearing
Transaction File (CTF)** into a human-readable breakdown, structured **JSON**, and
a clean **Excel / CSV** table of transactions.

The BASE II CTF is an **ASCII, fixed-length, 168-bytes-per-record** format,
organised by **Transaction Code (TC) + TCR component records** — a *positional*
layout, **not** an ISO 8583 / bitmap format (no bitmaps, no LLVAR/LLLVAR, no
packed BCD).

---

## What it does

- **Parses** a CTF record-by-record (streaming, memory-safe for large files).
- **Groups** stacked component records (TCR 0/1/5/7) into one logical transaction.
- **Decodes** every field by its fixed position into named fields with
  human-readable interpretations (amounts, currencies, dates, codes).
- **Exports** the transactions to **Excel (.xlsx)**, **CSV**, and **JSON**.
- **Validates** record lengths and reconciles batch/file trailer counts
  (TC 91 / TC 92) against what was actually parsed.
- **Isolates errors** — a corrupt record is logged and skipped; the rest of the
  file keeps parsing.
- Ships with a simple **paste-and-click GUI** and a **CLI**.

## What it decodes

| Record | Description |
|--------|-------------|
| TC 05 / 06 / 07 (Draft Data family) | First Presentment — Sales / Credit / Cash. TCR 0, 1, 5, 7 |
| TC 46 (Member Settlement Data / VSS) | Report Group V, Subgroups 2, 3, 4, 6 (incl. TCR 1), routed by Report Group (pos 59) + Subgroup (pos 60) |
| TC 91 / TC 92 | Batch trailer / File trailer (used for reconciliation) |

## Requirements

- **Python 3.8+** — the only prerequisite. No `pip install` needed; the parser
  uses only the Python standard library (the Excel writer is built in).
- The GUI uses `tkinter`, bundled with the standard Python installers on Windows
  and macOS. On some Linux builds: `sudo apt install python3-tk` (or use the
  file / CLI modes, which need nothing extra).
