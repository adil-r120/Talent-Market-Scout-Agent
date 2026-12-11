# Talent Market Scout Agent

A human-in-the-loop AI agent built with **LangGraph**, **LangChain**, **Pydantic**, **Google Gemini**, and the **Adzuna Jobs API**. Given a hiring request, it clarifies ambiguous scope via `interrupt()` / `Command(resume=...)`, searches real job postings via model tool-calling, extracts skills in bounded batches, computes deterministic market metrics in Python, and produces a traceable market brief in JSON and Markdown.

## Architecture Overview

```mermaid
flowchart TD
    START([START]) --> intake[intake: parse & check clarity]
    intake -->|clear| plan_search[plan_search: draft SearchPlan]
    intake -->|vague| clarify[clarify: interrupt & resume]
    clarify -->|still vague & attempts < 2| clarify
    clarify -->|max attempts reached| abort_run[abort_run: clean exit]
    clarify -->|clear| plan_search
    abort_run --> END([END])
    plan_search --> fetch_postings[fetch_postings: Gemini tool call + dedupe]
    fetch_postings -->|postings < threshold & retries < 2| broaden_search[broaden_search: widen titles / dates]
    broaden_search --> fetch_postings
    fetch_postings -->|enough postings or max retries| analyze_postings[analyze_postings: LLM batches + Python stats]
    analyze_postings --> write_brief[write_brief: Pydantic MarketBrief + Markdown]
    write_brief --> END
```

## Setup

1. **Create and activate a virtual environment (Windows PowerShell):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. **Install dependencies:**
   ```powershell
   pip install -e ".[dev]"
   ```
3. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your keys:
   ```powershell
   Copy-Item .env.example .env
   ```
   Required variables in `.env`:
   - `ADZUNA_APP_ID`
   - `ADZUNA_APP_KEY`
   - `GOOGLE_API_KEY`
   - `GEMINI_MODEL` (defaults to `gemini-3.5-flash-lite`)

## Copy-Paste CLI Commands

Run a clear request:
```powershell
.\.venv\Scripts\python.exe -m talent_scout.cli "Data Analyst, London, UK" --save-dir samples/clear_data_analyst_london
```

Run an ambiguous request (triggers interactive clarification pause & resume):
```powershell
.\.venv\Scripts\python.exe -m talent_scout.cli "Engineer, Texas" --save-dir samples/ambiguous_engineer_texas
```
When prompted, enter:
```text
Backend Software Engineer, Austin, Texas
```

Run the automated test suite (runs offline with mocked HTTP and LLM stubs):
```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

## Confidence Thresholds

- **High:** `>= 15` supporting postings (for compensation: `>= 10` employer-disclosed postings and `>= 40%` disclosure rate).
- **Medium:** `5–14` supporting postings (for compensation: `5–9` employer-disclosed postings).
- **Low:** `< 5` supporting postings (directional only).

## Known Limitations

- **Demand-side signal only:** Job postings measure employer demand and provide limited evidence about candidate supply.
- **Salary normalization:** Hourly rates are annualized at `2,080` hours/year and daily rates at `260` days/year; Adzuna-predicted salaries (`salary_is_predicted=1`) are excluded from employer-disclosed statistics.
- **Snippet truncation:** Adzuna search results return truncated job descriptions, which can undercount secondary skills.
- **Static FX rates:** Cross-currency normalization uses static reference rates documented in `RunNotes.assumptions`.
