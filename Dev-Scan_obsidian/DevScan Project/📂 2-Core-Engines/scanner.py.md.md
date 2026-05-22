---
tags: #python #os #file-system
---
# Scanner Engine (`scanner.py`)

The Scanner is responsible for safely traversing the user's directory and extracting source code into memory as `FileResult` objects.

## Key Functionalities
* **Directory Traversal:** Uses `os.walk` to recursively search folders.
* **Performance Optimization:** Modifies the `dirs` list in-place to completely skip hidden folders (e.g., `.git`) and `__pycache__` to save processing time.
* **Symlink Deduplication:** Uses `resolved_path` and a Python `set()` to ensure files are only read once, even if multiple shortcuts point to them.
* **Fault Tolerance:** Wraps file reading in `try...except` blocks to catch `UnicodeDecodeError` and `PermissionError`, ensuring the CLI skips locked/corrupted files instead of crashing.