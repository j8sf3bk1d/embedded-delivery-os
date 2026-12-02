# Brownfield Grafting

Use this path to bring the starter's operating system into an existing project.
The goal is a usable picture of the whole existing system, grounded in available
evidence, and enough project-specific process to guide the next work. Existing
repositories may already have some or all of these records; integrate those
rather than creating a parallel source of truth.

## Invoke it

Place this starter beside the target repository, open the target as the working
project, and give the agent a prompt such as:

```text
I have an existing project at <target-repo> and the starter at <starter-repo>.
Read the target's existing agent instructions and the starter's
<starter-repo>/docs/process/brownfield-grafting.md. Discover the project,
reconcile its existing docs and workflow with the starter, and graft in the
process and evidence-backed system notes needed for future work. Preserve
existing work and report uncertainties, conflicts, and validation.
```

Use actual paths accessible to the agent. If either repository or the intended
target is ambiguous, establish it before modifying files. This prompt
initiates adoption in the **target**, not maintenance or board initialization
in the starter. New-project setup prompts that initialize Git or create default
configuration are not an adoption checklist. This prompt does not authorize
deployment, production changes, or unrelated implementation work.

## 1. Establish the baseline

- Read the target's applicable `AGENTS.md` and other operating instructions,
  README, existing documentation index, and current plans first. Honor their
  scope and instruction precedence, including nested instructions; surface
  conflicts rather than silently replacing a local contract. Read the starter's `docs/index.md`,
  `docs/system/source-authority.md`, and the relevant process and template
  docs as guidance, adapting them to the target.
- Identify the starter source revision (or explicitly identify its working
  copy and local edits) and the target root, branch, current commit, staged,
  dirty, and untracked files, active worktrees, and any in-flight work or ownership visible locally.
  Preserve them. Coordinate with current owners when a shared file or live
  board is being changed. Do not reset, clean, overwrite, or import the
  starter's Git history, remotes, or repository metadata.
- Inventory existing process docs, product sources, architecture notes,
  decisions, work tracking, and operational records. Identify path collisions
  before copying anything. Existing project documents can remain canonical:
  link or extend them when that is clearer than moving or duplicating them.
  An existing `AGENTS.md`, README, `docs/`, or coordination board is not a
  blank template to replace.

## 2. Discover what exists and what was intended

Map the project broadly enough that a future contributor can navigate the
whole system, then investigate the active work and its dependencies in greater
depth. Adapt the investigation to software or knowledge work:

- Identify the users or operators, outcomes, main workflows, product surfaces,
  and supported product intent. Consult existing briefs, discussions, designs,
  user docs, issues, and maintainers when available. Capture the broader
  source-supported horizon, including provisional ideas and deferred work;
  don't invent a roadmap or label omissions as non-goals.
- Inspect relevant code and configuration, manifests, entry points, tests,
  migrations and data definitions, scripts, CI, and existing operating notes.
  Map components, key paths, state and data flow, important boundaries,
  integrations, and failure or recovery points. Trace a representative user or
  operator flow through the available evidence; distinguish code- or
  test-supported behavior from behavior observed in a named runtime. For a
  non-code project, map its sources, artifacts, transformations, tools, and
  handoffs instead.
- Record how to run and validate the system only to the extent supported by
  evidence; distinguish a documented command from one actually run. Note
  environments, external services and ownership where known. Inspect secret
  names or configuration shape only as needed; never copy secret values into
  the records. Do not assume repository configuration proves deployed state.
- Establish authority by question: product intent, current implementation,
  live operations, and plans can have different sources. Link evidence with
  useful paths and, when material, a revision or observation date. Separate
  observed facts, reasonable inferences, intended behavior, and unknowns.
  Expose disagreements between docs, code, tests, and operator evidence;
  route unresolved decisions to an owner instead of inventing history or
  treating an old specification as proof of current behavior.

Do not require access to every external system or a complete archaeological
history before producing useful notes. Record inaccessible areas and the next
verification needed; ask the owner when a missing decision or access blocks a
material claim or the next safe action.

## 3. Graft the operating records

Create or adapt the smallest coherent set that covers the project; use the
starter's names and templates where they fit, and link existing equivalents
where they already work. At minimum, make these capabilities discoverable:

| Capability | Useful target records |
|---|---|
| Orientation and reading paths | Project README and `docs/index.md`, or an existing index |
| Source authority and product intent | `docs/system/source-authority.md` and an existing brief or a discovery brief, with evidence and open questions |
| Current system | `docs/system/system.md`, data/schema notes, important decisions and relevant operational or integration notes |
| Work and planning | Current arc and active phase, with a detailed next arc and a lighter supported longer horizon; existing plans may serve this role |
| Changes and verification | `docs/process/change-map.md`, project-specific test strategy and actual validation commands or explicitly unverified gaps |
| Coordination and risks | An existing project board and history, or the starter's `coordination/` board and history; an issues/risk home for durable follow-up |

Date recovered notes when written. Backfill the design rationale and boundaries
that can be supported; mark missing rationale as unknown rather than writing fictional historical decisions.
Record material unresolved risks and document gaps with a next owner or
follow-up. Create an experience model, infrastructure notes, or other
specialized artifacts when relevant, and mark non-applicable areas as such.
Do not fill out every template just to resemble a project that used the starter
from day one.

For the graft itself:

1. Choose destinations and reconcile collisions before adding files. Copy
   selected portable guidance, templates, and their needed linked dependencies;
   adapt paths and examples to the target. Keep a single obvious authority for
   each topic and update entry points to point to it. Do not blindly overlay the
   starter or replace working project configuration, ignore rules, environment
   files, scripts, CI, or instructions. Do not import starter-only maintenance,
   tutorial examples, local tooling assumptions, or placeholder product state as
   facts about the target.
2. Keep the target's current work visible. Reuse and adapt an existing board if
   it provides the needed ownership, status, and history; avoid a competing
   board. Otherwise initialize the supplied board and history with actual
   near-term work, preserving their headers and following
   [coordination guidance](parallel-work-coordination.md). Preserve existing
   task IDs, ownership, and history, and serialize shared board updates. Add
   resource, workspace, and detailed handoff controls when the work needs them. A board
   does not itself authorize parallel dispatch.
3. Replace or clearly label any copied starter placeholder. Keep active plans
   focused on real work, not synthetic completed foundation phases. Update the
   target's agent instructions by merging a concise reading path only where
   helpful and compatible with its existing rules.

## 4. Verify and hand off

Replay the new reading path from the target alone as a cold-start reader; it
should not depend on the sibling starter still being present. Review
the target diff and untracked files for collisions, unrelated changes,
leaked secrets, invented claims, stale placeholders, and broken links. Confirm
that orientation, authority, current system, next work, coordination, and
validation are connected and that existing work remains intact. Run focused,
non-destructive documentation and link checks and any appropriate existing
project checks that can be run safely; state what passed, what was not run,
and why. Do not install dependencies, run migrations, call external services,
or change production merely to complete an inventory.

Report what was added or reused, the evidence and confidence limits, conflicts
or decisions needing an owner, validation performed, and the next actionable
work. Treat the result as a baseline to update as the project changes, not a
claim that every part of the legacy system has been verified.
