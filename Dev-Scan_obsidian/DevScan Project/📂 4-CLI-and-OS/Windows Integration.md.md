---
tags: #windows #batch #cli #ux #dev-environment
date: 2026-05-23
---
---

## tags: #windows #batch #os-integration #cli #ux

# OS Integration & Windows Batch Script

To make DevScan behave like a native Windows application rather than just a terminal script, we implemented a custom batch file wrapper and a desktop shortcut. This completely removes the need to manually `cd` through directories.

## 1. The Execution Wrapper (`scanit.bat`)

This file is placed directly in the Python Scripts PATH (`C:\Users\...\Python314\Scripts\`) so that Windows recognizes `scanit` as a global system command.

### Key Batch Script Logic

- **Delayed Expansion:** Uses `setlocal enabledelayedexpansion` to ensure variables update correctly inside loops or `if` statements.
- **Input Trapping:** Uses `set /p` to pause the terminal and explicitly ask the user for a folder path. It enforces a strict loop (`goto PROMPT`) if the user hits Enter without providing a path.
- **Drag-and-Drop UX:** Windows automatically wraps dragged folders in double quotes (e.g., `"C:\Project"`). Passing quoted strings into Python's `argparse` can cause crashes. The script sanitizes the input using `set target_dir=!target_dir:"=!`, which strips all hidden quotes before passing the variable to DevScan.

### Batch Script Code

```batch
@echo off
setlocal enabledelayedexpansion
echo =========================================
echo         DevScan Codebase Analyser
echo =========================================
echo.

:PROMPT
set "target_dir="
set /p target_dir="Enter the EXACT folder path (or drag and drop it here): "

:: Enforce input
if "%target_dir%"=="" (
    echo [Error] You must provide a path!
    echo.
    goto PROMPT
)

:: Strip hidden quotes from drag-and-drop
set target_dir=!target_dir:"=!

echo.
echo Scanning: "!target_dir!"
devscan "!target_dir!"

echo.
pause
endlocal
```

## 2. The Desktop Shortcut

A dedicated desktop icon provides one-click access to the DevScan environment without needing to navigate through folders manually.

### Shortcut Configuration

- **Target:** `cmd.exe`
- **Start In:** Set to your root project directory (e.g., `C:\Users\koushik\OneDrive\Desktop`) to act as a convenient base path.

### Execution Flow

1. Double-clicking the shortcut opens the command prompt.
2. The user types `scanit` and hits Enter.
3. The batch script pauses and prompts for input.
4. The user drags the target folder directly into the window and hits Enter.
5. DevScan executes, analyzes the codebase, and displays the final UI report.

## Installation Steps

### Step 1: Create the Batch File

1. Open Notepad or any text editor.
2. Copy the batch script code above.
3. Save the file as `scanit.bat` in `C:\Users\{YourUsername}\Python314\Scripts\`.

### Step 2: Create the Desktop Shortcut

1. Right-click on your desktop and select **New > Shortcut**.
2. Enter the location: `cmd.exe`
3. Name it: `DevScan`
4. Right-click the created shortcut and select **Properties**.
5. In the **Start in** field, enter your project root directory.
6. Click **OK**.

### Step 3: Test the Setup

1. Double-click the **DevScan** shortcut.
2. Type `scanit` and press Enter.
3. Either paste the folder path or drag and drop it into the terminal.
4. Press Enter to execute DevScan.

## Troubleshooting

- **Command not recognized:** Ensure the batch file is in the correct Python Scripts directory and the system PATH includes it.
- **Path issues:** Use absolute paths and avoid special characters in folder names.
- **Quote-related errors:** The script automatically strips quotes, but if issues persist, verify the batch file encoding is ANSI (not UTF-8).