---
name: qase-push
description: Push the draft test cases the user ticked Approved to Qase through the Qase MCP server (creates suites and cases, appends case keys to qase_cases, removes approved and Not relevant drafts from the story, marks it analyzed when no drafts are left). Use only when the user asks to push or upload cases to Qase ("push the approved ones", "upload the cases to Qase").
argument-hint: [story name]
---

# Push approved test cases to Qase

Pushing changes Qase, so do it only on the user's request, and only through the `qase` MCP
server (`.mcp.json`). Project code: `TF` (title "Tutti Frutti").

## 1. Collect the decisions

Without a story name, take every story in `user-stories/` whose `## Test cases` has a ticked
checkbox; with a name, that story only (if nothing is ticked there, stop and say so).

Each draft is a `### TC: <title>` block (format: `generate-cases` skill). Its decision:

| Checkboxes | Decision |
|---|---|
| `- [x] Approved` | push (with any edits the user made to the draft) |
| `- [x] Not relevant` | drop from the story, never push |
| both ticked | conflict: leave the draft as is, warn |
| neither | undecided: leave the draft as is |

Drafts with `- **Key:** TF-23`:
- Approved → update case 23, even if the title changed (it must be in `qase_cases`).
- Not relevant → **delete case 23 in Qase**.
- A deletion proposal (Key and no Steps) with either box ticked → **delete case 23 in Qase**.

Never tick the checkboxes yourself.

Validate every approved draft before calling Qase: Description, AC, Level, Severity, Priority,
Type and Behavior are present; Level is `API`, `UI` or `both`; at least one step, and at least one
step has Expected; titles are unique within the story. On errors, list them and stop.

**Before any write**, tell the user per story what will happen: N to create, N to update (by
title or Key), N not relevant drafts to drop, and the keys to **delete**. If the user may have
edited existing cases in Qase, say the update overwrites them and offer to only create the
missing ones. Wait for the go-ahead.

## 2. Push, per story

1. **Suite.** `qase_project_context` (`code: TF`) gives the suites tree; if the project doesn't
   exist, create it (`qase_tool_help` on the matching tool first). Walk `qase_suite` by dots
   (`User & Auth.Logout` = root `User & Auth`, child `Logout`); create a missing level with
   `qase_suite_create` (`parent_id` = the level above).
2. **What exists.** The cases already in Qase are the keys in `qase_cases` that still exist
   (`qase_get`, `entity: case`, `fields: ["id", "title"]`) plus the cases in the target suite
   (`qase_list`, `entity: case`, filter by `suite_id`). A draft matches an existing case by its
   Key, otherwise by exact title.
3. **Create** the unmatched approved drafts in one `qase_case_bulk_create` call (up to 100).
4. **Update** each matched one with `qase_case_update` (all fields below, incl. `suite_id`).
5. **Delete** the confirmed keys with `qase_case_delete`.

Field mapping (labels are passed as text; the server resolves them to the workspace's IDs):

| Draft | Qase |
|---|---|
| title | `title` |
| Description | `description` |
| Preconditions | `preconditions` (multi-line as written) |
| Severity, Priority, Type, Behavior | `severity`, `priority`, `type`, `behavior` (lowercase) |
| Level | `layer`: `API` → `api`, `UI` / `both` → `e2e` |
| story `id`, AC, Level | `tags`: `["US-3", "AC-6", "api"]` (every `AC-n` mentioned; level lowercase) |
| each step | `steps[]`: `action` = step title, `data` = its Data block, `expected_result` = its Expected block, `position` = step number |
| target suite | `suite_id` |

Step Data and Expected go over verbatim, keeping their line breaks, numbering and tables.
Omit `data` when the step has none (or it is `—`).

If a call fails, stop and show the error. Report what was already created or deleted, and update
the story for exactly that (step 3), so a rerun doesn't create duplicates.

## 3. Update the story

- `qase_cases`: the keys that still exist, then the newly created ones in order (`TF-<id>`),
  without the deleted ones, as a block list (`  - TF-2` lines). Replace the whole entry.
- Remove the pushed and the not relevant drafts; keep undecided and conflicting ones, unchanged.
- No drafts left → remove the whole `## Test cases` section and, if `qase_cases` is not empty,
  set `status: analyzed`.

## 4. Report

One line per story: suite, created / updated counts, new keys (`TF-23 … TF-38`), deleted keys,
not relevant drafts removed, drafts still undecided; relay conflict warnings. Then remind: from
now on the cases live in Qase; after editing or deleting them there, run the `sync-cases` skill.
Case keys map to automation as `TF-11` → `@qase.id(11)`.

## If the Qase server isn't available

- No `qase` tools, or an auth error: ask the user to set `QASE_API_TOKEN` in the gitignored `.env`
  (see README), restart Claude Code and check `/mcp`. Never ask for or write down the token. The
  server works in the workspace the token belongs to.
- Any other error: show it and stop; don't retry through other tools or hand-written API calls.
