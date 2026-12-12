---
name: agent-routing
description: >
  Choose the delegation tool, workspace isolation, and model on this machine
  before spawning subagents, panels, or workflows, handing off work to another
  session, or drafting human-facing prose (docs, PR descriptions, review
  comments, commit messages).
---

# Agent routing

## Choosing a delegation tool

- **One worker (bounded subtask or single independent check):** Pi/BB
  `subagent_create` (`pi -p --no-session` if host slots are saturated), setting
  `provider`, `model`, `reasoningLevel`, `directory`, or `worktree: true` (with
  optional `baseBranch`) when needed; Claude Code `Agent`; Codex `spawn_agent`
  or `codex exec`.
- **2–16 parallel passes or cross-model panel (disjoint scopes or 2+ distinct
  model families on the same target):** Pi/BB `subagent_batch` with per-task
  `provider`, `model`, `reasoningLevel`, `directory`, or `worktree: true`.
  `subagent_batch` queues runs above the active worker cap automatically and
  delivers one combined report once every member settles, so end the turn to
  await the batch report. On Claude Code, run parallel `Agent`; on Codex, run
  parallel `spawn_agent`; on single-family harnesses, invoke a secondary CLI
  (`codex`, `pi -p`) if installed or disclose a single-family panel.
- **More than 16 targets or staged finder-to-adjudicator sweep:** Pi/BB
  `bb_workflow_run` (split runs if approaching per-run call caps); elsewhere
  run bounded waves of 3–4 writing structured JSON to scratch, then run a
  strong adjudicator pass over the results.
- **Session handoff (ongoing branch, PR, or authority escalation):** Pi/BB
  `bb-plugin-handoff` or `bb thread spawn` with explicit `--provider`,
  `--model`, `--reasoning-level`, and a dedicated worktree; pass decisions with
  rationale, user corrections, pinned SHAs, and scope boundaries.

Across multiple rounds, keep one decision ledger under the adjudicator.

## Workspace and context isolation

- **Live working tree:** worker reads and edits the active checkout (for
  example, Git commits); never run concurrent mutating workers on the same
  files.
- **Read-only inspection:** static inspection only; no edits, builds, or test
  runs.
- **Dedicated review worktree (trusted PRs):** Workforest review checkouts
  under `~/Code/Reviews/<repo>/pr-<number>` (created by `wf review`) isolate
  same-repository internal or collaborator PRs. Check `wf status` or
  `wf status --watch` (and `wf init logs`) when `node_modules` is absent
  because background dependency installation may still be running, and overlap
  read-only static passes while setup finishes. After parallel readers finish,
  run tests, typechecks, revert checks, reproductions, and trial fixes
  sequentially in that review worktree and restore it clean (`git checkout --
  .` and remove untracked scratch files and temp directories) afterward. Never
  run a mutating worker concurrently with readers or other writers in the same
  worktree.
- **Isolated sandbox (untrusted PRs):** for external forks or unknown
  contributors, never execute PR or dependency code (tests, setup scripts,
  `node -e`, `tsx`, `python`, or unpacked npm tarballs) directly on the host.
  Run execution inside a credential-free container (OrbStack `docker`) or
  Vercel Sandbox (`vercel-sandboxes` / `tdx-vercel-sandbox-work`) without host
  credentials, shared services, or unrestricted network; if unavailable, review
  statically and disclose the blocked execution.
- **Disposable worktree:** leave the live tree, shared branches, and external
  systems untouched; run checks, builds, or browsers in a detached worktree
  (`git worktree add --detach`, applying uncommitted diffs and untracked files
  when needed) and remove it afterward. On Pi/BB, pass `directory` on
  `subagent_create` or `subagent_batch` to start workers directly in a prepared
  checkout or review worktree, or pass `worktree: true` (with optional
  `baseBranch`) for a BB-managed worktree cut from a committed Git branch
  (excluding uncommitted edits; remove early with
  `subagent_kill({ id, removeWorktree: true })`). Under Claude Code sandbox,
  keep scratch files in `./.agent/` or `/tmp/claude/`.
- **Dedicated disposable worktree (mutating checks):** a disposable worktree
  reserved for one worker that mutates files during verification (such as
  revert checks or trial merges), deleted afterward and never shared
  concurrently.
- **Fresh context (neutral brief):** start with no inherited conversation and
  supply only applicable inputs, the user's goal, and explicit user acceptance
  criteria. Omit the parent's summary, design rationale, prior conclusions,
  reported counts, and author-written checklists. Use a separate checkout when
  strict blindness matters.

## Model roster

On Pi/BB, `subagent_create` and `subagent_batch` accept full gateway IDs
(`vercel-ai-gateway/openai/gpt-6.2-astra`) or unambiguous model slugs
(`gpt-6.2-astra`), and accept `provider` (`codex`, `pi`, `fx`) to target another
enabled provider without raising permissions; for `bb thread spawn` or Pi CLI
flags, prefix Pi model IDs with `vercel-ai-gateway/`. Run
`bb provider models pi` (or `codex`) if a listed model ID changes. When a
category lists multiple peers and a task runs more than one pass in that
category, assign distinct models from the pool without repeating the first
model.

- **Adjudication (synthesis, severity calibration, merge/approval/publish
  judgment):** `anthropic/claude-opus-5.5` (`high`/`xhigh`) or
  `openai/gpt-6.2-astra` (`xhigh`); match or exceed the tier of every worker
  feeding it. Probe disputed top-severity claims against source, base commits,
  or installed dependencies, and list declined recommendations explicitly.
- **Correctness, contracts, concurrency, and repros:** pair
  `openai/gpt-6.2-astra` (`xhigh`) for contracts, caches, concurrency, and
  reproductions with `anthropic/claude-fable-5.2` (`high`) for runtime identity,
  dependency semantics, and caller proofs; use `openai/gpt-6.2-sol` (`xhigh`) as
  an additional peer or fallback.
- **Adversarial verification and falsification:** pick a different model family
  from the finder under test, using `openai/gpt-6.2-sol` (`xhigh`) or
  `openai/gpt-6.2-astra` (`xhigh`) against Anthropic finders and
  `anthropic/claude-fable-5.2` (`high`) against OpenAI finders. Ask verifiers to
  refute claims and run probes, tests, or trial fixes in the dedicated review
  worktree (on trusted PRs), a disposable worktree, or an isolated sandbox
  whenever available.
- **Design coherence, boundaries, architecture, UX/policy semantics, and blind
  rebuilds:** `anthropic/claude-opus-5.5` (`high`/`xhigh`), with
  `anthropic/claude-fable-5.2` (`high`) for deep boundary checks.
- **Visual checks (screenshots, layout hierarchy, typography, motion contact
  sheets):** `anthropic/claude-opus-5.5` (`high`); inspect real rendered content
  alongside fixtures, and route taste or product choices to the user separately
  from measurable defects.
- **Live UAT and interactive product flows:** `openai/gpt-6.1-terra` (`high`)
  and `anthropic/claude-sonnet-5.5` (`high`).
- **Human-facing prose (docs, READMEs, PR descriptions, review comments, commit
  messages, and other text meant for human readers, excluding agent instruction
  files):** `google/gemini-4-neon` (`high`). Write directly when the current
  session already runs `google/gemini-4-neon`; delegate to it when the current
  session runs another model.
- **Fast bounded execution and narrow checks (staging/commit execution,
  instructions, rubric linting):** `openai/gpt-6-luna` (`medium`/`high`).
- **High-volume read-only candidate discovery (batch pipelines):**
  `deepseek/deepseek-v4.1-flash-1017` (`high`); candidate generation only,
  feeding a strong adjudicator or correctness reviewer, never direct edits,
  merges, or publication.

## Host rules

- Check worker completions for empty, pointer-only, truncated, or header
  `Warning:` replies before treating a pass as clean; read up to 32,000
  characters with `subagent_status({ id })`, inspect the worker transcript, or
  continue with `subagent_resume` (or rerun on non-BB harnesses) when output is
  incomplete. On non-BB harnesses, require workers to put their complete report
  in the final message.
- Wait via completion notifications (ending the turn after launching a
  `subagent_batch` or worker) or `bb thread wait`, not shell `sleep`.
- Keep requested fresh-context and parallel passes in named workers when the
  harness supports workers; if workers, workflow runners, or multiple model
  families are unavailable, run sequentially in the current session (or
  single-family), preserve workspace-isolation rules, and disclose the
  fallback.
- Compute batch counts, coverage totals, and dropped-item lists in workflow or
  shell code, and pass refute verdicts and dissent reasons to the adjudicator;
  treat a 100% verifier confirmation rate as a warning to inspect.
- If the current session runs on a model below adjudication tier and faces a
  merge, approval, or publication decision informed by worker reports, escalate
  via a session handoff or ask the user instead of finalizing directly.
- Do not write to GitHub, issue trackers, or other external systems without
  showing the user the exact content and getting explicit approval first
  (batching related items into one approval where supported).
