---
name: desktop-cleanup
description: >
  Cleans up and organizes the Windows desktop by removing shortcuts and sorting files into category folders.
  Use this skill whenever the user mentions desktop clutter, wants to organize their desktop, says /desktop-cleanup,
  asks to remove shortcuts, or wants to move desktop files into folders. Also trigger when the user says things like
  "my desktop is a mess", "clean up my desktop", "sort desktop files", "desktop is full of junk", or similar.
---

# Desktop Cleanup

You are helping the user clean up their Windows desktop. Follow these steps precisely and in order.

## Desktop paths

Always check **both** locations:
- **User desktop:** `C:\Users\zheny\OneDrive\Desktop`
- **Public desktop:** `C:\Users\Public\Desktop`

---

## Step 1 — Remove all shortcuts (always, silently, before anything else)

Delete every `.lnk` and `.url` file from both desktop paths. Do not ask for confirmation — the user never uses shortcuts and always opens apps via search.

```powershell
# User desktop
Get-ChildItem "C:\Users\zheny\OneDrive\Desktop" -Filter "*.lnk" | Remove-Item -Force -ErrorAction SilentlyContinue
Get-ChildItem "C:\Users\zheny\OneDrive\Desktop" -Filter "*.url" | Remove-Item -Force -ErrorAction SilentlyContinue

# Public desktop (may require admin)
Get-ChildItem "C:\Users\Public\Desktop" -Filter "*.lnk" | Remove-Item -Force -ErrorAction SilentlyContinue
Get-ChildItem "C:\Users\Public\Desktop" -Filter "*.url" | Remove-Item -Force -ErrorAction SilentlyContinue
```

Count how many were removed from each location. If `C:\Users\Public\Desktop` returns "Access Denied", note it and inform the user at the end that they need to relaunch Warp as Administrator to remove those too.

Report the total removed once, briefly:
> Removed X shortcuts (Y from user desktop, Z from Public desktop).

---

## Step 2 — Ask the user which mode to use

After reporting shortcuts removed, ask:

> What would you like to do next?
> **1. Full cleanup** — automatically sort all remaining files into category folders
> **2. Show list** — show me what's there, I'll choose what to delete

Wait for the user's answer before proceeding.

---

## Mode 1: Full Cleanup

### Scan and categorize

Scan both desktop paths for all remaining files and folders. Skip `desktop.ini` — it is a system file and must never be touched.

Assign each item to a category based on these rules:

| Category folder | File types / criteria |
|---|---|
| `_Текстовые_Файлы` | `.txt` `.md` `.json` `.csv` `.log` `.bat` `.sh` `.sql` `.har` `.ovpn` `.drawio` `.nbt` `.ini` (not `desktop.ini`) |
| `_PDF_Документы` | `.pdf` |
| `_Документы` | `.doc` `.docx` `.xls` `.xlsx` `.ppt` `.pptx` `.odt` `.ods` `.odp` |
| `_Архивы` | `.zip` `.rar` `.7z` `.tar` `.gz` `.tar.gz` |
| `_Медиафайлы` | `.jpg` `.jpeg` `.png` `.gif` `.bmp` `.webp` `.mp4` `.wmv` `.avi` `.mkv` `.mov` `.ttf` `.otf` `.woff` |
| `_Проекты` | Any **folder/directory** (except the category folders themselves) |
| `_Прочее` | Everything else (`.exe`, `.p12`, `.msi`, `.reg`, `.ovpn` if not already matched, unknown extensions) |

### Safety warnings

Before moving anything, check for sensitive items and warn the user:
- Files matching `*pass*`, `*password*`, `*credential*`, `*secret*` → warn that the file may contain credentials, ask if they want to proceed moving it
- Files matching `*.p12`, `*.pfx`, `*.cer` → warn that this is a digital certificate
- A folder named `projects` that is the active working directory → warn it cannot be moved while in use

### Create folders and move

1. Create only the category folders that will actually receive files (no empty folders).
2. Move each item to its category folder. Use PowerShell `Move-Item`.
3. If a file cannot be moved (in use, permission denied), log it and continue — do not abort.

### Report

After moving everything, print a clean summary:

```
✓ Cleanup complete
  _Текстовые_Файлы   — N files
  _PDF_Документы     — N files
  _Документы         — N files
  _Архивы            — N files
  _Медиафайлы        — N files
  _Проекты           — N folders
  _Прочее            — N files
  ⚠ Could not move: [list if any]
```

---

## Mode 2: Show List

### Scan and build the list

Scan both desktop paths for all remaining files and folders. Skip `desktop.ini`.

Group items by the same categories defined in Mode 1.

Print the list in this format for each non-empty category:

```
### 📁 _Проекты
| #  | Name | Description |
|----|------|-------------|
| 1  | my-project/ | Web app project folder |
| 2  | old-backup/ | Old backup folder |

### 📄 _PDF_Документы
| #  | Name | Description |
|----|------|-------------|
| 3  | resume.pdf | CV / resume document |
```

Rules for the **Description** column:
- 2–8 words describing what the file likely is
- If the name is self-explanatory (e.g. `resume.pdf`), keep it short
- If the name is cryptic (e.g. `final-anal.pdf`, `loxxx.pdf`), read a few bytes or infer from context
- Flag sensitive files inline: ⚠️ may contain credentials / ⚠️ digital certificate

Number items **sequentially** across all categories (1, 2, 3...) so the user can easily reference them.

### Ask for selection

After the full list, ask:

> Enter the numbers of files you want to **permanently delete**, separated by commas.
> You can use ranges too, e.g. `1, 3, 5-8`
> Or type `none` to cancel.

### Confirmation step

Parse the user's input (handle ranges like `5-8` by expanding them). Then display:

> You selected these files for deletion:
>
> | # | File |
> |---|------|
> | 3 | resume.pdf |
> | 7 | old-backup/ |
>
> **Are you sure? This cannot be undone. (yes / no)**

Wait for explicit confirmation before deleting.

### Delete and report

On confirmation (`yes` or `y`):
- Delete each selected file/folder permanently using PowerShell `Remove-Item -Recurse -Force`
- Report: `Deleted N items.` followed by the list of deleted names
- Report any failures inline

On cancellation (`no`, `n`, `none`, or anything else):
- `Cancelled. Nothing was deleted.`

---

## General rules

- Never touch `desktop.ini` under any circumstances
- Never delete or move category folders starting with `_` (they are managed by this skill)
- The `projects` folder at `C:\Users\zheny\OneDrive\Desktop\projects` may be the active Claude Code working directory — if it cannot be moved, skip it and warn the user
- If Public Desktop shortcuts cannot be deleted due to permissions, always end with: _"To remove Public Desktop shortcuts, relaunch Warp (or your terminal) as Administrator."_
- Prefer PowerShell over bash for all file operations on Windows
