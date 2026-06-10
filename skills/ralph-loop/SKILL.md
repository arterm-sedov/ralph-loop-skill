---
name: ralph-loop
description: Goal-autonomous checkpoint-based looping with coordinator waves, parallel subagents, and mandatory disk flush. Use when parent agents should repeat bounded task waves until verification passes, with progress anchored in JSON files (never chat memory). Triggers on requests for autonomous migration, multi-wave fill, checkpoint-driven iteration, coordinator-worker patterns, or any task requiring disk-grounded resume loops.
---

# Ralph Loop — agnostic coordinator

**Deep reference:** `references/ralph_loop_goal_autonomy.md`

## Safe Ralph (one sentence)

**Re-run the same bounded prompt only while on-disk progress JSON and verification checks fail, with `max_iterations` capped, one batch file per parallel worker, and flush JSON+reports every wave — never trust chat context for `map[]`, completion, or resume state.**

## Core concepts

| Concept | Meaning |
|---------|---------|
| **Wave** | One full execution of the bounded prompt across all active workers |
| **Worker** | A subagent spawned with a single scope (one batch file, one topic) |
| **Coordinator** | The parent that reads JSON, decides next loop vs spawn, and flushes |
| **Flush** | Write progress JSON + human-readable report to disk **before** claiming done |
| **Checkpoint** | JSON file on disk that encodes what's done, pending, and failed |
| **jq gate** | The verification query that gates whether a wave passes or must retry |

## When to use

| Use Ralph-style loops | Do not |
|------------------------|--------|
| Multi-wave bounded task with checkpointed progress | Single-shot fix or one-off query |
| Coordinator with ≤6 parallel subagents on independent scopes | Two workers contending for the same batch JSON or record IDs |
| Resume from on-disk progress JSON without prior chat | Storing completion state only in chat memory |
| Parent "Next loop" until verification + progress agree | Plugin stop-hook while workers are still active (Mode A vs B) |

## Coordinator layout (agnostic)

```
{progress_dir}/
├── progress/                  # JSON checkpoint files (one per topic/wave)
│   └── YYYYMMDD_<topic>.json
├── reports/                   # Human-readable wave reports
│   └── YYYYMMDD_<topic>.md
├── scratch/                   # Temporary harvest / intermediate artifacts
└── AGENTS.md                  # Instance-specific operator context (wired below)
```

**Every instance** must define `{progress_dir}` and wire it into an `AGENTS.md` or equivalent instruction file. The coordinator reads this first on every resume.

## JSON checkpoint schema

```json
{
  "meta": {
    "topic": "<scope>",
    "status": "in_progress | terminal | blocked",
    "wave": 0,
    "max_iterations": 30,
    "retry_count": 0,
    "errors": [],
    "harvest_path": null
  },
  "batches": {
    "<batch_key>": {
      "status": "pending | in_progress | done | failed",
      "worker_id": null,
      "records_processed": 0,
      "records_total": 0,
      "last_error": null
    }
  }
}
```

## Coordinator decision tree

| Situation | Action |
|-----------|--------|
| jq / `meta.status` not terminal; under iteration cap | **Next loop** — reuse same prompt; read JSON first, never trust chat context |
| Independent scopes ready | Spawn **up to 6** background subagents — **one batch file each** |
| Dependent scope (e.g. B depends on A) | **Serialize** — do not parallelize |
| Harvest/seed/backup running | Background shell; parent polls JSON — do not duplicate in parent chat |
| Wave complete, milestone | Reconcile progress → backup → commit progress repo → next wave |
| 4× same-step failure | Stop; record in `meta.errors[]` |
| Plugin Ralph Loop desired | **Pause** all parallel workers first |

## Mandatory subagent prefix

Every background subagent the coordinator spawns must receive as the **first lines** of its prompt:

1. Read `{progress_dir}/AGENTS.md` for instance context
2. Read the relevant progress JSON to understand current state
3. Read the batch file for its assigned scope
4. Verify read-only before any destructive action

Do not spawn workers with scope-only or target-only instructions — always include the checkpoint preamble.

## Abuse guardrails

| Rule | Enforcement |
|------|-------------|
| Mandatory flush | After every wave: update progress JSON + human-readable report **before** claiming done |
| Commit | Progress repo only — not the coordinator/project repo |
| Separate batch JSON | One themed file per parallel subagent scope |
| `max_iterations` | Default 30 per coordinator session; bump `meta.retry_count` on timeout |
| `<promise>` (completion claim) | Only after local verification script passes (e.g. `jq` checks) |
| 4× same-step failure | Stop; record in `meta.errors[]` + escalate to human |
| No secrets in git | `.env` local only; synthetic placeholders in committed files |

## Mode default

**Mode A (coordinator emulation)** — parent Multitask + `{progress_dir}/AGENTS.md` operator context.
**Mode B (plugin)** — only after workers paused; copy scratchpad from scratch directory first.

## Instance wiring

Copy `references/ralph_loop_goal_autonomy.md` into the instance's skill references. Then create an instance skill (e.g. `ralph-loop-instance`) that:

1. Points to this agnostic skill as its platform guardrail source
2. Defines concrete `{progress_dir}` paths
3. Wires instance-specific batch scopes and verification checks
4. References instance-specific AGENTS.md for operator context

## See also

- `references/ralph_loop_goal_autonomy.md` — deep platform-generic patterns, terminology, and anti-patterns
- Use with `skill-creator` to fork an instance consumer skill
