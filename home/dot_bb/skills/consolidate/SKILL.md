---
name: consolidate
description: >-
  Find overlapping, duplicative, or redundant BB threads working on the same
  concrete deliverable or problem as the current thread, group the active ones
  under one parent manager thread (reusing an existing parent or umbrella
  thread when one fits, or spawning a new manager thread otherwise), and
  recommend archiving finished or superseded threads after user confirmation.
  Use when a message contains `/consolidate` or `$consolidate`, or when asked
  to consolidate, deduplicate, or group overlapping BB threads under one
  parent thread.
---

# Consolidate overlapping threads

Consolidation targets threads that overlap, duplicate, or split the same unit
of work. Text after `/consolidate` or `$consolidate` narrows the deliverable,
project, time window, or specific threads to inspect. `bb` reads the current
thread, project, and environment from `BB_THREAD_ID`, `BB_PROJECT_ID`, and
`BB_ENVIRONMENT_ID`.

## 1. Extract identifiers and search signals

Inspect the current thread before searching:

```sh
bb thread show --self --json
```

Read `thread.id`, `thread.projectId`, `thread.title`, `thread.titleFallback`,
`thread.parentThreadId`, `thread.sectionId`, `thread.providerId`,
`executionOptions.model`, `executionOptions.reasoningLevel`, and
`environment` (`id`, `path`, `branchName`, `pullRequest`). Check whether this
thread already has children:

```sh
bb thread list --parent-thread "$BB_THREAD_ID" --json
```

Combine the current conversation (run `bb thread log --self --limit 20` if
earlier turns were compacted) with any text after `/consolidate` to collect:

- Exact shared identifiers first: Git branch names, PR numbers and URLs,
  issue or ticket IDs, shared document URLs or IDs, and Slack thread
  timestamps or links.
- Secondary phrases: specific bug symptoms, feature names, file paths, or
  symbols when no shared identifier exists yet.

## 2. Discover and qualify candidates

Search across projects unless the user narrowed the scope to one project,
because Slack-triggered or personal-project triage threads often duplicate a
repository coding thread.

1. Check Workstreams siblings when the `workstreams` plugin command is
   available (skip if the command fails):

   ```sh
   bb workstreams thread show "$BB_THREAD_ID" --json
   bb workstreams show "<workstream>" --json
   ```

2. List recent open visible threads across BB (page with `--offset` if 200 rows
   return and older open threads might match), flagging threads that share a
   non-default `environmentBranchName` or task worktree `environmentId` for
   inspection:

   ```sh
   bb thread list --json
   ```

3. Run 2 to 4 focused full-text searches starting with exact identifiers (PR
   number, branch name, document ID, ticket ID, Slack thread timestamp) before
   falling back to specific topic phrases:

   ```sh
   bb thread search "<query>" --limit 25 --json
   ```

   Each search returns both `active.results` and `archived.results` with
   `thread` metadata and message `matches`.

4. Inspect every promising candidate before proposing it so similar titles or
   passing mentions do not pull in separate work:

   ```sh
   bb thread show <id> --json
   bb thread log <id> --format minimal --limit 5
   ```

### Overlap rubric

Qualify a thread only when inspection confirms it worked on, reviewed,
triaged, or coordinated the same deliverable through at least one concrete
overlap signal:

- Shared artifact: the same non-default Git branch, PR, issue or ticket,
  shared document, or Slack thread (such as a Slack triage thread running
  alongside a coding thread for the same PR, or two coding threads targeting
  the same branch).
- Same unit of work: parallel or restarted attempts investigating the same
  bug, reviewing the same change, drafting the same proposal, or running the
  same task across split sessions.
- Superseded or redundant attempt: an earlier thread answering the same
  question, drafting the same plan, or running the same task that another
  thread took over or re-ran.

Exclude broadly related threads that lack a concrete overlap: sharing a
repository, workstream, subsystem, or theme (for example, distinct bugs,
separate features, or independent PRs in the same codebase) does not qualify.
Exclude digest, weekly update, status rollup, doc-refresh, or thread-cleanup
threads that only mention or link an artifact in passing. Also exclude hidden
threads (`visibility === "hidden"`), side-chat forks (`originKind === "fork"`
with `originPluginId === "side-chat"`), and deleted threads.

### Sort qualifying matches

Sort qualifying threads into these buckets:

- Active open threads (`archivedAt === null` with ongoing work): candidates to
  nest under the manager thread.
- End-of-life open threads (`archivedAt === null` with finished or superseded
  work): threads whose PR merged or closed, whose work another thread took
  over, whose task finished with no follow-ups, or whose one-off question is
  already resolved. Before recommending a thread for archive, verify it has no
  live activity (`thread.status` is not `starting`, `active`, or `stopping`;
  `activeBackgroundAgentCount === 0`; `queuedMessageCount === 0`). When
  `environment.managed` and `environment.isGitRepo` are both true and no other
  open thread shares `environment.id`, run both
  `bb git status <environment-id> --json` and
  `git -C <path> log --oneline @{upstream}..HEAD` (or
  `origin/<defaultBranch>..HEAD` when no upstream is set) to confirm there are
  no uncommitted edits or unpushed commits, because BB deletes a managed
  worktree's directory, uncommitted files, and untracked files five minutes
  after its last thread is archived. For non-git managed workspaces
  (`environment.isGitRepo === false`), note that the workspace is non-git and
  verify no unshared scratch files need keeping. Keep threads with live
  activity, unsaved workspace files or commits, or an unverified managed
  workspace in the active group and flag their state.
- Already archived threads (`archivedAt !== null`): leave them archived and
  cite them as references in the summary and manager briefing.

For every qualifying open match, check its `parentThreadId` and any existing
children (`bb thread list --parent-thread <id> --json`). When a match already
has a parent, inspect that parent too because it may already coordinate the
work (making it the right manager for orphaned overlapping threads) or show
that reparenting would pull the thread out of another group.

## 3. Pick a parent manager strategy

BB allows cross-project parent threads, rejects archived or deleted parents,
forbids cycles, and enforces a maximum thread hierarchy depth of 4. Choose the
lightest strategy that fits:

1. Archive redundant threads without changing parents when archiving
   superseded or finished matches leaves a single active open thread,
   summarizing their outcomes in that active thread.
2. Reuse an existing open thread as parent when it is open
   (`archivedAt === null`), visible (`visibility === "visible"`), not a
   side-chat fork, and not recommended for archiving; it already drives the
   active PR, shared document, or parent tracking tree for the overlapping
   work; and nesting the active children under it creates no cycles and keeps
   every resulting branch within BB's depth limit of 4.
3. Spawn a new manager thread only when two or more active overlapping threads
   are peer attempts or parallel tracks with no natural lead, or when making
   one narrow coding thread the parent would mix coordination context into an
   active implementation session.

If no other open overlapping threads exist, report the queries you ran, list
any overlapping archived threads as `@thread:<id>`, and ask the user whether
to search again with different identifiers or keywords. Do not spawn a manager
thread, reparent, or archive anything when nothing overlaps.

## 4. Confirm the plan with the user

Always confirm before spawning a manager thread, running `bb thread update`,
or running `bb thread archive`, because BB updates the sidebar hierarchy and
wakes the parent thread with an ownership notice when reparenting, and BB
removes archived threads from active lists.

Present the proposal in your message before asking:

- Proposed parent (when two or more active threads will be grouped):
  `@thread:<id>` with a one-line reason it fits, or a new manager thread with
  its proposed title, project, and why a new thread fits better than the
  existing candidates.
- Active open threads to nest as children: each as `@thread:<id>` with its
  title, status, branch or PR when present, current parent (flagging any
  thread that would leave an existing parent), and the concrete overlap signal
  (shared PR, branch, document, Slack thread, or duplicated task).
- Open threads recommended to archive (when found): each as `@thread:<id>`
  with its title, why it is superseded or finished, and the workspace safety
  check result (mentioning any unarchived children that would be released).
- Overlapping archived threads for reference only (when found): each as
  `@thread:<id>` with its title and a one-line note.

Ask for confirmation using the available question-card tool (`AskUserQuestion`
when available, otherwise directly in chat) and wait for the reply. Put the
recommended plan first (grouping plus any recommended archives), include
practical alternatives when relevant (such as grouping without archiving, or
the alternate parent choice), and rely on freeform input for per-thread
changes. Apply the user's exact choices; if the user declines or dismisses the
prompt, make no changes.

## 5. Apply the confirmed plan

### Spawn a new manager thread (when chosen)

Match this thread's provider, model, and reasoning level from
`bb thread show --self --json` (omit `--model` or `--reasoning-level` when
null). Omit `--permission-mode` so BB chooses a valid mode for the provider.
Omit `--environment` so BB uses the project's default environment, avoiding a
link to a short-lived feature worktree. Omit `--parent-self` and
`--parent-thread` so the manager is a visible top-level thread.

Write the briefing to a file or pipe it via `--prompt-file -` with a quoted
heredoc so backticks and `$` pass literally:

```sh
bb thread spawn --project "$BB_PROJECT_ID" \
  --title "<manager title>" \
  --provider "<providerId>" \
  --model "<model>" \
  --reasoning-level "<reasoningLevel>" \
  --prompt-file - --json <<'EOF'
You are the consolidation manager thread for <deliverable or topic>.

Do not start implementation work yet. Summarize the current state across these
overlapping threads, flag duplicated effort, conflicting changes, or open
blockers, and wait for direction.

Open child threads grouped under this thread:
- @thread:<id>: <title> (<status>, <project/branch/PR>). <brief state and overlap>

Overlapping threads archived during consolidation or earlier (kept archived):
- @thread:<id>: <title>. <brief outcome or reference note>
EOF
```

Use the chosen project if the user selected a different project than
`$BB_PROJECT_ID`. Record the created thread's `id` as `<manager-id>`.

### Reparent confirmed active children

Do not reparent threads the user chose to archive. Run `bb thread update` for
every confirmed active child thread in one consecutive loop so BB's 2-second
coalescing window merges the ownership notifications into a single notice on
`<manager-id>`:

```sh
for id in <child-id-1> <child-id-2>; do
  bb thread update "$id" --parent-thread "<manager-id>" --json
done
```

Include `$BB_THREAD_ID` in the loop when `<manager-id>` is another thread and
the user is not archiving this thread. Exclude `<manager-id>` itself because BB
rejects self-parenting. Keep each child's existing `parentNotifications`
setting unless the user asked to change it. If an existing manager thread was
nested under an unrelated parent and the user approved promoting it to
top-level, run `bb thread update "<manager-id>" --clear-parent-thread --json`
first.

### Archive confirmed end-of-life threads

Archive each thread the user confirmed for archiving:

```sh
bb thread archive <id> --json
```

Verify each archived thread's returned `archivedAt` timestamp. If the user
also confirmed archiving `$BB_THREAD_ID` itself, run
`bb thread archive --self --json` last after finishing the manager spawn,
reparenting, and verification. Complete any confirmation BB presents; if the
user cancels one, leave that thread open.

### Verify and report

When consolidation groups active threads under a manager, verify its children:

```sh
bb thread list --parent-thread "<manager-id>" --json
```

Leave the user's focused thread active by linking `@thread:<manager-id>` in
your reply; run `bb thread open <manager-id>` only if the user asks to switch
to it, because `bb thread open` changes the focused pane in BB. Report the
manager thread, each reparented child thread, each archived thread, any failed
updates, and any earlier archived threads cited for reference.
