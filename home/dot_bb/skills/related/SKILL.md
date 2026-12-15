---
name: related
description: >-
  Search for and list active and recently archived BB threads related to the
  current thread or a specified topic, showing how each thread connects and its
  current state or outcome without modifying any threads. Use when a message
  contains `/related` or `$related`, or when asked to find or list related BB
  threads.
---

# Find related threads

Search BB for active and recently archived threads related to the current thread
or to the topic, project, time window, or identifier given after `/related` or
`$related`. Keep this workflow read-only: list the matches and leave all
threads unchanged. `bb` reads the current thread, project, and environment from
`BB_THREAD_ID`, `BB_PROJECT_ID`, and `BB_ENVIRONMENT_ID`.

## 1. Gather context and search signals

Inspect the current thread first:

```sh
bb thread show --self --json
```

Read `thread.id`, `thread.projectId`, `thread.title`, `thread.titleFallback`,
`thread.parentThreadId`, `thread.sectionId`, and `environment` (`path`,
`branchName`, `pullRequest`). Check immediate hierarchy neighbors because
parents, children, and siblings often hold related context:

```sh
bb thread list --parent-thread "$BB_THREAD_ID" --json
```

When `thread.parentThreadId` is set, inspect that parent and its children too:

```sh
bb thread show "<parent-id>" --json
bb thread list --parent-thread "<parent-id>" --json
```

Combine the current conversation (run `bb thread log --self --limit 20` if
earlier turns were compacted) with any text after `/related` or `$related` to
collect search signals:

- Exact identifiers: PR numbers and URLs, Git branch names, issue or ticket
  IDs, shared document URLs or IDs, and Slack thread links or timestamps.
- Specific topic phrases: feature or subsystem names, bug symptoms, file paths,
  symbols, or terms supplied by the user.

Respect scope overrides in the user's message: limit to active threads only,
archived threads only, a single project, or a custom time window when requested.
Otherwise search across all projects and treat threads archived within the last
30 days as recently archived. Keep an older archived thread only when it shares
an exact identifier (the same PR, ticket, branch, document, or Slack thread) or
directly produced a decision the current thread builds on, and state its
archived date.

## 2. Search active and recently archived threads

1. Check Workstreams siblings when the `workstreams` CLI command is available
   (skip if the command fails):

   ```sh
   bb workstreams thread show "$BB_THREAD_ID" --json
   bb workstreams show "<workstream>" --json
   ```

2. List open visible threads and recently archived visible threads across BB
   (pass `--project <id>` only if the user narrowed to one project; page with
   `--offset` when 200 rows return and relevant threads may sit earlier):

   ```sh
   bb thread list --json
   bb thread list --archived --limit 200 --json
   ```

3. Run 2 to 5 focused full-text searches, starting with exact identifiers and
   following with specific topic phrases:

   ```sh
   bb thread search "<query>" --limit 25 --json
   ```

   Each search returns both `active.results` and `archived.results` with
   `thread` metadata and message `matches`.

Skip the current thread (`$BB_THREAD_ID`), hidden threads
(`visibility === "hidden"`), side-chat forks (`originKind === "fork"` with
`originPluginId === "side-chat"`), and deleted threads (`deletedAt !== null`).

## 3. Verify candidates

Inspect promising candidates before listing them so generic titles do not pull
in unrelated work:

```sh
bb thread show <id> --json
bb thread log <id> --limit 5
```

Keep a thread when inspection confirms a real connection:

- Direct overlap: shares a PR, branch, issue or ticket, document, or Slack
  thread, or works on the same deliverable or bug.
- Adjacent context: investigates a connected problem, implements a companion or
  dependent change, records an earlier design decision, or continues a prior
  phase of the same feature or subsystem.

Exclude threads that share only a repository, broad workstream, or generic
wording with no substantive connection to the topic.

## 4. Report matches

Do not spawn, reparent, message, archive, or switch focus to any thread
(`bb thread open` changes the active pane in BB).

Group matches by active and recently archived status (omitting a group if the
user asked only for the other), ordered by strongest connection first and then
most recent activity or archive time:

- **Active threads** (`archivedAt === null`)
- **Recently archived threads** (`archivedAt !== null`)

For each thread, include:

- `@thread:<id>` and its title
- Status (for active threads) or archived date (for archived threads), plus
  project and branch or PR link when present
- Hierarchy relationship if it is this thread's parent, child, or sibling
- One concise sentence explaining how it connects and its current state or
  outcome

If no related threads match, state the queries and archived window you checked
and ask whether to broaden the search terms or time range.
