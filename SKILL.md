---
name: cut-grid-assets
description: Slice grid-based asset sheets into individual PNG files. Use when the user asks to cut, split, crop, batch-process, or extract assets from AI-generated sprite sheets, icon sheets, game asset grids, tile sheets, or images arranged in rows and columns, especially when they mention grid cells, rows/columns, trimming blank background, transparent background, contact-sheet previews, or one-click processing.
---

# Cut Grid Assets

## Overview

Use the local `asset-grid-cutter` project to split grid asset sheets into individual PNG files. Prefer the CLI for repeatable batch work and the GUI when the user wants a point-and-click workflow with preview inspection.

Default local project path:

```bash
/Users/zoe/Desktop/GitWork/AI 素材处理站/asset-grid-cutter
```

GitHub project:

```bash
https://github.com/yuyeming0115/asset-grid-cutter
```

## Workflow

1. Identify the input image or folder.
2. Determine grid size from the user, the image, or visual inspection. The common default for the user's current assets is `--rows 6 --cols 12`.
3. Use grid-line detection by default. Add `--no-detect-grid` only if detection fails or the sheet has no visible grid lines.
4. Use `--trim --padding 8 --preview` by default for AI asset sheets with white or near-white cells.
5. Use `--transparent-bg` only when the user explicitly wants transparent output or after warning that soft shadows/highlights can be affected.
6. Verify the run by checking the console output, `manifest.json`, file count, and preview image.

## CLI Commands

Run from the project directory:

```bash
cd "/Users/zoe/Desktop/GitWork/AI 素材处理站/asset-grid-cutter"
python3 asset_grid_cutter.py "/path/to/sheet.png" --rows 6 --cols 12 --trim --padding 8 --preview
```

Process a folder:

```bash
cd "/Users/zoe/Desktop/GitWork/AI 素材处理站/asset-grid-cutter"
python3 asset_grid_cutter.py "/path/to/input-folder" -o "/path/to/output-folder" --rows 6 --cols 12 --trim --padding 8 --preview
```

Fallback to equal splitting:

```bash
python3 asset_grid_cutter.py "/path/to/sheet.png" --rows 6 --cols 12 --no-detect-grid --trim --padding 8 --preview
```

Transparent-background test:

```bash
python3 asset_grid_cutter.py "/path/to/sheet.png" --rows 6 --cols 12 --trim --padding 8 --transparent-bg --preview
```

## GUI

For point-and-click use, open:

```bash
"/Users/zoe/Desktop/GitWork/AI 素材处理站/asset-grid-cutter/Asset Grid Cutter.command"
```

Or run:

```bash
cd "/Users/zoe/Desktop/GitWork/AI 素材处理站/asset-grid-cutter"
python3 asset_grid_cutter_gui.py
```

Use the GUI when the user wants to manually choose files/folders, adjust row/column values, inspect the generated preview in-window, open the output folder, or avoid terminal commands.

## Validation

After cutting, confirm:

- The console says `OK ... 72 PNGs (12x6, detected)` or the expected count.
- The output folder contains `manifest.json`.
- The preview image shows no shifted cuts or missing cells.
- If `--trim` was used, shadows are preserved and assets are not cropped too tightly.
- If `--transparent-bg` was used, inspect several assets for damaged shadows or halos.

If the count is wrong, rerun with explicit `--rows` and `--cols`. If grid detection picks wrong lines, rerun with `--no-detect-grid`.
