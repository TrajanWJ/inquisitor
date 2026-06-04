# 03 · Anatomy of the room

Inquisitor is small on the surface and opinionated underneath. This is the
whole structure.

## The project chassis

Everything hangs off a `Project` record. The type deliberately **mirrors the
EMA / execudeck frontmatter convention** from `~/Desktop/Projects/<name>/project.md`,
so an Inquisitor project record stays readable alongside the user's existing
project records.

```ts
type Project = {
  id, slug, name
  kicker?, brief?
  status: "active" | "paused" | "donor" | "record-only" | "archived"
  createdAt, statusChangedAt?, archivedAt?
  accent?            // hex for the picker chip
  theme?             // optional room/lab/queue visual system
  code?, builds?, remote?, plan?
  refs?: Record<string, string>
  meta?: Record<string, unknown>   // extensibility escape hatch
}
```

Projects live in `data/projects/index.json` alongside a `currentProjectId`.
Adding a project is a **data change, not a code change** — via the GUI modal,
the `incq project add` CLI, or an HTTP POST. All three write the same record.

### Status vocabulary

| Status        | Meaning                                            |
|---------------|----------------------------------------------------|
| `active`      | Working on it now                                  |
| `paused`      | On hold                                            |
| `donor`       | Retired but still referenced for ideas/contracts   |
| `record-only` | A state store with no app code of its own          |
| `archived`    | Wound down                                          |

(Status is the same enum the project picker uses to color its pips.)

## Surface 1 — the decision queue (`/incquisitor`)

A three-column workbench. Questions carry a **type** and a **category**:

- **Types:** `single` · `multi` · `text` · `priority` (ordered ranking).
- **Categories:** `scope` · `tradeoffs` · `priorities` · `open-ended` · `custom`.
- **Statuses:** `open` · `answered` · `parked` · `needs-info` · `skipped`.

A decision records *which option(s)* were chosen and *when*, plus free-text
notes for the reasoning. Custom questions have full GUI/CLI parity — the same
store backs both.

## Surface 2 — the lab (`/lab`)

A variant workbench. Each **thread** holds three **options** by convention. The
lab remembers each project's pick independently
(`lab:<projectSlug>:<threadId>:variant`). Threads are registered in
`components/lab/_shell/lab-registry.ts`; the dynamic `/lab/[thread]` and
`/lab/[thread]/[option]` routes render them, falling back to a generic
`OptionPlaceholder` until a real option page is built.

This is the difference between "we decided X" and "here are the three things X
could be — pick one, see it staged." The lab is where a decision is *shown*
before it's *made*.

## Surfaces 3–5 — situation, library, feedback

- **Situation** — the operating picture: posture tiles describing what is true
  about the project right now, each with a tone and a source.
- **Library** — the evidence + asset index, plus a sidebar **library-queue** of
  `question | decision | asset-idea` items (`open | resolved`). This is the
  scratchpad that feeds the other surfaces.
- **Feedback** — a target-based capture loop. The point of the feedback surface
  is to stay **client-safe by default** — see the evidence tiers below.

## Evidence tiers — the safety mechanism

Every claim, asset, or product object carries an **evidence tier**. This is the
core discipline that keeps the room honest:

| Tier                        | Means                                              |
|-----------------------------|----------------------------------------------------|
| `proven-in-app`             | Demonstrated working in the actual running app     |
| `present-in-static-build`   | Visible in a static/staged build, not the live app |
| `source-requirement`        | A stated requirement from source material          |
| `product-doctrine`          | A principle/decision we hold, not a verified fact  |
| `cross-pollination-candidate` | An idea borrowed from another project to evaluate|
| `blocked-unverified`        | Wanted, but currently unprovable / blocked         |

Each tier maps to **client-safe language** (a `ClientSafeClaim`): the tool helps
you say "shipped" only when it's `proven-in-app`, and phrase everything else
accurately. This is how a presentation room avoids overclaiming to a client.

> This very documentation set uses the tiers to tag its own claims — see the
> footer of [`07-references.md`](./07-references.md). The tool's discipline is
> applied to the tool's own story.

## Artifact types

When the room writes longer-form planning artifacts (markdown, frontmattered),
they're typed:

`reform-shape` · `idea-note` · `source-object-map` · `implementation-slice` ·
`demo-claim-matrix`

— ranging from "here are the strategic shapes this could take" (`reform-shape`)
down to "here's exactly what to build first" (`implementation-slice`) and "here's
what we can honestly demo and how" (`demo-claim-matrix`).

## Theming

Each project carries an optional `theme` (canvas/surface/ink/accent colors, a
`pattern` of `grid | ledger | plain`, a `radius` of `tight | soft | editorial`).
Every surface reads the active project's theme through CSS variables, so the
*same chassis* renders as a parchment/oxblood decision lab for Inquisitor itself,
a copper ledger room for proslync, a dark agent-ops room for EMA, and a linen
dossier for Wilson — one chassis, many identities.
