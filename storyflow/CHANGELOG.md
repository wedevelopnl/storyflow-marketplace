# Changelog

All notable changes to the StoryFlow plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 9.1.0 - 2026-12-16

### Requires

- StoryFlow backend with `list-story-merge-requests` (WDVLP-1432, StoryFlow 2.200.0), and a guide whose section on the story key in git points to it. `/storyflow:guide` now loads when the question is whether a story's merge requests are merged and green, and relies on the served guide to name the tool.

### Changed

- `/storyflow:guide` also loads when someone asks whether a story's merge requests are merged and their pipelines green. The guide served by StoryFlow points to `list-story-merge-requests`, which reads them live from GitLab for agency architects and admins. The README names merge requests among the toolset.

- StoryFlow no longer has briefings: the story is the only way a customer hands in work, and every `*-briefing*` tool, `get-briefing-guidelines` and `get-briefing-to-stories-guidelines` are gone. The plugin description, `/storyflow:guide` and `/storyflow:setup` no longer name briefings, and the README lists only the guidelines StoryFlow still serves: `get-story-guidelines`, `get-pricing-guidelines` and `get-asset-documentation-guidelines`. No skill called a briefing tool, so this release works against a StoryFlow backend with and without them.

## 9.0.1 - 2026-10-16

### Changed

- The plugin description no longer lists refinement: the plugin ships no refinement command since 9.0.0.

## 9.0.0 - 2026-10-16

### BREAKING CHANGES

**`/storyflow:refine-story` and `/storyflow:refine-briefing` are removed.** StoryFlow no longer serves a refinement method: `get-refinement-guidelines`, which both commands followed, is going away. Refine in the StoryFlow app, or with your agency's own refinement skill; it saves through the `refine-story` tool, which stays, together with `set-story-estimates` and the `refine` transition.

Remaining: `/storyflow:setup` and `/storyflow:guide`, plus the SessionStart hook.

## 8.3.0 - 2026-09-23

### Requires

- StoryFlow backend whose `get-refinement-guidelines` carries the workflow for refining one story and a briefing. The refine commands follow that workflow; an older backend serves a workflow that selects the wrong stories for a briefing.

### Changed

- `/storyflow:refine-story` and `/storyflow:refine-briefing` read their whole workflow from StoryFlow through `get-refinement-guidelines` instead of carrying their own steps. The command names and their pre-approved tools stay the same; a change to how refinement works now reaches the architect with a StoryFlow release.
- A refinement is shown for approval before it is saved, and committing it with `refine` is suggested rather than performed.

### Fixed

- The refine commands no longer accept and scope a story on their own to make it refineable. A story earlier than `Scoped` is reported with the step it misses, which stays the architect's decision.

## 8.2.0 - 2026-09-23

### Requires

- StoryFlow backend with `get-storyflow-guide`. The guide skill reads the explanation of how StoryFlow works from that tool; without it the skill has only the local config to offer.

### Changed

- `/storyflow:guide` reads the guide from StoryFlow through `get-storyflow-guide` instead of carrying its own copy. The data model, the lifecycles, briefings, resolving a project, the guidelines map, the story key in git and moving the story with the work now arrive with every StoryFlow release, tailored to the caller's role and with the agency's portal host filled in. The skill keeps only what StoryFlow cannot know: `.storyflow/config.json` and how the active asset is resolved from the working directory.

### Fixed

- The guide no longer calls `Cancelled` terminal. `restore` brings a cancelled story back to the step it was cancelled from.

## 8.1.0 - 2026-09-20

### Requires

- StoryFlow backend with the portal url on `get-current-user`. The tool reports the agency's own host on a `Portal:` line, which `/storyflow:setup` writes to the config as `portal_url`. Without it setup has no host to store and falls back to asking.

### Added

- `.storyflow/config.json` version 3 carries `portal_url`, the host the agency's users log in on. StoryFlow is white-label, so that host is `https://app.wedevelop.nl` for one agency and another domain for the next; `https://app.storyflowhq.com` is only the fallback for an agency without a custom domain. Every user-facing StoryFlow link a skill writes is built on it, and both skills now refuse to guess a host. A version 2 config keeps working: the guide reads the host from `get-current-user` and suggests re-running setup.
- `/storyflow:guide` now states how the story key reaches git. Once the work belongs to a known story, the branch leads with the key (`WDV-42-rate-limit-login`, behind whatever prefix the repository already uses), commits are Conventional Commits with the key as the scope (`feat(WDV-42): rate limit the login endpoint`), and the merge request is titled `WDV-42: <story title>` with a `/go/story/WDV-42` permalink in its description. One commit belongs to one story, one merge request carries one story, and work without a story carries no key: a key on a commit claims the customer approved that work and is billed for it.
- `/storyflow:guide` now states when the story's status moves with the work. `start` when the branch is created, preceded by `assign-story` when the story has no architect; an internal comment on the story with the merge request link and a short explanation when the merge request opens, while the status stays `Doing`; `submit-for-review` once the work is where the customer tests it, confirmed with the architect because the repository does not show where a merge landed. An incident moves at the same moments with `start-work` and `resolve`. A story earlier than `ToDo` is not approved, so the guide says to stop rather than walk it forward with `toStatus`.
- `/storyflow:guide` now closes with a third thing no tool enforces: keep the board truthful. Any story whose status no longer matches reality gets corrected with `transition-story`, whoever it belongs to.

### Fixed

- `/storyflow:guide` claimed no tool in the set assigns an architect to a story. `assign-story` does, and assigns the caller when no architect is given, so `start` no longer has to wait for the app.

## 8.0.2 - 2026-08-26

### Changed

- `/storyflow:guide` now leads with the story. A briefing is intake: the customer describes what they want in a chat with the Virtual PO and never has to think in stories, and the agency turns that into the stories that carry the work. The old text gave briefings two tables and the story lifecycle a single closing section, which read as if the briefing were the unit of work.
- The data model is an `erDiagram` instead of a `graph TD`, so required and optional links are visible. Corrections it makes: a briefing hangs off an asset as well as a project and cannot exist without either; a story carries its own project and asset and inherits neither from a briefing; a story does not need a briefing at all; epics, initiatives and releases each sit under exactly one project; stories link to each other as `depends_on`, `related_to` or `duplicates`.

### Fixed

- `/storyflow:guide` claimed `unarchive-briefing` leaves stories archived that must then be unarchived through `transition-story`. Archiving a briefing never archived them, `transition-story` cannot unarchive a story, and no tool in the set does.
- `/storyflow:guide` claimed a briefing whose stories were all cancelled falls back to `in_opmaak`. That holds only while the customer has not handed it over; once they have, it stays `overgedragen`.
- `/storyflow:guide` described `promote-to-request` without its preconditions. The route is open only from `Open`, `Acknowledged` or `Investigating`, and only while the incident carries no price.
- `/storyflow:guide` described a project as having a start and an end, and an asset as always being a codebase with a git repository. A project carries a billing model, an optional budget and a status; an asset's repository is optional.
- `/storyflow:guide` did not mention the two gates that block an otherwise available transition: `approve` needs a project on the story, and `start` needs an assigned architect, which no tool in the set can set.

## 8.0.1 - 2026-08-26

### Fixed

- `/storyflow:guide` claimed `cancel-briefing` cancels the still-open stories of a briefing. It does not. The stories a briefing seeded are separate entities with their own lifecycle and are deliberately left alone, so each one has to be cancelled through its own `cancel` transition. Acting on the old text left work running that the architect believed was stopped.
- `/storyflow:guide` presented a single story lifecycle. A story carries a type: `request` and `problem` share the `Draft -> Submitted -> Accepted -> Scoped -> Refined -> {Priced ->} ToDo -> Doing -> InReview -> Done` track, while an `incident` starts at `Open` and runs `Open -> Acknowledged -> Investigating -> {Doing ->} Resolved -> Closed`, with `reopen` back to `Investigating` and `promote-to-request` when it turns out to be new work rather than a fault. The statuses of an incident appeared nowhere in the old text.

## 8.0.0 - 2026-08-24

### BREAKING CHANGES

**The plugin is the MCP toolset plus four skills.** Nine skills and both agents are removed: `briefings`, `briefing`, `story`, `create-briefing`, `briefing-to-stories`, `implement-briefing`, `briefing-to-plan`, `asset-documentation`, `price-story`, `briefing-planner` and `codebase-analyzer`.

What they wrapped is still there, and closer to the source. The MCP tool descriptions carry their own contracts: `create-briefing-stories` states that generation is one-shot, `price-story` states the calculation formula and that committing the price is a separate `transition-story` call. The agency's standards for briefings, stories, refinement, pricing and documentation come from the `get-*-guidelines` tools, so they now reach the architect without a plugin release.

Remaining: `/storyflow:setup`, `/storyflow:guide`, `/storyflow:refine-story` and `/storyflow:refine-briefing`, plus the SessionStart hook.

### Added

- `/storyflow:guide`: the data model, the briefing's derived state and its three actions, the local config and how the active asset is resolved from the cwd, the project-resolution rule, a map of which guidelines tool to fetch before which task, the story lifecycle, and the two agreements no tool enforces (show before saving, story generation is one-shot). Model-invocable, so it loads when StoryFlow work comes up.

### Changed

- `setup` no longer asks for an output directory. `output_dir` had one consumer, `implement-briefing`, and the architect decides where local output lands. An existing config keeps the key; nothing reads it.
- The SessionStart hook and `setup` point at `/storyflow:guide` instead of the removed briefing commands.

### Removed

- All handling of pre-version-2 config. A config with a top-level `project` key is no longer recognised anywhere: the hook reports it as incomplete and `setup` rewrites it from scratch. The hook no longer looks for `.claude/storyflow.local.md` either.
- `references/project-selection.md`, absorbed into `/storyflow:guide`.

## 7.0.0 - 2026-08-01

### BREAKING CHANGES

**The config no longer holds a project.** `.storyflow/config.json` is now version 2: a `customer` object plus an `assets` array at the top level, with no `project` key. An existing version-1 config is not read; the SessionStart hook and every skill ask for `/storyflow:setup` to be re-run, which rewrites the file.

```json
{
  "version": 2,
  "customer": { "id": "...", "name": "..." },
  "assets": [{ "id": "...", "key": "...", "name": "...", "working_dir": "..." }],
  "output_dir": "docs/storyflow"
}
```

The reason: an asset belongs to many projects at once, so "the project of this checkout" has no answer. Setup asked it anyway and could not auto-detect it, leaving the user to guess between a redesign project, a maintenance retainer and a release-train project for the same codebase. Project is a property of the work, not of the directory.

- `setup`: detects the asset from the git remote and stops there. No project question, and no questions about the checkout paths of other assets. The detected asset's `working_dir` is filled in silently.
- `create-briefing`: resolves the project right before upload, from the projects containing the active asset. One candidate is used silently, several prompt, none stops with an explanation.
- New reference `references/project-selection.md`: the rule for every artefact that needs a project (briefing, story, epic, initiative, release).

### Changed

- All skills read `customer.*` and `assets[]` instead of `project.*`.
- SessionStart hook labels the session as customer / asset, and recognises a version-1 config as outdated.

### Requires

StoryFlow backend with `list-projects` accepting an `assetId` filter, and `list-projects` available to customer users.

## 6.0.0 - 2026-07-28

### BREAKING CHANGES

**Refinement is now one document.** `refine-story` no longer accepts `risk` or `report`: both required parameters are gone. It saves a single markdown `content` argument instead, covering analysis, implementation considerations, attention points, and dependencies, plus the story-points justification, instead of separate complexity, risk, report, and concerns parameters. It also accepts an optional `attentionEstimate` (a shorthand duration such as "4h" or "1.5d") alongside `storyPoints`; both are omitted when there is nothing to change. This is a major version under semver: an agent working from a cached tool list, or a user's own automation calling `refine-story` directly, will fail on the removed required parameters even though the shipped skills move in lockstep.

- `refine-story` and `refine-briefing` skills: guidance points at the single-document format, dropping the old concerns-format and per-field synthesis instructions.
- `story`, `briefing`, `implement-briefing`, and `price-story` skills: refinement summaries and pricing inputs show the refinement document and story points instead of complexity and risk.

## 5.0.0 - 2026-07-27

### BREAKING CHANGES

**`transition-briefing` is replaced by three named tools.** A status-less briefing has no transitions: cancel is a one-way domain action and archive is a reversible visibility flag. Calling them "transitions" invited agents to look for a state machine that does not exist, and left `unarchive` unreachable from MCP even though the domain and the HTTP API have it.

| Removed | Use instead |
|---|---|
| `transition-briefing(id, "cancel", '{"reason":"..."}')` | `cancel-briefing(id, reason)` |
| `transition-briefing(id, "archive")` | `archive-briefing(id)` |
| not available | `unarchive-briefing(id)` |

- The cancellation reason is now a required parameter instead of a key in a `data` JSON string. A blank or missing reason is refused; previously the MCP path cancelled the briefing with an empty cancellation comment while the HTTP API answered 400 on the same input.
- All three tools now check `BriefingVoter` before dispatching, matching the HTTP controllers. `transition-briefing` checked only agency ownership.
- `archive-briefing` reports an undelivered briefing as a state problem rather than a permission problem.

### Changed

- `briefing` skill: names the three lifecycle tools instead of `transition-briefing`, and stays read-only.
- README: documents the three actions in a table, including that `unarchive-briefing` neither cascades to the stories nor undoes a cancel.

## 4.0.0 - 2026-07-22

### BREAKING CHANGES

**The briefing is a status-less intake source.** The StoryFlow platform removed the briefing status lifecycle; the plugin skills still described the old model and gave instructions the MCP server rejects. A briefing no longer has a workflow status, a status projection from its stories, or a transition list. Only the story lifecycle remains a state machine.

- **Removed the `/storyflow:claim-briefing` skill.** The `claim` transition no longer exists on the platform. Claiming belonged to the status model; picking up work now means moving the stories (`transition-story`).
- `list-briefings` and `get-briefing` report a **derived state** instead of a status: `in_opmaak` (not handed over, no relevant stories), `overgedragen` (handed over, or relevant stories exist but not all delivered), `afgerond` (all relevant stories delivered), plus a `[done]/[total] stories done` counter. A story is relevant when it is neither cancelled nor archived. The state is computed per read and never stored. `get-briefing` also reports the handoff flag; there is no "Available transitions" section.
- `transition-briefing` supports only `cancel` (requires a `reason`; cascade-cancels the open stories and archives the briefing) and `archive` (allowed once every linked story is delivered).

### Migration

Replace `/storyflow:claim-briefing <id>` in your workflow with `/storyflow:briefing-to-stories <id>` (for a briefing without stories) or `/storyflow:implement-briefing <id>` followed by `transition-story` (for one that already has them).

### Changed

- `briefings` skill: groups briefings by derived state (`overgedragen`, `in_opmaak`, `afgerond`) instead of by status, and highlights fresh deliveries (`overgedragen` with `0/0 stories`) as the work to pick up. The architect column is gone: the MCP response never carried one.
- `briefing` skill: derives its next steps from the state plus the handoff flag rather than from a transitions section, and documents the two briefing-level actions (`cancel`, `archive`).
- `briefing-to-stories` skill: eligibility is the backend's one-shot guard (not archived, no stories yet) instead of a status check, and it no longer applies a briefing transition after saving.
- `create-briefing` skill: the result template no longer prints a status or transition list.
- `refine-briefing` skill: the description now matches the body (stories are filtered on `Scoped`, not "in_review").
- `briefing-to-stories` and `story` skills: briefing-generated stories start in `Scoped`, not `Accepted`. Generating them from a briefing is the agency's commitment to the scope, so they are immediately refineable.
- `story` skill: the archive flag is applied through `transition-story` with `archive` / `unarchive`; there are no separate `archive-story` / `unarchive-story` tools.
- The `invoice` transition is no longer listed for stories. Invoicing is driven by the Invoice aggregate on the StoryFlow platform; the `transition-story` MCP tool no longer includes `invoice` as an available action.

## 3.0.0 - 2026-05-08

### BREAKING CHANGES

The plugin now models a StoryFlow project as a customer plus zero or more assets, instead of one customer and one asset. The `.storyflow/config.json` schema changed; existing configs must be regenerated by running `/storyflow:setup` again.

**New config shape:**

```json
{
  "version": 1,
  "project": {
    "id": "<project-uuid>",
    "key": "<project-key>",
    "name": "<project-name>",
    "customer_id": "<customer-uuid>",
    "customer_name": "<customer-name>",
    "assets": [
      {
        "id": "<asset-uuid>",
        "key": "<asset-key>",
        "name": "<asset-name>",
        "type": "<asset-type>",
        "repository_url": "<repo-url>",
        "production_url": "<prod-url-or-null>",
        "working_dir": "<absolute-path-or-null>"
      }
    ]
  },
  "output_dir": "docs/storyflow"
}
```

**Removed top-level fields:** `project.asset_id`, `project.asset_name` (and any flat `asset_*` field). Skills now resolve the active asset per command by matching `$CLAUDE_PROJECT_DIR` against `assets[].working_dir`. When no match is found and there are multiple assets, the skill asks the user to pick.

### Migration

Re-run `/storyflow:setup` in every project that uses the StoryFlow plugin. The setup flow now detects the project, lists every asset in it, and asks for a `working_dir` per asset (or lets you skip assets you do not have checked out locally).

### Changed

- `setup` skill: detects project (not just asset), captures every asset in the project with its local `working_dir`.
- Session-start hook: matches `$CLAUDE_PROJECT_DIR` against each asset's `working_dir` to determine the active asset; reports cleanly for 0 / 1 / N asset projects.
- `briefings` skill: scoped to the active asset by default; new `--all` argument lists briefings for every project asset, grouped by asset.
- `create-briefing`, `asset-documentation`: resolve the active asset before creating or writing.
- `claim-briefing`, `briefing`, `story` skills: safety check now compares the briefing/story asset against the full set of project assets, not a single configured asset.
- `implement-briefing`, `briefing-to-stories`: use the briefing's own asset (and its `working_dir`) for codebase exploration, regardless of which asset the user is currently in.
- `briefing-planner` and `codebase-analyzer` agents: accept and operate on a passed `working_dir`, supporting projects that span multiple repositories.

## 2.0.0 - 2026-04-10

### BREAKING CHANGES

The StoryFlow briefing and story lifecycles have been harmonised. Clients that hardcoded transition names, workflow status values, or the "approved briefing" terminology must update.

**Briefing transitions no longer exposed (the briefing projection replaces them):**

From `Accepted` onwards, a briefing's workflow status is projected automatically from its linked stories. The following briefing-level transitions are therefore removed from the MCP transition map and will fail if invoked directly:

- `scoped` (`Accepted -> Scoped`)
- `refined` (`Scoped -> Refined`)
- `priced` (`Refined -> Priced`)
- `approve` (briefing-level, `Priced -> ToDo`)
- `start` (`ToDo -> Doing`)
- `complete` (`Doing -> Done`)
- `return-to-accepted` (`Scoped -> Accepted`)
- `return-to-scoped` (`Refined -> Scoped`)
- `return-to-refined` (`Priced -> Refined`)
- `archive` (briefing-level, replaced by the `archivedAt` orthogonal flag)

The briefing transition map now only contains `submit`, `withdraw`, `return-to-draft`, `accept`, `return-to-submitted`, and `cancel`. Forward motion from `Accepted` onwards happens by moving the linked stories.

**Story transitions no longer exposed:**

- `archive` (story-level, replaced by the `archivedAt` orthogonal flag)

**Removed workflow status values:**

- Story statuses: `NeedsClarification`, `Archived`
- Briefing statuses: `Archived`

`NeedsClarification` was dropped without a replacement flag; `Archived` is now an orthogonal flag (`archivedAt`), not a workflow status.

**New story transitions:**

- `accept` (`Submitted -> Accepted`): the agency commits to the story
- `scope` (`Accepted -> Scoped`): the agency confirms the scope definition
- `return-to-submitted` (`Accepted -> Submitted`)
- `return-to-accepted` (`Scoped -> Accepted`)
- `return-to-scoped` (`Refined -> Scoped`)

Refinement (`refine`) now starts from `Scoped`, not `Submitted`.

**New orthogonal MCP actions (not workflow transitions):**

- `archive-story` + `unarchive-story`: toggle the `archivedAt` soft-delete flag (allowed only from a terminal workflow status; preserves the status).
- `archive-briefing` + `unarchive-briefing`: same for briefings.

**Briefing status is now a projection.** From `Accepted` onwards, the briefing's workflow status is automatically computed from its linked stories using a min-wins rule with a `Doing` any-wins override. Manual briefing transitions for those steps no longer exist.

### Migration

1. Upgrade the plugin: `/plugin update storyflow@storyflow-marketplace`.
2. Review any external automations or scripts that call the MCP server directly. Replace removed transition names with the new orthogonal actions (`archive-story`, etc.) or the new `accept` / `scope` story transitions.
3. Clients that listed `approved` as the "ready to claim" criterion should switch to `accepted` (the same semantic step under the new naming).
4. Clients that surfaced `Archived` as a separate kanban column should use the `archivedAt` flag on the regular workflow status instead.
5. Clients that called briefing transitions from `Accepted` onwards (`scoped`, `refined`, `priced`, `approve`, `start`, `complete`, or any `return-to-*` from those steps) should drive the motion through the linked stories instead.

### Added

- Orthogonal archive flag (`archivedAt`) exposed in `get-briefing` and `get-story` responses.
- New explicit agency commitment steps: `accept` and `scope` between `Submitted` and `Refined`.
- `load-briefing` and `load-story` skills now render the archive flag alongside the workflow status.
- README section documenting the lifecycle and the archive flag.

### Changed

- `claim-briefing` skill: updated terminology (`accepted` instead of `approved`), no longer claims to "transition the briefing to InProgress". Claim now only assigns the architect; the workflow status projects from the stories.
- `list-briefings` skill: claim-target is now briefings in `Accepted` status without an assigned architect.
- `refine-briefing` and `refine-story` skills: refinement now starts from `Scoped` status (stories must be accepted and scoped first).
- `briefing-to-stories` skill: generated stories start in `Accepted` instead of `Submitted`.
- Plugin version bumped to 2.0.0 to signal the breaking changes.

### Removed

- All references to `approved briefing` terminology from skill descriptions and bodies.
- All references to `NeedsClarification` and `Archived` as workflow statuses from skill content.
