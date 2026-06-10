# ralph-loop Skill

**Goal-autonomous checkpoint-based looping with coordinator waves, parallel subagents, and mandatory disk flush.**

This skill implements the Ralph Loop pattern: a coordinator agent repeats bounded task waves, spawning parallel workers, anchored entirely in on-disk JSON checkpoint files (never chat memory). When verification gates pass, the loop terminates. When they fail, the coordinator re-enters with the same calibrated prompt.

## How to Use It

Activate by requesting any multi-wave bounded task that benefits from checkpointed progress:

- "Run the data migration in autonomous waves until all records are processed"
- "Fill all templates floor-by-floor with parallel workers and checkpoint after each floor"
- "Resume the migration from the last progress checkpoint"
- "Set up a Ralph Loop coordinator for multi-step batch processing"

The skill instructs the agent to:

1. Read progress JSON from disk (not chat)
2. Spawn up to 6 parallel workers with independent scopes
3. Run jq verification gates after each wave
4. Flush JSON + human-readable reports to disk
5. Decide next loop, serialize dependencies, or declare done

## Installation

### With the `skills` CLI (recommended)

```bash
npx skills add arterm-sedov/ralph-loop-skill --skill ralph-loop
```

### Manual (clone and copy)

```bash
git clone https://github.com/arterm-sedov/ralph-loop-skill.git
cd ralph-loop-skill
```

```bash
# Linux/macOS
rm -rf ~/.agents/skills/ralph-loop
cp -r skills/ralph-loop ~/.agents/skills/ralph-loop
```

```powershell
# Windows PowerShell
Remove-Item -Recurse -Force ~/.agents/skills/ralph-loop -ErrorAction SilentlyContinue
Copy-Item -Recurse skills\ralph-loop ~/.agents/skills\ralph-loop
```

Restart the agent or reload skills for discovery.

## Instance Wiring

This is an **agnostic** (platform-generic) skill. To use it in a specific project:

1. Copy `references/ralph_loop_goal_autonomy.md` into your instance's skill references
2. Create an instance skill (e.g. `ralph-loop-instance`) that defines concrete paths, scopes, and verification gates
3. Point the instance skill back to this agnostic skill as its guardrail source

## Recommended Supporting Skills

- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) — for forking instance consumer skills
