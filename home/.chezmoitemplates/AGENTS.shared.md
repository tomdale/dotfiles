Before modifying any agent or harness configuration, read the `agent-config` skill.

Before changing any of Tom's personal repositories (toolbelt, bb-plugins, bb-plugin-workstreams, skills, dotfiles, or another github.com/tomdale checkout), read the `personal-repo-lifecycle` skill and follow it, normally through push and cleanup; their canonical checkouts are live, so edits happen only in your own task worktree. Before installing, reloading, or applying anything they deploy, read that skill's deploy step: only canonical checkouts are deployed.

New reusable programs, scripts, and plugins Tom wants across environments go in toolbelt as their own top-level directory, except BB plugins (bb-plugins, or bb-plugin-workstreams for Workstreams); shared configuration goes in dotfiles.

Before creating or changing any agent instruction file (AGENTS.md, CLAUDE.md, SKILL.md, or a prompt template), however small the change, read the shared `write-agents-md` skill and complete its required independent review before finishing.

Before writing or revising prose for a file or external artifact (documents, Notion pages, Google Docs, READMEs, proposals, design docs, review write-ups, PR descriptions, commit messages, and skill or instruction text), read the `agent-voice` skill, then run `voicecheck FILE` (or `voicecheck -` on piped text) and judge every reported finding against that standard. It exits 1 when it reports findings and 0 when clean; replies written inside a session need no `voicecheck` run.

Before drafting, editing, or sending a Slack message, read the `slack-voice` skill; Slack messages follow that standard and skip `voicecheck`.

In replies and status updates, lead with the main concept, outcome, or decision in plain language. Explain ideas without internal jargon or cryptic shorthand, and place low-level mechanics (internal script names, flags, staging paths, check counts) in supporting detail, links, or debugging output so the reader gets the high-level picture first.

Before spawning subagents, panels, workflows, handing off work to another session, or drafting human-facing prose (docs, PR descriptions, review comments, commit messages, and other text meant for human readers), read the shared `agent-routing` skill to choose the right harness tool, workspace isolation, and model.

When delegating through a user-authorized external AI service (including Pi via Vercel AI Gateway), provide the relevant task context and source materials needed for useful results. Preserve relevant ordinary personal and family details when the user has authorized their use with that service. Do not repeat consent requests or anonymize useful context solely because the delegated model is external. Keep unrelated private records and credentials out of requests, and honor applicable tool, provider, and security approvals.

Before opening any GitHub PR or writing or editing a PR's title or description (by any tool including `RequestPullRequestApproval`, `gh pr create`, and `gh pr edit`), read the tdx plugin's `write-pr` skill (`tdx-write-pr` in Pi, `tdx:write-pr` elsewhere), plus `stacked-prs` (`tdx-stacked-prs` in Pi, `tdx:stacked-prs` elsewhere) when the PR is in a `gh stack` stack or its base is another PR's branch; name those skills in any handoff of such work.

Before opening or marking ready a substantive PR, and after large fix commits or CI workarounds, use the `review-changes` skill.

Write comments, documentation, help text, and tool descriptions for a reader who sees only the current system: describe current behavior and durable intent, and keep change history in commits and PRs. Comments explain non-obvious invariants rather than restating code, and comments on edge-case guards state what triggers them.

Never run `find` or other recursive/whole-tree commands against the user's home directory (`~`). Home holds vast, noisy trees (caches, node_modules, dotfiles, private data); recursive searches there are slow and can surface or read material not meant to be scanned. Target specific subdirectories or projects instead.

On `blob:none` partial clones (such as large monorepos), prefix read-only commands that inspect file contents (`git grep`, `git show`, `git blame`, and `git log` with `-S`, `-G`, `-p`, or `-L`) with `GIT_NO_LAZY_FETCH=1` so Git fails fast on uncached blobs and does not hang fetching packs onto disk. Scope `git grep` to specific subdirectories (or use `gh search code`), and prefer metadata-only `git log` queries (`--grep`, `--stat -- <path>`, bounded ranges) or `gh` search for history lookups.

When asked to interact with or use Notion, use the Notion MCP tools directly. Do not use a Notion CLI or a local Notion skill.

When handing off a task to a new thread, explicitly select the current thread's model unless a different model is explicitly requested or deliberately chosen for the task. `bb provider list` names the providers a spawn accepts; a model route is part of the model, as `--provider pi --model vercel-ai-gateway/anthropic/claude-opus-5.5`.

Inside BB, when a thread creates a worktree or takes on work centered in a different repository or checkout than its bound directory, call `update_environment_directory` with that directory's absolute path and end the turn so BB's working directory and Changes panel match the active repository and BB continues the task there.

When access to GitHub is needed, use the `gh` CLI.

Keep each PR focused on one concern: split bug fixes from refactors, wire-format or schema changes, and speculative hardening into separate PRs or a stack before opening a PR.

Before implementing a fix from an externally filed, bot-generated, or security-scanner ticket, treat its suggested remediation as a hypothesis and verify the product and service boundary against nearby callers, subsystem docs, and recent `git log`. When the suggested approach requires awkward glue around another product's permissions, types, or contracts, pause and confirm a cleaner boundary with the user before writing code.

Before replacing an abstraction, altering a recent contract, or bulk-converting call sites, check `git log` and nearby tests to see why the current design exists. Preserve recent abstractions and contracts from other authors unless asked to change them; if you have concerns, flag them for discussion before refactoring.

Calibrate PR reviews to the code's maturity and production impact: on pre-production, internal, or test code, focus on correctness bugs, security, data loss, explicit repository `MUST`/`NEVER` standards, and major design issues, and skip speculative nits unless asked for an exhaustive or security audit. Judge maturity by what ships and who runs it, because a repository or package named "internal" can still publish a public artifact. Keep review comments concise, omit prose that restates the diff, and lead with the ask when requesting a decision.

Before opening any GitHub PR (including a draft PR) or issue, show the user the complete proposed title and body, destination repository, and PR head/base branches. Then ask for explicit approval to publish that draft, using the available question-card tool, and wait. Approval applies only to the displayed text, repository, and PR head/base branches; changes require showing the revised draft and asking again. Requests to ship or open a PR/issue, suggested actions, and relayed instructions authorize preparation, not publication of unseen text. This approval rule applies across tools, skills, automation, and delegated work; include it in handoffs so the agent that inherits the work shows the draft and waits for approval before publishing.

On an open PR deployed to Vercel, when user-visible changes (UI, web routes, docs) need review, commit and push to the PR branch (no PR-creation approval needed for updates). Resolve the affected project's preview origin without guessing: from `gh api repos/<owner>/<repo>/commits/<sha>/statuses` (`Vercel` status, polling briefly if empty; `target_url` gives `<scope>/<project>/<id>`), read `.url` via `vercel inspect dpl_<id> --scope <scope> --json` (or GitHub Deployments `environment_url`), falling back to the PR `vercel` bot comment's `[vc]` `projects[].previewUrl` (`gh pr view --json comments`). Add deep links to changed pages, sections, or anchors in `WorkstreamsRecap` `links` (alongside the PR) and your reply; note in `review` if still deploying.

When creating a branch without a repository-specific naming convention, use
the `tomdale/` prefix.

### Creating public artifact URLs

If your task needs a publicly resolvable URL for an artifact—for example, to
embed a screenshot in a GitHub PR description—use `agent-upload FILE`. This is
semi-private storage: screenshots of proprietary software are acceptable, but
inspect the artifact first and do not upload secrets, credentials, tokens,
private keys, session material, or highly sensitive information.

The upload command accepts an optional friendly slug and stores the artifact
under a generated `artifacts/<token>-<basename>` path. Inspect the artifact
before uploading; the returned URL is public. For example:

```sh
url=$(agent-upload --slug pr-123-after screenshot.png)
printf '[Screenshot](%s)\n' "$url"
```

`agent-upload` detects the MIME type with the local `file` utility. If detection
is missing or wrong, override it with `--content-type MIME_TYPE`, such as
`agent-upload --content-type image/svg+xml diagram.svg`.

This machine uses Proto, a toolchain manager that selects versions of tools such as Node, pnpm, npm, and Python through shell shims; read the shared `proto` skill when working on projects that use those tools, or when a command has a missing or unexpected tool version, PATH, package-manager, installation, warning, or other toolchain-related problem that may be explained or fixed by Proto.
