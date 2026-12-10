# Unveilr AI - Multi-LLM Brand Citation & Drift Audit Bench (Concept)

An unofficial engineering concept built by **Khushboo Malik** for Unveilr AI (`unveilrai.com`).

> I was exploring how Unveilr AI helps brands show up inside ChatGPT, Perplexity, Gemini, and Claude and thought about how fast model answers drift when pricing or product docs change. So I built a small multi-LLM AEO citation audit bench that flags omitted mentions and stale facts against ground truth on sample data.

## What it demonstrates
- **Cross-Engine Citation Matrix**: Compares brand citation rank, sentiment, and factual accuracy across ChatGPT, Perplexity, Gemini, and Claude for high-intent buyer prompts.
- **Hallucination & Stale Fact Diff**: Highlights exact discrepancies (e.g., outdated pricing tier cited by an engine) and generates the concrete schema/page fix.
- **Security Hygiene**: Uses masked sample keys (`unv_api_••••(sample_key_masked)`).

## Live Demo
https://khushboo-malik.github.io/unveilr-aeo-citation-drift-audit/
