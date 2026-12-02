---
name: harness-dispatch
description: >
  Map portable worker dispatch patterns, isolation modes, and capability roles
  (from tdx HARNESS.md) to this machine's Pi/BB, Claude Code, and Codex tools
  and current model roster. Use before spawning subagents, panels, workflows,
  or handoffs when a skill names those terms.
---

# Harness dispatch

## Patterns

- `single-worker`: Pi/BB `subagent_create` (`pi -p --no-session` if host slots
  are saturated); Claude Code `Agent`; Codex `spawn_agent` or `codex exec`.
- `parallel-passes` (2–4 disjoint workers): Pi/BB `subagent_create` in bounded
  waves within the concurrent worker cap (~4), retrying cap rejections; Claude
  Code parallel `Agent`; Codex parallel `spawn_agent`.
- `cross-model-panel`: Pi/BB `subagent_create` with distinct `model` +
  `reasoningLevel` (or `bb thread spawn --parent-self` for separate worktrees
  or providers); on single-family harnesses, invoke a secondary CLI (`codex`,
  `pi -p`) if installed or disclose `"single-family panel"`.
- `batch-pipeline` (>4 targets or `bulk-finder` → `adjudicator`): Pi/BB
  `bb_workflow_run` (split runs if near per-run call caps); elsewhere run
  bounded waves of 3–4 writing structured JSON to scratch, then run an
  `adjudicator` pass over the results.
- `ownership-handoff`: Pi/BB `bb-plugin-handoff` / `bb thread spawn` with
  explicit `--provider`, `--model`, `--reasoning-level`, and a dedicated
  worktree; pass decisions with rationale, user corrections, pinned SHAs, and
  scope.

## Isolation

- `shared-workspace`: live working tree; never run concurrent mutating workers
  on the same files.
- `read-only`: static inspection only; no edits, builds, or test runs.
- `isolated-worktree`: leave live tree, branches, and external systems
  untouched; run checks/builds/browsers in a disposable detached worktree
  (`git worktree add --detach`, applying uncommitted patch and untracked files
  when needed) and remove it afterward. Under Claude Code sandbox, keep scratch
  files in `./.agent/` or `/tmp/claude/`.
- `exclusive-worktree`: dedicated `isolated-worktree` for one worker that
  mutates files during verification (revert checks, trial merges) and deletes
  it afterward; never share concurrently.
- `clean-room`: fresh context with neutral brief (applicable inputs, user goal,
  explicit user criteria only; omit parent summary, design rationale, prior
  conclusions, counts, and author checklists; use a separate checkout when
  strict blindness matters).

## Model roster

Run `bb provider models pi` (or `codex`) if a listed model ID changes.

- `adjudicator`: `vercel-ai-gateway/anthropic/claude-opus-5.5` or
  `vercel-ai-gateway/openai/gpt-6.2-astra` (`high`/`xhigh`); never weaker than
  any worker feeding it.
- `precision-reviewer`: `vercel-ai-gateway/openai/gpt-6.2-astra`
  (`high`/`xhigh`), fallback `vercel-ai-gateway/openai/gpt-6.2-sol` (`xhigh`).
- `systems-reviewer`: `vercel-ai-gateway/anthropic/claude-opus-5.5` or
  `vercel-ai-gateway/anthropic/claude-fable-5.2` (`high`/`xhigh`).
- `fast-worker`: `vercel-ai-gateway/openai/gpt-6-luna` (`medium`/`high`).
- `bulk-finder`: `vercel-ai-gateway/deepseek/deepseek-v4.1-flash-1017`
  (`high`); read-only candidate discovery only, feeding an `adjudicator` or
  `precision-reviewer`.
- `vision-reviewer`: `vercel-ai-gateway/anthropic/claude-opus-5.5` or
  `vercel-ai-gateway/openai/gpt-6.2-astra`.

## Host rules

- Require workers to put their complete report in the final message. Check
  output is non-empty and uncorrupted before treating a pass as clean; read the
  worker transcript or re-run if truncated or pointer-only.
- Wait via completion notifications or `bb thread wait`, not shell `sleep`.
- Run requested `clean-room` and `parallel-passes` scopes in named workers when
  supported; disclose sequential or single-family fallback otherwise.
- Escalate via `ownership-handoff` or ask the user if the current session is
  below `adjudicator` tier and faces a merge, approval, or publication decision
  based on stronger workers' reports.
- Do not write to GitHub, issue trackers, or other external systems without
  explicit user approval of the exact content on an always-visible surface
  (batched where supported).
