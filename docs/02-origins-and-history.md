# 02 · Origins and history

Inquisitor did not start as a product. It started as a single page inside a
client website, solving a single annoying problem: *keeping track of the
decisions a client and I were making about their site, without losing the
reasoning.*

## The seed — Wilson Premier "Planning Assistant"

The first version was one big file:

```
clients/wilson/wilson-premier-website-active/app/wpp-may-lab/planning-assistant/page.tsx   (~41k)
clients/wilson/wilson-premier-website-active/data/planning-assistant.json
```

A self-contained planning-assistant surface for the Wilson Premier real-estate
rework — a list of questions, the answers chosen, and a JSON file behind it. It
worked. The pattern underneath it — *open question → recorded decision with its
why, persisted to a flat file* — was obviously reusable, and obviously not
specific to Wilson.

## The extraction — 2026-05-24

The pattern was lifted out of the Wilson site into a standalone Next.js app:
**Incquisitor**. At this point it was still essentially the decision queue, now
free of the client site it was born in.

The seed projects baked into the first run were `incquisitor` itself, `ema`, and
`execudeck` (`lib/projects/seed.ts`) — a tell that from day one the tool was
meant to hold *all* of the user's projects, not just one client.

## The extension — 2026-05-25

Within a day it stopped being a queue and became a chassis. Three things landed:

1. **The full lab shell + threads** — a variant workbench where a decision isn't
   just answered, it's *staged* as competing options you can navigate and pick
   between, per project.
2. **The floating-pickers system**, with **Project as a global context axis** —
   the bottom-left picker that re-points every surface. This is the move that
   turned "a tool for one project" into "a tool for every project."
3. **Project-scoped persistence for every surface** — each project gets its own
   `data/projects/<slug>/incquisitor.json` and `lab.json`; the lab even
   namespaces its localStorage as `lab:<projectSlug>:<threadId>:variant` so two
   projects never bleed into each other.

The Wilson real-estate work was then re-entered *as a tracked project*
(`wilson-premier-real-estate`) — the origin domain became a citizen of the tool
it spawned. Its record explicitly notes the lineage: it is "the original
Incquisitor source," and decisions in Inquisitor are kept independent of the
Wilson site's own `data/planning-assistant.json`.

## The deepening — proslync

Most of the commit history after the chassis landed is **proslync**: an
investor / meeting-prep "Inquisitor Room," proof cockpits, and waves of library
evidence. This is where the *presentation* and *client-safe* dimensions grew up
— the room that shows delivery proof, open questions, decision history, variant
labs, and feedback capture in one polished, auditable surface (copper accent,
ledger pattern theme).

It's also where the **evidence-tier discipline** got real: proslync's room data
distinguishes `proven-in-app` from `present-in-static-build` from
`source-requirement` from `blocked-unverified`, with a "client-safe claim"
mapping from each tier to language that doesn't overclaim.

## The throughline

Each step generalized the one before it:

```
one client's page  →  a standalone queue  →  a multi-project chassis  →  a client-safe presentation room
   (Wilson)              (extract 05-24)         (extend 05-25)               (proslync, ongoing)
```

What stayed constant the whole way: **decisions keep their reasoning, state is
plain files, and the truth is tiered by how proven it is.**

For how this lineage sits next to EMA, see
[`04-evolution-from-ema.md`](./04-evolution-from-ema.md) and
[`../TIMELINE.md`](../TIMELINE.md).
