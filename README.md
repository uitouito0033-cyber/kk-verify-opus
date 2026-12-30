# kk-verify-opus

Agent harness for Physical-Engineering's Last Exam (PLE), built on the
official `plan-verify` sample (Apache-2.0) with three changes:

1. **Task MCP tools**: planner, worker and verifier can discover and call the
   task container's MCP servers via `mcp_find` / `mcp_call` (the sample
   harnesses do not call MCP at all).
2. **Engineering discipline prompts**: full input inventory first, governing
   code clauses and units quoted from task files, compute-in-code with
   explicit unit tracking, deliverable-first (a complete first version of
   every deliverable before refining), reopen-and-parse every deliverable.
3. **Verifier checklist**: path/format, completeness, independently
   recomputed key numbers, code-clause match, reconciling totals, clean
   parse; up to two verify-and-fix rounds within the time budget.

Model: `google-cloud/claude-opus-5-5` with `cache_control` marks on the
system prompt and newest message.

## Reproduce

```bash
# from a clone of https://github.com/google-research/ple beside this repo
uv run python -m kit check ../kk-verify-opus
uv run python eval/run.py ../kk-verify-opus   # writes artifacts/
```
