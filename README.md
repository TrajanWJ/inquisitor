# Inquisitor

> Stylized **Incquisitor** in-product. A per-project **decision-tracking queue**,
> **presentation lab**, and **client-safe review room** — backed by plain files,
> not a daemon.

Inquisitor is the surface where a project's open questions get answered, its
decisions get recorded with their reasoning, its evidence gets tiered by how
proven it is, and its story gets staged for a client — all from one chassis that
swaps cleanly between projects.

It is a **Next.js 16 + React 19 + Tailwind v4** app (dev on `:3030`) paired with
a no-HTTP CLI (`incq`) that reads and writes the *same* on-disk JSON the web
surfaces use. GUI and terminal share authoritative state; there is no server of
record, no daemon, no database. Switching projects re-points every surface.

```
Lab        — variant workbench: threads × 3 options, per-project memory
Inquisitor — decision queue: open → answered, with the "why" preserved
Situation  — operating picture: posture tiles, what's true right now
Library    — evidence + asset index, tiered by how proven each claim is
Feedback   — target-based capture loop, client-safe by default
```

## The one idea

**Make the choices auditable without making the system heavy.**

Every decision keeps its reasoning. Every claim carries an *evidence tier* —
`proven-in-app`, `present-in-static-build`, `source-requirement`,
`product-doctrine`, `cross-pollination-candidate`, `blocked-unverified` — so you
never accidentally tell a client something is shipped when it's still a
requirement. The whole state is files you can read, diff, and `git` — so the
audit trail is the storage format.

## Why this repo / the `context` branch

This `main` branch is the short pitch. The **`context`** branch is the archive:
where the idea came from, how it grew across projects, the anatomy of the room,
and — most of the story — how Inquisitor is the **simpler, safer evolution of
part of [EMA](https://github.com/TrajanWJ/EMA-CENTRAL-EVERYTHING)**: the
decision / cockpit / presentation surface, lifted out of a Gleam/BEAM daemon and
set down on plain files.

```bash
git checkout context
```

| On `context`                              | What it covers                                  |
|-------------------------------------------|-------------------------------------------------|
| `docs/01-what-is-inquisitor.md`           | The concept, surfaces, and CLI in one read      |
| `docs/02-origins-and-history.md`          | From Wilson's planning-assistant to a chassis   |
| `docs/03-anatomy-of-the-room.md`          | Surfaces, evidence tiers, artifact types, themes|
| `docs/04-evolution-from-ema.md`           | What was kept, what was dropped, why it's safer |
| `docs/05-cross-project-usage.md`          | proslync, wilson, ema, execudeck, self          |
| `docs/06-doctrine-and-principles.md`      | The rules the tool encodes                      |
| `docs/07-references.md`                   | Source files, paths, related systems            |
| `TIMELINE.md`                             | Dated lineage, EMA → Inquisitor                 |
| `GLOSSARY.md`                             | The vocabulary in one place                     |

---

*This is a context/documentation repository. The running product lives in a
separate working tree.*
