# Glossary

The Inquisitor vocabulary in one place.

## Core

- **Inquisitor / Incquisitor** — the tool. "Incquisitor" (double-c) is the
  stylized name used on its own surfaces; "Inquisitor" is the plain spelling used
  for this repo.
- **Project** — the global context axis. One project = one folder of JSON under
  `data/projects/<slug>/`. Record fields mirror the EMA frontmatter convention.
- **Chassis** — the generic shell (surfaces + storage + CLI) that every project
  shares. Adding a project is content, not code.
- **Surface** — one of the room's pages: Lab, Inquisitor (queue), Situation,
  Library, Feedback (+ Proof, Studio, Brief).
- **`incq`** — the no-HTTP CLI. Edits the same files the web app does.

## Decision queue

- **Question** — an open decision. Has a **type** (`single` · `multi` · `text` ·
  `priority`) and a **category** (`scope` · `tradeoffs` · `priorities` ·
  `open-ended` · `custom`).
- **Decision** — an answered question: chosen option(s) + timestamp + notes (the
  reasoning).
- **Status** — `open` · `answered` · `parked` · `needs-info` · `skipped`.

## Lab

- **Thread** — a variant question in the lab. Holds three **options** by
  convention.
- **Option** — one candidate answer, staged so it can be seen before it's picked.
- **Variant pick** — a project's chosen option for a thread, remembered per
  project (`lab:<projectSlug>:<threadId>:variant`).

## Evidence + claims

- **Evidence tier** — how proven a claim is:
  `proven-in-app` · `present-in-static-build` · `source-requirement` ·
  `product-doctrine` · `cross-pollination-candidate` · `blocked-unverified`.
- **Client-safe claim** — a claim plus the language that's safe to say given its
  tier. Stops requirements from being phrased as shipped features.
- **Library-queue item** — a scratchpad entry: `question | decision | asset-idea`,
  `open | resolved`.

## Artifacts

- **Artifact type** — the kind of longer-form planning doc:
  `reform-shape` (strategic shapes) · `idea-note` · `source-object-map` ·
  `implementation-slice` (what to build first) · `demo-claim-matrix` (what can be
  honestly demoed).

## Project status

- `active` — working on it · `paused` — on hold · `donor` — retired but
  referenced · `record-only` — state store, no app code · `archived` — wound down.

## Theme

- **pattern** — background texture: `grid | ledger | plain`.
- **radius** — control roundness: `tight | soft | editorial`.
- **accent** — the project's hex, shown on the picker chip and across surfaces.

## Lineage terms

- **EMA** — the Gleam/BEAM + Tauri agent-workspace runtime Inquisitor evolved a
  part of. Daemon-owned record store. Marked `donor` 2026-05-18.
- **Execudeck** — the sibling `record-only` durable-state layer from the same
  pivot.
- **Donor** — a retired system kept as reference. EMA is the canonical example,
  tracked as a project inside Inquisitor.
- **Cross-pollination** — moving an idea between projects; tracked as a tier so
  unproven imports aren't mistaken for proven features.
