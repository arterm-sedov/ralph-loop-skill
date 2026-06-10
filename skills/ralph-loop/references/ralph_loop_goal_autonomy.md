# Ralph Loop — Goal Autonomy (platform-generic)

## Purpose

This document defines the agnostic execution patterns for the Ralph Loop coordinator-worker model. It is intended to be copied into instance skill references and serves as the ground truth for how autonomous checkpoint-based loops operate — regardless of domain (migration, fill, transform, harvest, verification).

## Terminology

| Term | Definition |
|------|-----------|
| **RL** | Ralph Loop — the overall pattern of bounded re-execution with disk checkpoints |
| **Coordinator** | The parent agent that reads state, spawns/waits for workers, runs jq gates, and decides next wave |
| **Worker** | A subagent spawned with a single batch scope — never shares a batch file |
| **Wave** | One coordinator iteration where all active workers complete and the coordinator flushes + decides |
| **Batch JSON** | A scoped work-unit file that one worker owns during a wave |
| **jq gate** | A verification query (typically `jq`-style) that must pass before claiming a scope done |
| **Flush** | The mandatory disk write of progress JSON + human-readable report after every wave |
| **Ralph plugin** | A stop-hook plugin for embed-mode Ralph (Mode B); mutually exclusive with running workers |

## Execution model

```
┌──────────────┐
│  Coordinator │  reads progress JSON → spawns workers → polls → jq gate → flushes → decides
└──────┬───────┘
       │ spawns up to 6 workers (one scope each)
       ▼
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Worker 1│  │ Worker 2│  │ Worker N│   independent scopes, no shared batch files
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     ▼            ▼            ▼
  progress/    progress/    progress/
  topic_a.json topic_b.json topic_c.json
```

## The wave lifecycle

1. **Pre-wave**: Coordinator reads all progress JSON files. Determines which scopes are ready.
2. **Spawn**: Coordinator spawns one subagent per ready scope (≤6), each with:
   - The checkpoint preamble (AGENTS.md → progress JSON → batch file → read-only verify)
   - Its assigned batch scope
   - The bounded prompt
3. **Poll**: Coordinator waits for all workers to complete. Workers write to their batch records.
4. **jq gate**: Coordinator runs verification queries against progress JSON.
5. **Flush**: Coordinator writes updated progress JSON + human-readable report.
6. **Decide**: Next loop, serialize dependent scopes, escalate failure, or declare done.

## Parallelism rules

- **Up to 6 parallel workers** per wave — more risks cross-contamination and coordinator context pressure
- **One batch file per worker** — never assign two workers to the same JSON
- **Dependent scopes serialize** — if scope B needs scope A's output, run A first, flush, then B
- **Background harvest/seed/backup** — shell-level, never duplicated in parent chat

## Verification (jq gate)

Every scope must define at least one jq-style verification query. Examples:

```bash
# All batches in scope done
jq -e '.batches | to_entries | map(select(.value.status != "done")) | length == 0' progress/topic.json

# Terminal status reached
jq -e '.meta.status == "terminal"' progress/topic.json

# All records processed
jq -e '[.batches[].records_processed] | add >= [.batches[].records_total] | add' progress/topic.json
```

The coordinator must run these checks from disk — never from chat context. The `<promise>` of completion is only valid after all jq gates pass.

## Anti-patterns

| Anti-pattern | Why it fails |
|--------------|--------------|
| Trusting chat for `map[]` or completion | Chat context is lossy; only disk is ground truth |
| Spawning workers without checkpoint preamble | Workers start blind, repeat work, or break invariants |
| Two workers on same batch JSON | Race conditions, double-processing, conflicting writes |
| Skipping flush before claiming done | Power loss or crash loses all progress since last flush |
| Resuming without reading progress JSON first | Coordinator repeats completed work or skips pending |
| Storing target record IDs only in chat | IDs are lost on context reset; must be in batch JSON |
| Exceeding max_iterations silently | Masks systemic issues; must escalate |

## Recovery patterns

1. **Mid-wave crash**: On resume, coordinator reads progress JSON, finds wave incomplete, re-spawns workers for scopes still `in_progress`.
2. **Worker timeout**: Bump `meta.retry_count`, re-spawn the worker (same scope, same batch file).
3. **4× same-step failure**: Record in `meta.errors[]`, mark batch `failed`, escalate to human — do not loop indefinitely.
4. **Verification gate fails**: Record specific failure in report, adjust prompt, next loop.
5. **Context exhaustion**: Commit progress repo, restart coordinator session, read JSON first.

## Instance wiring checklist

When creating an instance consumer of this pattern:

- [ ] Define `{progress_dir}` — the root directory for progress artifacts
- [ ] Create `{progress_dir}/AGENTS.md` with operator context and scope descriptions
- [ ] Create initial progress JSON files with correct `max_iterations` and batch scopes
- [ ] Define jq gates for each scope
- [ ] Create an instance skill (e.g. `ralph-loop-instance`) that references this file
- [ ] Wire the instance skill into the agent's skills directory
- [ ] Document the instance runbook and process plan

## Cross-references

- Instance skill example: `ralph-loop-instance/SKILL.md` (consumer-side wiring)
- Coordinator prompt patterns: `ralph-loop/SKILL.md` (the parent agnostic skill)
- Tooling: `jq` for verification gates, `git` for progress commits
