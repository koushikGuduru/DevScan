---
tags: #python #argparse #windows #batch
---
# CLI & OS Integration

DevScan needs to be easily accessible from anywhere on the system.

## 1. Entry Point (`cli.py`)
* Uses `argparse` to handle terminal flags (`--lang`, `--format`, `--no-ai`).
* Sets up the global `logging` context.
* Wraps the entire application execution in a global `try...except Exception` block to guarantee a clean exit code `1` and user-friendly error message if anything catastrophically fails.

## 2. Packaging (`setup.py`)
* Uses `py_modules` to package flat files.
* Creates the global `devscan` terminal command by linking it to `cli:main`.

## 3. Windows Batch Wrapper (`scanit.bat`)
* A custom `.bat` script placed in the Python Scripts PATH.
* Traps user input using `set /p`.
* Allows for drag-and-drop folder execution by stripping hidden Windows path quotes using `set target_dir=!target_dir:"=!`.