---
tags: #python #ast #static-analysis #algorithms
---
# Analyser Engine (`analyser.py`)

The intellectual core of DevScan. It reads the raw strings from [[scanner.py.md|scanner.py]] and performs mathematical static analysis.

## Key Functionalities
* **AST Parsing:** Uses `ast.parse()` and a custom `ast.NodeVisitor` subclass to read Python code as a tree structure rather than plain text.
* **Cyclomatic Complexity:** Calculates how many independent paths exist in a function. Base score is 1. Adds +1 for every `if`, `elif`, `for`, `while`, `except`, and `match` case encountered in the AST. 
* **Dead Function Detection:** Operates in a two-pass system:
  1. Collects a list of *every* function defined.
  2. Collects a `set()` of *every* function called.
  3. Returns the difference (functions that exist but are never used).
* **Health Scoring:** Assigns a Red, Yellow, or Green status based on strict numerical thresholds (e.g., Max Complexity >= 10 results in Red).