# 06 · Doctrine and principles

The rules Inquisitor encodes — stated plainly, so the reasoning survives the
code.

## 1. Decisions keep their reasoning

An answered question is not just a chosen option. It carries the *why* (notes),
the alternatives that were on the table (the other options), and — in the room —
the risk and the client-safe phrasing. A decision with no recorded reasoning is
considered incomplete. **The point of the queue is the audit trail, not the
checkbox.**

## 2. The truth is tiered

Nothing is just "true." Every claim is `proven-in-app`, `present-in-static-build`,
`source-requirement`, `product-doctrine`, `cross-pollination-candidate`, or
`blocked-unverified`. You always know how much weight a statement can bear. This
is what makes the room safe to show a client: you can't accidentally promote a
requirement to a shipped feature.

## 3. Client-safe by default

Every outward-facing surface defaults to language you can stand behind. The
evidence tier dictates the phrasing; the tool nudges you toward "in the static
build" when that's the truth, and reserves "shipped / working" for
`proven-in-app`. Overclaiming is a bug.

## 4. State is plain files

No database, no daemon, no server of record. Decisions, lab variants, projects —
all flat JSON under `data/`. The benefits compound: you can `git` your state, you
can `diff` two points in time, you can read it without the app running, and the
audit trail is the storage format itself. (See
[`04-evolution-from-ema.md`](./04-evolution-from-ema.md) for the contrast with
EMA's daemon-owned store.)

## 5. Writes are atomic

Every file write is temp-file-then-rename. A crash mid-write never corrupts a
record. You don't need a transactional daemon to get this guarantee — the
filesystem gives it to you if you ask correctly.

## 6. One state, two doors

The web app and the `incq` CLI edit the *same files*. Neither is authoritative
over the other; the files are. This means you can work from the terminal, from a
script, or from the browser interchangeably, and never reconcile two stores.

## 7. Project is the axis; adding one is data, not code

Everything is namespaced by project. Switching projects re-points every surface
and can't bleed state, because each project is physically its own folder. Adding
a project is a data change (GUI modal / `incq project add` / HTTP POST) — never a
code change. The chassis is generic; the projects are content.

## 8. Borrow openly, mark the borrow

Ideas move between projects on purpose — but a borrowed idea is tagged
`cross-pollination-candidate` until it's proven in its new home. Cross-pollination
is encouraged *and* tracked, so an unproven import is never mistaken for a proven
feature.

## 9. Keep the lineage visible

The system Inquisitor evolved from (EMA) is tracked *inside* Inquisitor as a
donor project. The origin (Wilson's planning-assistant) is tracked as a project
too. Nothing about where the tool came from is hidden; the history is a citizen
of the present.

## 10. Less machinery, not less rigor

The whole bet: you can drop the daemon, the record store, the multi-host
machinery — and *increase* discipline, because the discipline lives in the
practice (reasoning, tiers, client-safety) not in the infrastructure. Lighter
system, stricter habits.

---

> **The doctrine in one line:** record every decision with its reasoning, tier
> every claim by how proven it is, keep it all in plain auditable files, and
> never tell a client something is true at a higher tier than it actually is.
