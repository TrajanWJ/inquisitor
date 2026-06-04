# 05 · Cross-project usage

The strongest evidence that Inquisitor is a *chassis* and not a one-off is that
it already carries five real projects, each using a different slice of the
system. Inquisitor tracks them in `data/projects/index.json`; each has its own
folder of decisions, its own lab variants, and its own theme.

## proslync — the deepest use (presentation room)

**Status:** `active` · **Theme:** copper `#EB621A`, ledger pattern.

proslync is where Inquisitor's *presentation* and *client-safe* dimensions grew
up. It's used as an investor / meeting-prep **"Inquisitor Room"**: a single
private review surface that stages delivery proof, open questions, decision
history, variant labs, a proof library, and feedback capture — all polished
enough to show a client, all auditable underneath.

This is where the evidence-tier discipline is exercised hardest. proslync's room
data separates `proven-in-app` claims from `present-in-static-build` from
`source-requirement` from `blocked-unverified`, and maps each to client-safe
language. The commit history is wave after wave of **proof**: app screenshots,
recomposed cockpits, decisions logged with their reasoning and risk.

A standalone variant of this room also shipped inside the proslync
master-planning site as `ProslyncInquisitorRoom` — the section structure
(Situation → Questions → Decisions → Labs → Library → Feedback) is the canonical
expression of the room.

> Takeaway: proslync proves the **client-safe review room** flavor — Inquisitor
> as the thing you put in front of an investor without overclaiming.

## wilson-premier-real-estate — the origin, re-entered

**Status:** `active` · **Theme:** linen dossier, plain pattern.

This is where Inquisitor was born (the Wilson "Planning Assistant"), now re-added
as a *tracked project* for the Wilson Premier real-estate brand refresh — media,
copy voice, design theme, and token-system decisions. Its record explicitly
calls itself "the original Incquisitor source," and decisions logged here are
kept independent of the Wilson site's own `data/planning-assistant.json`.

> Takeaway: wilson proves the **decision-queue** flavor — the original job, now
> running as one project among many instead of one page inside a site.

## ema — the donor, preserved

**Status:** `donor` · **Theme:** dark "agent ops room," lime/gold accents.

EMA is tracked inside Inquisitor as a donor: retired from new work on
2026-05-18, preserved for ideas, contracts, and design tokens. Its record points
at the live build, the public remote, and its project atlas.

> Takeaway: the system Inquisitor evolved *from* is a first-class citizen *in*
> it. See [`04-evolution-from-ema.md`](./04-evolution-from-ema.md).

## execudeck — the record-only sibling

**Status:** `record-only` · **Theme:** state-ledger blue.

Execudeck is the other half of the EMA pivot — the lightweight durable state
layer that replaced EMA's cockpit/project-manager role. It has no app code of its
own (hence `record-only`); Inquisitor holds its record so the two halves of the
split stay visible side by side.

> Takeaway: Inquisitor and Execudeck are siblings from the same pivot —
> decisions/presentation vs. durable state.

## incquisitor — itself (dogfooding)

**Status:** `active` · **Theme:** parchment/oxblood decision lab.

Inquisitor tracks its own decisions. The first recorded decision in its own
store answers `scope-shape` with `audit` — the tool deciding what *it* should be,
inside itself. This is the clearest signal of the doctrine: if a decision is
worth making, it's worth recording in the same place, with the same reasoning,
under the same evidence tiers — even when the project is the tool.

---

## One chassis, five identities

| Project                      | Status        | Flavor it exercises        | Theme           |
|------------------------------|---------------|----------------------------|-----------------|
| proslync                     | active        | Client-safe review room    | copper / ledger |
| wilson-premier-real-estate   | active        | Decision queue (the origin)| linen dossier   |
| ema                          | donor         | Donor reference            | dark ops room   |
| execudeck                    | record-only   | Sibling state layer        | ledger blue     |
| incquisitor                  | active        | Dogfood / self-audit       | parchment/oxblood |

Same surfaces, same storage, same CLI — five different jobs, five different
looks, zero forks.
