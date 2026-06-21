# Sharp CV-P09FX AC Manual — Synthetic Q&A Dataset Generator

Generates a grounded Q&A dataset from the Sharp portable AC manual using:
- **NeMo Data Designer** (`data-designer`, latest) for the pipeline
- **DeepInfra** as the LLM backend (OpenAI-compatible endpoint)
- **LLM-as-Judge** for automatic quality scoring

Output: filtered JSONL ready for fine-tuning + full CSV for analysis.
