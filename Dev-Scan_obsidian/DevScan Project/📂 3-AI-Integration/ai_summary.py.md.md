---
tags: #ai #llm #ollama #prompt-engineering #phi3
---
# AI Summary Engine (`ai_summary.py`)

Transforms the static analysis tool into an interactive Agentic Developer Assistant, running entirely locally.

## Key Functionalities
* **Local Fallback:** Bypasses OpenAI entirely and routes HTTP POST requests to `http://localhost:11434/api/chat` (Ollama).
* **Prompt Injection:** To allow the AI to pinpoint specific lines of code, the module finds the `worst_file` from the summary, attaches line numbers `(e.g., 1: def main():)` to the raw code, and injects it into the System Prompt.
* **Interactive NLP Loop:** Uses a `while True` loop to maintain a chat session. Appends the user's questions and the AI's responses to a `messages` array to preserve conversation memory.
* **Cold Start Handling:** Implements a 120-second timeout on the `requests` library to give the machine enough time to load the Phi-3 model into RAM during the first boot.