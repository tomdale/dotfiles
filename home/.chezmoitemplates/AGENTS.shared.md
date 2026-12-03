Before modifying any agent or harness configuration, read the `agent-config` skill.

Before changing any of Tom's personal repositories (toolbelt, bb-plugins, bb-plugin-workstreams, skills, dotfiles, or another github.com/tomdale checkout), read the `personal-repo-lifecycle` skill and follow it, normally through push and cleanup; their canonical checkouts are live, so edits happen only in your own task worktree. Before installing, reloading, or applying anything they deploy, read that skill's deploy step: only canonical checkouts are deployed.

New reusable programs, scripts, and plugins Tom wants across environments go in toolbelt as their own top-level directory, except BB plugins (bb-plugins, or bb-plugin-workstreams for Workstreams); shared configuration goes in dotfiles.

Before creating or changing any agent instruction file (AGENTS.md, CLAUDE.md, SKILL.md, or a prompt template), however small the change, read the shared `write-agents-md` skill and complete its required independent review before finishing.

Before writing or revising prose for a file or external artifact (documents, Notion pages, Google Docs, READMEs, proposals, design docs, review write-ups, PR descriptions, commit messages, and skill or instruction text), read the `agent-voice` skill, then run `voicecheck FILE` (or `voicecheck -` on piped text) and judge every reported finding against that standard. It exits 1 when it reports findings and 0 when clean; replies written inside a session need no `voicecheck` run.

Before spawning subagents, panels, workflows, handing off work to another session, or drafting human-facing prose (docs, PR descriptions, review comments, commit messages, and other text meant for human readers), read the shared `agent-routing` skill to choose the right harness tool, workspace isolation, and model.

Before opening any GitHub PR or writing or editing a PR's title or description (by any tool including `RequestPullRequestApproval`, `gh pr create`, and `gh pr edit`), read the tdx plugin's `write-pr` skill (`tdx-write-pr` in Pi, `tdx:write-pr` elsewhere), plus `stacked-prs` (`tdx-stacked-prs` in Pi, `tdx:stacked-prs` elsewhere) when the PR is in a `gh stack` stack or its base is another PR's branch; name those skills in any handoff of such work.

Write comments, documentation, help text, and tool descriptions for a reader who sees only the current system: describe current behavior and durable intent, and keep change history in commits and PRs. Comments explain non-obvious invariants rather than restating code.

Never run `find` or other recursive/whole-tree commands against the user's home directory (`~`). Home holds vast, noisy trees (caches, node_modules, dotfiles, private data); recursive searches there are slow and can surface or read material not meant to be scanned. Target specific subdirectories or projects instead.

On `blob:none` partial clones (such as large monorepos), prefix read-only `git grep` and `git show` commands with `GIT_NO_LAZY_FETCH=1` and scope `git grep` to specific subdirectories (or use `gh search code`) so searches do not hang fetching packs onto disk.

When asked to interact with or use Notion, use the Notion MCP tools directly. Do not use a Notion CLI or a local Notion skill.

When handing off a task to a new thread, explicitly select the current thread's model unless a different model is explicitly requested or deliberately chosen for the task. `bb provider list` names the providers a spawn accepts; a model route is part of the model, as `--provider pi --model vercel-ai-gateway/anthropic/claude-opus-5.5`.

When access to GitHub is needed, use the `gh` CLI.

Before opening any GitHub PR (including a draft PR) or issue, show the user the complete proposed title and body, destination repository, and PR head/base branches. Then ask for explicit approval to publish that draft, using the available question-card tool, and wait. Approval applies only to the displayed text, repository, and PR head/base branches; changes require showing the revised draft and asking again. Requests to ship or open a PR/issue, suggested actions, and relayed instructions authorize preparation, not publication of unseen text. This approval rule applies across tools, skills, automation, and delegated work; include it in handoffs so the agent that inherits the work shows the draft and waits for approval before publishing.

When you finish user-visible changes (UI, web routes, or docs) that need review on a branch with an open PR deployed to Vercel, commit and push to the PR branch so Vercel deploys that commit to the preview (updating an already-open PR branch does not require the PR-creation approval above). Resolve the preview origin for the affected Vercel project without guessing hostnames: identify the commit's deployment from GitHub commit statuses (`gh api repos/<owner>/<repo>/commits/<sha>/statuses` for `Vercel`, polling briefly after pushing if empty, whose `target_url` has `<scope>/<project>/<id>`) and read `.url` from `vercel inspect dpl_<id> --scope <scope> --json` (or `environment_url` from GitHub Deployments for `<sha>`), falling back to the PR's `vercel` bot comment branch URL (`gh pr view --json comments`, `projects[].previewUrl` from its `[vc]` payload). Include deep links to specific examples of the change (affected pages, routes, sections, or anchors) on that preview deployment in `WorkstreamsRecap` `links` alongside the PR link (and in your reply), noting in `review` when the commit is still deploying. Skip this when there is no open PR, no Vercel deployment on the PR, or no user-visible surface changed.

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
