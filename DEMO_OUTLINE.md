# 2–3 Minute Demo Walkthrough Outline

1. **Introduction & Graph Overview (0:00 – 0:30)**
   - Briefly state the problem: turning a raw hiring request into an evidence-backed talent market brief for a Customer Success Manager.
   - Show the Mermaid diagram in `README.md` and `ScoutState` in `src/talent_scout/graph.py` (explain the two conditional edges: `route_after_intake` for clarify/skip, and `route_after_fetch` for broaden/analyze).

2. **Ambiguous Request: Pause & Resume (0:30 – 1:15)**
   - Run the CLI with `"Engineer, Texas"`.
   - Point out `intake_node` flagging `"Engineer"` (generic role) and `"Texas"` (broad state), routing to `clarify_node`, and pausing via `interrupt()`.
   - Show `cli.py` handling `"__interrupt__"` and resuming the **same `thread_id`** with `Command(resume="Backend Software Engineer, Austin, Texas")`.

3. **Model Tool-Calling Against Adzuna (1:15 – 1:55)**
   - Show `src/talent_scout/tools.py` (`@tool("search_adzuna_jobs")`) and `fetch_postings_node` in `graph.py` (`llm.bind_tools([search_tool])`).
   - Explain how Gemini chooses the `query`, `location`, `country`, and `max_days_old` arguments from `SearchPlan`, and how `broaden_search_node` retries at most twice if relevant postings are below threshold.

4. **Traceability: Tracing One Number Back to Postings (1:55 – 2:35)**
   - Open the generated `brief.md` and `brief.json` (e.g., `samples/.../brief.json`).
   - Pick one number — e.g., **PostgreSQL posting count** or **Annualized Median Salary** — and show:
     - `compute_market_metrics` in `src/talent_scout/analysis.py` merging aliases (`Postgres` -> `PostgreSQL`) once per posting ID and excluding `salary_is_predicted=True`.
     - The `evidence_ids` array in `brief.json` linking that exact metric back to the specific Adzuna posting IDs.
