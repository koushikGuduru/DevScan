---
tags: #project #python #cli #ast #llm #portfolio
date: 2026-05-23
status: Complete (v1.0)
---
# DevScan: Local Codebase Health Analyzer

DevScan is a standalone Python command-line interface (CLI) tool. It performs static analysis on local repositories to produce a color-coded health report, complemented by an interactive, locally-hosted AI developer assistant.

## Core Capabilities
1. **Static Analysis:** Uses Python's built-in AST (Abstract Syntax Tree) to parse code without executing it.
2. **Health Metrics:** Calculates cyclomatic complexity, counts TODOs, and detects duplicate/dead functions.
3. **Interactive Local AI:** Connects to a local Ollama server running the **Phi-3** model to provide refactoring verdicts and answer questions about specific lines of code.
4. **OS Integration:** Executable globally via terminal or via a custom Windows drag-and-drop batch script.

## System Architecture
The application is strictly modular. Data flows linearly through the following engines:
1. [[cli.py.md|cli.py]] (Entry Point & Argument Parsing) ->
2. [[scanner.py.md|scanner.py]] (File Traversal) ->
3. [[analyser.py.md|analyser.py]] (AST Parsing & Complexity Math) ->
4. [[reporter.py.md|reporter.py]] (Rich Terminal/JSON Output) ->
5. [[ai_summary.py.md|ai_summary.py]] (Ollama Phi-3 Chat Loop)

All modules communicate using strict data structures defined in [[models.py.md]].