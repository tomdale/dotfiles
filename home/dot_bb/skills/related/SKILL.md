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

Batch independent read-only commands in parallel (using `codemode` when
available, or parallel shell calls) so discovery finishes in one pass and
candidate verification finishes in one pass.

## 1. Extract search signals and scope

Combine the current conversation (run `bb thread log --self --limit 20` if
earlier turns were compacted) with any text after `/related` or `$related` to
collect search signals:

- Exact identifiers: referenced thread IDs (`@thread:<id>` from feedback source
  context, handoffs, or earlier messages), PR numbers and URLs, Git branch
  names, issue or ticket IDs, shared document URLs or IDs, and Slack thread
  links or timestamps.
- Specific topic phrases: feature or subsystem names, bug symptoms, file paths,
  symbols, or terms supplied by the user.

Respect scope overrides in the user's message: limit to active threads only,
archived threads only, a single project, or a custom time window when requested.
Otherwise search across all projects and treat threads archived within the last
30 days as recently archived. Keep an older archived thread only when it shares
an exact identifier (the same PR, ticket, branch, document, Slack thread, or
source thread) or directly produced a decision the current thread builds on, and
state its archived date.

## 2. Discover candidates in one batch

Run the initial discovery commands in parallel:

```sh
bb thread show --self --json
bb thread list --parent-thread "$BB_THREAD_ID" --json
bb project list --include-personal --json
bb thread list --json
bb thread list --archived --limit 200 --json
bb thread search "<query>" --limit 25 --json
```

- Run 2 to 5 focused `bb thread search` queries, starting with exact identifiers
  and following with specific topic phrases. Each search returns
  `active.results` and `archived.results`, each with `thread` metadata and
  message `matches`.
- Pass `--project <id>` to `bb thread list` only if the user narrowed to one
  project. Page with `--offset` when 200 rows return and relevant threads may
  sit earlier.
- Inside the same `codemode` pass once `bb thread show --self --json` resolves
  (or right after if running plain shell commands):
  - Read `thread.title`, `thread.titleFallback`, `thread.projectId`,
    `environment.branchName`, and `environment.pullRequest.pullRequest` to fill
    in missing search queries (such as the branch name or PR number) and to
    spot same-project candidates in `bb thread list`.
  - When `thread.parentThreadId` is set, run `bb thread show "<parent-id>" --json`
    and `bb thread list --parent-thread "<parent-id>" --json` to include the
    parent and siblings.
  - When `thread.sectionId` is set and the `workstreams` CLI command is
    available, run `bb workstreams show "<section-id>" --json` (skip if the
    command fails). `rows[].analysis` returns `goal`, `digest`, `recap`, and
    `state` for every open thread in that workstream.

### BB JSON field shapes

- `createdAt`, `updatedAt`, and `archivedAt` are numeric Unix epoch milliseconds
  (not ISO strings). Compare `archivedAt` directly against
  `Date.now() - 30 * 86400 * 1000` and format dates with
  `new Date(ms).toISOString().slice(0, 10)`.
- `bb thread list` and `bb thread search` rows include `id`, `title`,
  `projectId`, `status`, `parentThreadId`, `archivedAt`, and `updatedAt`.
- In `bb thread show <id> --json`, branch and pull request metadata live at
  `environment.branchName` and `environment.pullRequest.pullRequest` (`url`,
  `number`, `state`), which is `null` when `environment.pullRequest.status` is
  `"none"`.

Skip the current thread (`$BB_THREAD_ID`), hidden threads
(`visibility === "hidden"`), side-chat forks (`originKind === "fork"` with
`originPluginId === "side-chat"`), and deleted threads (`deletedAt !== null`).

## 3. Verify shortlisted candidates in one batch

Verify promising candidates before listing them so generic titles or incidental
thread-ID mentions do not pull in unrelated work:

- For open Workstreams siblings whose `rows[].analysis` (`goal`, `digest`,
  `recap`, `state`) already establishes the connection and current state, reuse
  that summary directly.
- For other promising candidates, fetch their final reply in parallel:

  ```sh
  bb thread output <id> --json
  ```

  `bb thread output` returns `{ output }`, which gives the thread's final
  outcome from the start of the string.
- Run `bb thread show <id> --json` for shortlisted candidates when you need
  `environment.branchName`, `environment.pullRequest.pullRequest`, or fields
  missing from discovery. Run `bb thread log <id> --limit 2` only when `output`
  is empty or the opening prompt is needed to verify relevance.

Keep a thread when inspection confirms a real connection:

- Direct overlap: shares a PR, branch, issue or ticket, document, Slack thread,
  or source thread, or works on the same deliverable or bug.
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
  project name and branch or PR link when present
- Hierarchy relationship if it is this thread's parent, child, or sibling
- One concise sentence explaining how it connects and its current state or
  outcome

If no related threads match, state the queries and archived window you checked
and ask whether to broaden the search terms or time range.
