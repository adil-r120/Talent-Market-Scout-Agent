# Sample Runs

This directory contains two **live end-to-end** runs generated against the Adzuna Jobs API and Google Gemini (`gemini-3.5-flash-lite`):

1. **`clear_data_analyst_london/`** — Clear request (`"Data Analyst, London, UK"`), routed directly to planning and search without a clarification pause.
   - `brief.json`
   - `brief.md`
   - `clarifications.json`
2. **`ambiguous_engineer_texas/`** — Ambiguous request (`"Engineer, Texas"`), paused via LangGraph `interrupt()`, and resumed on the same `thread_id` with `"Backend Software Engineer, Austin, Texas"`.
   - `brief.json`
   - `brief.md`
   - `clarifications.json`
