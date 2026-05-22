---
tags: #glossary #definitions #reference #architecture
---
# DevScan: Glossary of Technical Terms

This document defines the core computer science concepts, metrics, and architecture patterns utilized throughout the DevScan project.

## Code Analysis & Metrics
* **Static Analysis:** The process of examining source code to find errors, gather metrics, or analyze structure *without* actually executing or running the program.
* **AST (Abstract Syntax Tree):** A hierarchical tree representation of the syntactic structure of source code. DevScan uses Python's built-in `ast` module to read code as a logical tree (nodes representing functions, loops, variables) rather than just a list of raw text strings.
* **Cyclomatic Complexity:** A software metric used to indicate the complexity of a program. It measures the number of linearly independent paths through a function's source code. (e.g., A function with no branches has a score of 1. Every `if`, `for`, or `while` loop adds +1).
* **Dead Function:** A function that is defined in the codebase but its name never appears in any call expression. It takes up space but is never executed.
* **Duplicate Function:** A function name that is defined identically in more than one file across the project, often indicating a need for refactoring or a shared utility file.

## Artificial Intelligence
* **LLM (Large Language Model):** A deep learning model trained on vast amounts of text. DevScan uses **Phi-3**, a highly efficient model capable of running locally on consumer hardware.
* **Local Inference:** Running an AI model entirely on the user's local hardware (CPU/RAM) rather than sending data to a cloud server like OpenAI. This guarantees privacy and zero API costs.
* **Prompt Injection / Dynamic Context:** The technique of programmatically inserting context (like the raw source code and line numbers of the most complex file) into the AI's hidden system instructions before the user ever types a message.
* **Cold Start:** The initial latency period (often 15 to 120 seconds) when an AI server (like Ollama) must load a massive multi-gigabyte model file from the hard drive into system RAM before it can generate its first response.

## Architecture & Tooling
* **CLI (Command-Line Interface):** A text-based user interface used to view and manage computer files and execute programs.
* **Type Hinting & Dataclasses:** Python features used in [[models.py.md|models.py]] to enforce strict data structures. `Dataclasses` automatically generate boilerplate code (like `__init__`), while `TypedDict` ensures dictionaries contain specific, expected keys.
* **Batch Script (`.bat`):** A plain text file containing a sequence of commands for the Windows operating system. Used in DevScan's OS integration to trap user input and bypass terminal navigation.
* **Recursive Traversal:** An algorithm that repeats its own logic to explore deep structures. DevScan uses this (via `os.walk`) to endlessly dig through folders inside of folders until it finds every single target file.