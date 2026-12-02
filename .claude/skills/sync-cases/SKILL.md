---
name: sync-cases
description: Sync the qase_cases lists in the user stories with Qase - remove keys of cases deleted in Qase and add cases created by hand in a story's Qase suite. Read-only towards Qase. Use when the user asks to sync stories with Qase or says they added or deleted cases in Qase ("sync with Qase", "I deleted a case in Qase").
---

# Sync qase_cases with Qase

After a push, Qase is the source of truth for the cases; the stories only keep their keys in
`qase_cases`. This skill brings those lists back in line when cases change in Qase by hand.

## Read Qase (no writes)

Through the `qase` MCP server, project `TF`:
- the suites tree: `qase_project_context` (`code: TF`; if `coverage` says suites are truncated,
  pass `full: true`);
- all cases with only `id` and `suite_id`: `qase_list` (`entity: case`, `fields: ["id",
  "suite_id"]`, `limit: 100`), paging with `offset` = `next_offset` until it is null.

## Update the stories

For every story in `user-stories/` with frontmatter:
- **Deleted in Qase** → remove the key from `qase_cases`.
- **Created by hand in the story's suite** (the suite named in `qase_suite`, found by walking the
  tree: `User & Auth.Logout` = root `User & Auth`, child `Logout`) → append its key, in id order.
- Cases in a parent suite (`User & Auth`) or in a suite no story points to are ignored: there's no
  way to tell which story they belong to. Mention them if the user expects them to be picked up.

Rewrite only `qase_cases`, as a block list (`  - TF-2` lines), replacing the whole entry; an
empty list is `[]`. Touch nothing else in the story.

## Report

One line per changed story, e.g.
`User logout.md: removed TF-5, TF-9 (deleted in Qase); added TF-30 (new in the suite); 20 in total`,
or "in sync" when nothing changed. Then:
- If a story lost all its cases, say so: its ACs are no longer covered in Qase.
- If keys were added, the new cases have no AC link in the story; suggest checking which AC they
  cover.
- Don't commit; the user asks for that separately.

If the Qase tools are missing or not signed in, handle it as in the `qase-push` skill.
