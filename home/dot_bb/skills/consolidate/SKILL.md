---
name: consolidate
description: >-
  Find BB threads related to the current thread's topic, group active ones
  under one parent manager thread (an existing thread when a good candidate
  exists, or a new manager thread otherwise), and recommend archiving finished
  or superseded threads after user confirmation. Use when a message contains
  `/consolidate` or `$consolidate`, or when asked to consolidate, round up, or
  group related BB threads under one parent thread.
---

# Consolidate related threads

Text after `/consolidate` or `$consolidate` narrows the topic, project, time
window, or specific threads to search for. `bb` reads the current thread,
project, and environment from `BB_THREAD_ID`, `BB_PROJECT_ID`, and
`BB_ENVIRONMENT_ID`.

## 1. Extract search signals from this thread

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
earlier turns were compacted) with any text after `/consolidate` to list
concrete search signals: topic terms, feature or system names, file paths,
symbols, branch names, PR numbers, issue IDs, and repository names.

## 2. Discover candidate threads

Search across projects unless the user narrowed the scope to one project.

1. Check Workstreams siblings when the `workstreams` plugin command is
   available (skip if the command fails):

   ```sh
   bb workstreams thread show "$BB_THREAD_ID" --json
   bb workstreams show "<workstream>" --json
   ```

2. List recent open visible threads across BB (page with `--offset` if 200 rows
   return and older open threads might match):

   ```sh
   bb thread list --json
   ```

3. Run 2 to 4 focused full-text searches covering the topic phrase, key
   symbols or files, and any PR, branch, or issue identifiers:

   ```sh
   bb thread search "<query>" --limit 25 --json
   ```

   Each search returns both `active.results` and `archived.results` with
   `thread` metadata and message `matches`.

4. Inspect every promising or ambiguous candidate before proposing it so vague
   titles do not pull in unrelated threads:

   ```sh
   bb thread show <id> --json
   bb thread log <id> --limit 5
   ```

Exclude hidden threads (`visibility === "hidden"`), side-chat forks
(`originKind === "fork"` with `originPluginId === "side-chat"`), deleted
threads, and threads that only share a generic word or repository.

Sort matching threads into these buckets:

- Active open threads (`archivedAt === null` with ongoing work): candidates to
  nest under the manager thread.
- End-of-life open threads (`archivedAt === null` with finished work): threads
  whose PR merged or closed, whose task finished with no follow-ups, that
  another thread superseded, or that answered a one-off question whose result
  is already captured. Before recommending a thread for archive, verify it has
  no live activity (`thread.status` is not `starting`, `active`, or `stopping`;
  `activeBackgroundAgentCount === 0`; `queuedMessageCount === 0`) and, when
  `environment.managed` is true, run `bb git status <environment-id>` to check
  for uncommitted edits or unpushed commits because BB deletes a managed
  worktree's directory, uncommitted files, and untracked files five minutes
  after its last thread is archived. Keep threads with live activity, unsaved
  managed-worktree edits, or an unverified workspace in the active group and
  flag their state.
- Already archived threads (`archivedAt !== null`): leave them archived and
  cite them as references in the summary and manager briefing.

For every open match, check its `parentThreadId` and any existing children
(`bb thread list --parent-thread <id> --json`). If a match already has a
parent, inspect that parent too because it may already coordinate the topic or
show that reparenting would pull the thread out of another group.

## 3. Pick a parent manager strategy

BB allows cross-project parent threads, rejects archived or deleted parents,
forbids cycles, and enforces a maximum thread hierarchy depth of 4.

Recommend an **existing open thread** as the parent when all of these hold:

- It is open (`archivedAt === null`), visible (`visibility === "visible"`), not
  a side-chat fork, and not recommended for archiving.
- Its scope already covers the broader topic, plan, or coordination work (for
  example, it already has related children, or it tracks the initiative while
  the other matches are narrower subtasks, investigations, or PRs).
- Nesting the active children under it creates no cycles and keeps every
  resulting branch within BB's depth limit of 4.

Recommend spawning a **new manager thread** when two or more active open
threads are peer subtasks, separate PRs, or parallel investigations with no
umbrella thread, or when making one narrow implementation thread the parent
would mix coordination context into an active coding session.

Skip spawning a manager thread when archiving finished matches leaves only one
active open thread; propose archiving the finished threads and summarizing
their outcomes in that active thread.

If no other open related threads exist, report the queries you ran, list any
related archived threads as `@thread:<id>`, and ask the user whether to search
again with different keywords or a wider scope. Do not spawn a manager thread,
reparent, or archive anything when there is nothing to consolidate.

## 4. Confirm the plan with the user

Always confirm before spawning a manager thread, running `bb thread update`,
or running `bb thread archive`, because reparenting changes the sidebar
hierarchy and wakes the parent thread with BB's ownership notice, and
archiving removes a thread from active lists and can trigger managed-worktree
cleanup.

Present the proposal in your message before asking:

- Proposed parent (when two or more active threads will be grouped):
  `@thread:<id>` with a one-line reason it fits, or a new manager thread with
  its proposed title, project, and why a new thread fits better than the
  existing candidates.
- Active open threads to nest as children: each as `@thread:<id>` with its
  title, status, branch or PR when present, current parent (flagging any
  thread that would leave an existing parent), and a one-line match reason.
- Open threads recommended to archive (when found): each as `@thread:<id>`
  with its title, why it looks finished or superseded, and workspace safety
  check result (mentioning any unarchived children that would be released).
- Related archived threads for reference only (when found): each as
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
You are the consolidation manager thread for <topic>.

Do not start implementation work yet. Summarize the current state across these
related threads, note any overlaps or open blockers, and wait for direction.

Open child threads grouped under this thread:
- @thread:<id>: <title> (<status>, <project/branch/PR>). <brief state>

Related threads archived during consolidation or earlier (kept archived):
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
bb thread archive <id>
```

If the user also confirmed archiving `$BB_THREAD_ID` itself, run
`bb thread archive --self` last after finishing the manager spawn,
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
