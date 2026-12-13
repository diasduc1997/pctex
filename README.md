<h1 align="center">Pctex - Large File Text Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat" alt="Version 2026"></p>

<p align="center"><i>Pctex - large file editor, hex viewer, regex search, binary diff, Windows text editor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pctex on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Setup and Launch</h2>

<p align="center">
  <a href="https://diasduc1997.github.io/pctex/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Pctex

Pctex is a Windows text editor built by Pctex Software for opening, searching, and editing extremely large files without loading them fully into memory. It handles multi-gigabyte logs, dumps, CSVs, and binary data through memory-mapped access and streaming search.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, 1809+) | Windows 11 (64-bit, 23H2+) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB |
| GPU or network | DirectX 11 capable GPU | DirectX 12 capable GPU |
| Storage | 200 MB free space | SSD with 2 GB free space |
| Max file size | 4 GB | 64 GB+ with 64-bit build |

## Recipes

### Recipe 1: Open a 20 GB server log without freezing the UI

Load a huge log file for inspection while keeping the editor responsive.

1. Choose **File > Open Large File** (Ctrl+Shift+O) rather than the standard Open dialog.
2. Select the `.log` file and pick **Memory-mapped** in the Open Mode dropdown.
3. Click **Open** and wait for the index bar at the bottom to reach 100%.
4. Use the minimap on the right to jump to any region instantly.

**Gotcha:** The standard **File > Open** loads the whole file into RAM and will stall on logs above roughly 2 GB; always use the large-file dialog.

### Recipe 2: Search and replace across a multi-gigabyte CSV

Change a column delimiter throughout a file too big for RAM.

1. Press **Ctrl+H** to open the Replace panel.
2. Enable **Streaming replace** and enter `;` in Find, `,` in Replace.
3. Set **Scope** to Entire file and check **Backup original**.
4. Click **Replace All** and confirm the write to the new file.
​
**Gotcha:** Streaming replace writes to a sibling file and swaps on success, so you need free disk space equal to the original size.

### Recipe 3: Jump to a byte offset from an error report

Navigate directly to the position named in a crash dump or stack trace.

1. Press **Ctrl+G** to open the Go To dialog.
2. Switch the unit selector from Line to **Byte offset**.
3. Paste the offset value (for example `0x1F4A2C00`) and press Enter.
4. Inspect the surrounding context in the hex pane below.

**Gotcha:** Offsets pasted in decimal are interpreted as decimal; prefix with `0x` for hex or the caret lands in the wrong place.

### Recipe 4: Grep for a regex across a folder of dumps

Find every match of a pattern in dozens of large files at once.

1. Open **Search > Find in Files** (Ctrl+Shift+F).
2. Set the folder, check **Regex**, and enter `ERROR\s+\w+\(\d+\)`.
3. Limit the file mask to `*.dmp;*.log` and click **Search**.
4. Double-click any result to open that file at the matched offset.
​
**Gotcha:** Find in Files streams each file and does not build a full index, so repeated broad searches on slow disks are I/O-bound; narrow the mask.

### Recipe 5: Compare two large binaries side by side

Spot byte-level differences between two builds or dumps.

1. Choose **Tools > Compare Files** and select the two files.
2. Pick **Byte diff** mode and set the block size (default 4 KB).
3. Click **Compare** and wait for the progress bar to finish.
4. Use **Next Difference** (F7) to step through changed regions.

**Gotcha:** Files of different lengths report a trailing-length difference; this is expected and not a corruption.

### Recipe 6: Extract a line range to a new file

Save just the interesting slice of a giant file without copying everything.

1. Press **Ctrl+G**, enter the start line, and click **Go**.
2. Hold Shift and use **Ctrl+G** again to select through the end line.
3. Choose **File > Save Selection As**.
4. Name the output file and confirm the byte range shown in the dialog.

**Gotcha:** Saving a selection preserves original line endings and encoding; converting to UTF-8 requires the **Encoding** dropdown in the save dialog.

## FAQ
​
### Does Pctex modify the original file when I use streaming replace?

No. Streaming replace writes results to a temporary sibling file and only swaps it in after a successful write, leaving the original untouched until then.

### Can Pctex open files larger than available RAM?

Yes. Memory-mapped mode relies on the OS paging mechanism, so files far larger than physical RAM open, though random access is slower on non-SSD storage.

### What encodings does Pctex detect automatically?

Pctex auto-detects UTF-8, UTF-16 LE/BE, and common single-byte code pages on open, and you can override the guess from the status bar encoding selector.

### Does Pctex support hex editing of binary files?

Yes. Switch any open file to the hex pane with **View > Hex Mode** (Ctrl+Shift+H) and edit bytes directly, with undo history scoped per session.

## Notes

Pctex is a commercial product of Pctex Software. Windows is a trademark of Microsoft Corporation. Other product names mentioned are trademarks of their respective owners. Feature availability and file-size limits depend on the edition and build you install.

<!-- m:81ec1e626e -->
