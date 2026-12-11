# Talent Market Scout Agent — Design Write-Up

## 1. Architecture & State Design

The agent is implemented as an explicit LangGraph `StateGraph` (`src/talent_scout/graph.py`) backed by a `MemorySaver` checkpointer and a typed `ScoutState` schema. The core design principle is **separating probabilistic LLM reasoning from deterministic computation**:

- **LLM responsibilities:** Request normalization and ambiguity detection (`intake`, `clarify`), selecting arguments for the `search_adzuna_jobs` `@tool` (`fetch_postings`), extracting structured skills and pay-period hints in bounded batches (`analyze_postings`, capped at `<= 200` postings and `<= 24,000` characters per batch), and writing the 2–3 sentence narrative summary (`write_brief`).
- **Python responsibilities:** Relevance filtering, deduplication by posting ID and `(title, company, location)` signature, skill alias merging (e.g., `Postgres` -> `PostgreSQL`) counted once per posting, pay-period annualization, median and interquartile range (25th–75th percentile) calculation, confidence tagging, and Pydantic validation (`MarketBrief`).

`ScoutState` stores the raw request, normalized `HiringRequest`, routing flags (`is_clear`, `missing_fields`), bounded `clarification_history`, `SearchPlan`, deduplicated `collected_postings`, `broadening_attempts`, per-posting `extracted_evidence`, `failed_batches`, `analysis_summary`, and the final `MarketBrief` + `rendered_markdown`. Keeping both raw postings and `evidence_ids` in state ensures every number in the final brief traces back to specific Adzuna posting IDs.

## 2. Human-in-the-Loop (Pause & Resume)

When `intake` detects a missing or overly broad role (e.g., `"Engineer"`) or location (e.g., `"Texas"`), a conditional edge routes to `clarify`. `clarify` calls LangGraph's `interrupt()` with 1–3 targeted questions, suspending execution and persisting state in `MemorySaver` under the session's `thread_id`.

In `src/talent_scout/cli.py`, the CLI detects `"__interrupt__"` in the graph output, prints the questions, reads the user's answer, and resumes the exact same `thread_id` with `Command(resume=answer)`. If the follow-up answer is still vague, the graph loops back to `clarify` for the specific missing field up to `MAX_CLARIFICATION_ATTEMPTS = 2`, then exits cleanly via `abort_run` with an actionable message rather than looping or guessing.

## 3. Failure Modes & Mitigations

- **LLM batch failures or context overflow:** Long descriptions are chunked into smaller batches (`<= 200` postings, `<= 24,000` chars). If a batch fails, `failed_batches` is incremented and its postings are excluded from `postings_analyzed` rather than silently counted as zero-skill postings.
- **Thin or zero search results:** `route_after_fetch` allows at most two broadening attempts (widening title variants, then extending `max_days_old`) while preserving confirmed location scope. If results remain thin, the brief still completes with `Low` confidence tags and explicit `RunNotes.limitations`.
- **Messy or missing pay data:** Adzuna-predicted salaries and ambiguous pay units are excluded from employer-disclosed statistics, and the recommended salary band is left `Unspecified` when fewer than 5 employer-disclosed postings exist.
- **API rate limits and timeouts:** `AdzunaClient` applies bounded HTTP retries (separate from search broadening) and never logs or surfaces API credentials.

## 4. What I Would Build Next

1. **Persistent checkpointer & LangGraph Store:** Replace `MemorySaver` with SQLite/Postgres checkpointing and add a `Store` for cross-run user preferences (default currency, target market).
2. **Parallel batch analysis:** Use LangGraph's `Send` API to fan out LLM extraction batches concurrently.
3. **Minimal web UI:** Expose the `interrupt()` / `Command(resume=...)` lifecycle over FastAPI + SSE so a Customer Success Manager can review and approve the `SearchPlan` before fetching.
