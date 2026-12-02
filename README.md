# Embedded Delivery OS

Most software process fails because it lives outside the work. This repository is a repo-native workflow operating system for delivery and knowledge work: a way to embed orientation, source authority, planning, review, validation, and release hygiene directly into the project itself.

The goal is not to add more process theater. The goal is to turn recurring project mess into durable workflow that survives handoffs, context loss, changing contributors, and agent-driven execution.

## What This Is

This repo is meant to be:

- a cloneable starter scaffold for new projects
- a concrete example of embedded workflow design
- a public teaching artifact for modern software delivery with humans and agents

The same coordination approach can support research, content, and other
knowledge work: the artifacts and checks change with the outcome. A project
starts with a small record of its work and adds coordination detail as needed.

## Real-world use

The owner reports using this coordination approach across approximately 30
projects, including applications, marketing and content, and course archiving
and workflow conversion. The artifacts and checks vary with the work. This is
practical experience, not a measured census or a claim of universal results.

## The New Opportunity

The old pattern is familiar:

- process lives in chat, meetings, and memory
- docs drift away from implementation reality
- reviews find issues but do not reliably change the project state
- contributors rebuild context from scratch
- delivery gets slower as coordination gets messier

The opportunity is to embed the coordination layer into the repo itself:

- reading paths instead of repo tours
- source authority instead of document ambiguity
- arcs and phases instead of fuzzy project state
- review routing instead of orphaned findings
- release and infrastructure checklists instead of hidden operational knowledge
- a dependency board and resource-aware handoffs when work is genuinely concurrent

## What You Get

- a concise project map in `docs/index.md`
- a durable system orientation and schema home
- an arc and phase work model with reusable templates
- a change map so future work starts with the right docs and smallest validation
- QA, review, scratchpad, and user-doc placeholders
- canonical reference docs in `docs/reference/`
- a first-brief discovery path for projects that start from live discussion instead of a PRD
- a tutorial track that explains the operating model, not just the artifacts
- a project coordination board and history, with resource and workspace controls when needed

## Start Here

Choose the smallest relevant path:

- Fast public overview:
  [docs/tutorial/05-best-of-reading-paths.md](docs/tutorial/05-best-of-reading-paths.md)
- Full tutorial in order:
  [docs/tutorial/README.md](docs/tutorial/README.md)
- Theory and model:
  [docs/tutorial/00-theory-of-operation.md](docs/tutorial/00-theory-of-operation.md),
  [docs/tutorial/09-why-projects-need-an-embedded-workflow-operating-system.md](docs/tutorial/09-why-projects-need-an-embedded-workflow-operating-system.md),
  [docs/tutorial/06-embedded-workflow-system-diagram.md](docs/tutorial/06-embedded-workflow-system-diagram.md)
- Use this as a project scaffold:
  [docs/index.md](docs/index.md),
  [docs/system/system.md](docs/system/system.md),
  [docs/system/source-authority.md](docs/system/source-authority.md),
  [docs/process/arcs/README.md](docs/process/arcs/README.md)

If a PRD or source corpus has been added, read the derived authority and distillation docs before diving into raw source material.

If no PRD exists yet, use [docs/reference/product-discovery-process.md](docs/reference/product-discovery-process.md) to create a durable first brief before planning implementation.

For a dedicated zero-context startup flow, use [docs/process/cold-start.md](docs/process/cold-start.md).
For the shortest path from scaffold to real project, use [docs/process/first-real-use.md](docs/process/first-real-use.md).

## Adopting in an existing project

For a legacy or established repository, use the [brownfield grafting guide](docs/process/brownfield-grafting.md). It includes a copy-paste prompt for discovering the existing system and adding the process without overwriting its established work.

## When You Duplicate This Repo

For a direct adoption checklist and starter prompt, use [docs/process/first-real-use.md](docs/process/first-real-use.md).

1. Rename the project in [README.md](README.md) and [docs/index.md](docs/index.md).
2. Add the real product brief, PRD, or source docs under [docs/reference/prd-v0/](docs/reference/prd-v0/README.md), or create a first discovery brief there if no PRD exists yet.
3. Update [docs/system/source-authority.md](docs/system/source-authority.md) to identify the real source-of-truth documents.
4. Replace the starter arc and phase with the first real planning slice for the project.
5. Replace placeholder setup, env, and test commands with stack-specific commands.
6. Update [docs/process/change-map.md](docs/process/change-map.md) so touched paths map to the real codebase.

## Default Working Instruction

For a cold-start coding agent, the intended handoff is:

1. Read this `README.md`.
2. Read `docs/index.md` and the linked current arc and phase.
3. Read `docs/system/system.md`, `docs/system/source-authority.md`, and the relevant change-map row.
4. Then read the PRD, discovery brief, or active design docs.

If you want a copy-paste starter prompt for the first real session, use [docs/process/first-real-use.md](docs/process/first-real-use.md).

## Current State

This repo is intentionally stack-neutral. It contains documentation and process scaffolding only, plus conservative `.gitignore` and `.env.example` starters. Replace placeholders as soon as the real runtime shape is known.
