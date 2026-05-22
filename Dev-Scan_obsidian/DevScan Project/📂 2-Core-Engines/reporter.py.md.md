---
tags: #python #cli-ui #json #rich
---
# Reporting Engine (`reporter.py`)

Translates the raw data dictionaries from [[analyser.py.md|analyser.py]] into human-readable or machine-readable formats.

## Key Functionalities
* **Rich Terminal UI:** Utilizes the `rich` library to render a color-coded table. Files are sorted alphabetically to guarantee identical output on repeated runs. Dynamic BBCode-style tags `[red]...[/red]` apply the health colors.
* **JSON Export:** Wraps the data in a schema-compliant JSON structure. Uses `Path.mkdir(parents=True)` to ensure the export directory exists before attempting to write the file, preventing crashes.