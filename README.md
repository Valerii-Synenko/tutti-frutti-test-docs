# Tutti Frutti — test documentation

Test design for [**Tutti Frutti**](https://github.com/Valerii-Synenko/tutti-frutti), a training fruit
shop built on microservices (users, catalogue, inventory, orders, AI assistant, gateway, React UI).

This repository holds the QA side of the project: user stories, their analysis against the real
code, and test cases that are pushed to [Qase](https://qase.io) and later referenced from the
automated tests. It is edited in [VS Code](https://code.visualstudio.com) with the
[Foam](https://foambubble.github.io/foam/) extension, so stories link to each other with
`[[wikilinks]]` and have backlinks and a graph view, but every file is plain Markdown and renders
on GitHub as well.

## Workflow

```
 user story          analysis              test design            Qase               automation
 (draft/ready) ──► against the code ──► test cases in the ──► suite + cases ──► @qase.id(...) in
                   → Open questions      story file            → qase_cases       API / UI tests
```

1. **Story.** Each story has a description and numbered acceptance criteria (`AC-1`, `AC-2`, ...).
   A story written by a person is reviewed first: vague wording, gaps (negative paths, limits,
   error states) and untestable ACs come back as ready-to-paste proposals under
   `## Suggested improvements`, weighted `must` / `should` / `nice`. The author decides which to
   apply.
2. **Analysis.** The story is checked against the product source code: validation rules, error
   messages, HTTP statuses, redirects, `data-testid`s. Every gap, contradiction or untestable AC is
   recorded under `## Open questions` with a file and line reference. The requirement text itself
   is never rewritten.
3. **Test design.** Cases are derived per AC with equivalence partitioning, boundary values,
   decision tables and state transitions. Every case traces back to an AC, every AC has at least
   one case, and every case states where it is best automated: `API`, `UI` (Playwright) or `both`.
4. **Approval and Qase.** Every draft case has two checkboxes, `Approved` and `Not relevant`,
   ticked in the editor after review (a draft can be edited by hand first). Claude Code pushes the approved drafts to Qase with those edits, writes their keys (`TF-2`, `TF-3`, ...)
   into the frontmatter and removes them from the story; not relevant drafts are dropped. When no
   drafts are left, the story is marked `analyzed`. From then on Qase is the source of truth.
5. **Automation.** The case numbers are used as `@qase.id(...)` in the automated tests
   (`TF-11` → `@qase.id(11)`), so results are reported against the right cases.

## Repository layout

```
user-stories/
  User & Auth/                 ← folder = Qase suite
    User registration.md
    Registered user login.md
    User logout.md
.foam/templates/
  user-story.md                ← template for new stories
scripts/
  code_impact.py               ← finds stories whose product code changed since they were analysed
CLAUDE.md                      ← rules that always apply (product, formats, conventions)
.claude/skills/                ← workflows: story review, test design, Qase push and sync
.mcp.json                      ← Qase MCP server used by the push and sync skills
```

The product code is not part of this repository. Locally it is cloned into `.product/tutti-frutti`
(gitignored) and used as the source of truth for the analysis.

## Story format

```markdown
---
id: US-3
status: draft            # draft → ready → analyzed
qase_suite: User & Auth.Logout
qase_cases: []           # case keys (TF-2, TF-3, ...), filled in by /qase-push and /sync-cases
related: ["[[Registered user login]]"]
---

## Description
**As a** logged-in user, **I want to** log out, **So that** ...

## Acceptance Criteria
- **AC-1:** ...

## Test cases               ← drafts; removed once pushed to Qase
### TC: Revoke refresh token on logout
- [x] Approved
- [ ] Not relevant
- **Description:** Checks that logout revokes the refresh token on the server, so it can no
  longer be used to get a new access token.
- **AC:** AC-6
- **Level:** API
- **Severity:** critical
- **Priority:** high
- **Type:** security
- **Behavior:** positive
- **Preconditions:** ...
- **Steps:**
  1. Log out with the refresh token
     Data:
     `POST /auth/logout`, body `{"refresh_token": "<refresh_token>"}`
     Expected:
     1. The response status is `204`.
  2. Exchange the refresh token for a new access token
     Data:
     `POST /auth/refresh`, body `{"refresh_token": "<refresh_token>"}`
     Expected:
     1. The response status is `401`.
     2. The body is `{"detail": "Refresh token has been revoked"}`.

## Open questions
- **AC-6:** ... (`services/users-service/app/main.py:197`)
```

The story format is in [CLAUDE.md](CLAUDE.md); the test case format and the test design rules are in
[`.claude/skills/generate-cases`](.claude/skills/generate-cases/SKILL.md).

## Setup

Requirements: Python 3.10+ (standard library only) and [VS Code](https://code.visualstudio.com).

```bash
git clone <this repo> tutti-frutti-test-docs
cd tutti-frutti-test-docs

# product code used for the analysis (read-only)
git clone https://github.com/Valerii-Synenko/tutti-frutti .product/tutti-frutti
```

**Qase** is reached through the official [Qase MCP server](https://github.com/qase-tms/qase-mcp-server),
run locally: `.mcp.json` starts it with `npx` (Node.js 20+), so it works on every Qase plan,
including Free. The server takes your personal API token from `QASE_API_TOKEN`; the token never goes into the repo.

1. Create a token in Qase: **avatar → API tokens** (https://app.qase.io/user/api/token).
2. Put it into the gitignored `.env` in the repo root (the server loads this file on start):
   ```bash
   QASE_API_TOKEN=<your token>
   ```
   Without `.env`, the server uses `QASE_API_TOKEN` from the environment Claude Code runs in.
3. Restart Claude Code and run `/mcp`: `qase` should show as connected.

The server works in the workspace the token belongs to. The cases go to the project `TF`, which
is created on the first push if it doesn't exist. To update the server, change the pinned version
in `.mcp.json`.

### Working in VS Code

Open the folder (**File → Open Folder...**) and install these extensions. VS Code settings
(`.vscode/`) are personal and not part of the repo:

| Extension | What it gives |
|---|---|
| [Foam](https://marketplace.visualstudio.com/items?itemName=foam.foam-vscode) | `[[wikilinks]]` with autocomplete and go-to (`Cmd + click`), backlinks in the **Connections** panel, **Foam: Show Graph**, new stories from the template |
| [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) | `Alt + C` toggles the checkbox under the cursor (`Approved` / `Not relevant`), list and table helpers |
| [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) | editing and running `scripts/code_impact.py` |
| [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) | the AI workflows below |

- **Preview:** `Cmd + Shift + V` (or `Cmd + K V` side by side). The frontmatter is shown as YAML at
  the top of the file.
- **New story by hand:** Command Palette → **Foam: Create New Note From Template** →
  `user-story`, in the feature area folder. Or ask Claude (`/new-story`), which also picks the
  next free id.
- **Product code:** `.product/tutti-frutti` is a read-only mirror. To open it read-only and keep
  it out of search and the Foam graph, add to your `.vscode/settings.json`:

  ```jsonc
  {
    "foam.files.ignore": ["**/.vscode/**/*", "**/.product/**/*", "**/.claude/**/*"],
    "foam.edit.linkReferenceDefinitions": "off",   // keep story files plain
    "files.readonlyInclude": { ".product/**": true },
    "search.exclude": { ".product": true },
    "markdown.extension.orderedList.autoRenumber": false   // don't renumber test case steps
  }
  ```
- **Scripts:** run `python3 scripts/code_impact.py` in the integrated terminal.

## Pushing test cases to Qase

1. Review the draft cases in the story; edit them if needed. On each one tick `Approved` (push it)
   or `Not relevant` (drop it); leave both empty to keep it as a draft.
2. Ask Claude to push (`/qase-push`, or `/qase-push User logout` for one story). It lists what it
   will create, update and delete, and pushes through the Qase MCP server after you confirm.

After a push the approved cases' keys are appended to `qase_cases` (`TF-2`, `TF-3`, ...) and the
decided drafts disappear from the story; when none are left, the `## Test cases` section goes too
and the story becomes `analyzed`. Further edits to those cases are made in Qase.

If you add or delete cases in Qase by hand, run `/sync-cases`:

- A case deleted in Qase is removed from the story's `qase_cases`.
- A case created in the story's suite (e.g. `User & Auth.Logout`) is added to it. Cases in a parent
  suite or in a suite that belongs to no story are left alone.

It only reads Qase and only changes `qase_cases` in the stories.

- Suites have two levels, written with a dot in `qase_suite`: the feature area (story folder) and
  the story's sub-suite, e.g. `User & Auth.Logout`.
- New cases are created in a single bulk call.
- A draft that isn't ticked is never pushed.
- Cases already in Qase (by the keys in `qase_cases`, by a draft's `Key`, or by title in the suite)
  are updated from the story instead of duplicated. A draft with a `Key` ticked `Not relevant`
  deletes that case in Qase; Claude names such keys before pushing.
- Field mapping: Severity, Priority, Type, Behavior → the Qase fields of the same name; Level →
  layer (`API` → api, `UI`/`both` → e2e); Preconditions → preconditions; each step → a Qase step
  with its own Data and Expected result; Description → description; story ID, AC and Level
  → tags (`US-3`, `AC-6`, `api`).

## AI-assisted

The repo is set up for [Claude Code](https://claude.com/claude-code). `CLAUDE.md` holds only the
rules that always apply (product, repo structure, story format, Qase basics); each workflow is a
[skill](https://docs.claude.com/en/docs/claude-code/skills) in `.claude/skills/`, loaded only when
it's needed, which keeps every session's context small:

| Skill | What it does |
|---|---|
| `/new-story` | creates a story from the template with the next free `US-<n>` id |
| `/review-story` | reviews a story written by a person and proposes ready-to-paste improvements |
| `/generate-cases` | checks the story against the code and designs draft test cases |
| `/qase-push` | pushes approved cases to Qase |
| `/sync-cases` | updates `qase_cases` after cases are added or deleted in Qase by hand |
| `/code-impact` | shows which stories and Qase cases are affected by product code changes |

A session start hook pulls the latest product code before each session. Story analysis and case
drafts are produced with Claude's help and reviewed by hand.

Repo content is always written in English, but the chat language is personal: on the first
session, Claude asks which language you prefer and saves it to `CLAUDE.local.md` (gitignored).
You can change it manually at any time in `CLAUDE.local.md`.
