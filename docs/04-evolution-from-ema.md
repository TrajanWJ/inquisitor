# 04 · The evolution from EMA

This is the part of the story the `context` branch exists for.

Inquisitor is not a replacement for EMA. It is the **simpler, safer evolution of
one part of EMA** — the decision-tracking / cockpit / presentation surface —
lifted out of a heavyweight daemon and set down on plain files.

## What EMA is

[EMA](https://github.com/TrajanWJ/EMA-CENTRAL-EVERYTHING) is an agent-workspace
runtime: a **Gleam / BEAM** core with a **Tauri** desktop shell, fronted by a CLI
(`ema`). It is the ambitious, everything-in-one-graph system. Its model:

- A **long-running daemon** owns the source of truth (a `beam.smp` process
  listening on a local port). State lives *inside* the daemon's record store.
- A rich **task-layer vocabulary**: `campaign`, `mission`, `lane`, `queue`,
  `responsibility`, `problem`, `solution`, `execution`, `dependency`,
  `vcalendar`, `checkup`, `handoff` — a whole operating graph below org → space →
  project.
- A **cockpit** vApp (absorbed from an earlier "current-work-tracker") that is
  the human-facing "what should I do now?" surface.
- Operational weight to match: multi-host conflict policy, BIP39 recovery,
  transport/auth layers, daemon audits, drift correction reports.

EMA is powerful. It is also a lot of machine to keep alive, and a lot of trust
to place in a single privileged process that owns everything.

## The 2026-05-18 pivot

On **2026-05-18**, EMA was marked **donor** — retired from new work but preserved
as reference for ideas, contracts, and design tokens. The same day,
**Execudeck** was created as a `record-only` "new lightweight state layer" to
*replace the EMA cockpit / project-manager role*.

That pivot split EMA's responsibilities into lighter pieces:

```
                    EMA (daemon, everything-in-one-graph)
                                  │  pivot 2026-05-18
            ┌─────────────────────┼──────────────────────┐
       Execudeck                                    Inquisitor
   (durable state layer,                    (decision queue + lab +
    record-only)                             client-safe presentation room)
```

**Execudeck** took the *durable state store* role. **Inquisitor** — extracted
from Wilson six days later, on 2026-05-24 — grew into the *decision, lab, and
presentation* role. Both are file-first and daemon-free.

## What Inquisitor kept from EMA

The lineage is explicit in the code, not just in spirit:

- **The project-record convention.** `lib/projects/types.ts` says, in a comment,
  that the `Project` type "mirrors the EMA/execudeck frontmatter convention from
  `~/Desktop/Projects/<name>/project.md` so an Incquisitor project record stays
  readable alongside the user's existing project records." Same `status`,
  `kicker`, `brief`, `code`, `remote`, `plan`, `refs` fields.
- **The project-as-context idea.** EMA scopes work to org → space → project.
  Inquisitor keeps the *project* axis and drops the layers above it.
- **A CLI + GUI over one state.** EMA has `ema`; Inquisitor has `incq`. The
  shape ("a terminal and a window onto the same records") is inherited.
- **EMA itself, as a citizen.** EMA is tracked *inside* Inquisitor as a `donor`
  project — dark "agent ops room" theme and all — so the donor lives on as a
  first-class record in the thing that succeeded it.

## What Inquisitor dropped — and why that's safer

This is the whole thesis. Each thing removed is a class of risk removed.

| EMA had…                              | Inquisitor has…                          | Why it's safer |
|---------------------------------------|------------------------------------------|----------------|
| A long-running privileged **daemon** on a port | **No daemon.** The web app is optional; the CLI edits files directly | Nothing is always-on and listening; nothing privileged owns your data |
| A **BEAM record store** (opaque to normal tools) | **Plain JSON files** under `data/projects/<slug>/` | You can `cat`, `diff`, `grep`, and `git` your state — the audit trail *is* the storage format |
| Daemon-mediated writes | **Atomic file writes** (temp-file + rename) | A crash can't leave a half-written record; no transactional daemon needed to guarantee it |
| Multi-host conflict policy, BIP39 recovery, transport/auth | none of it | Less to secure, less to recover, less to get wrong |
| One graph holding everything (org/space/project/lane/queue/…) | **One project = one folder of files** | Per-project isolation is physical; switching projects can't bleed state |
| "What should I do now?" across an entire operating graph | A focused **decision queue + lab + room** per project | Smaller surface, smaller blast radius, easier to reason about |

And one thing Inquisitor *added* that EMA never needed, because EMA was internal:
**client-safety**. The evidence tiers and client-safe-claim mapping (see
[`03-anatomy-of-the-room.md`](./03-anatomy-of-the-room.md)) exist because
Inquisitor's rooms get shown to clients. "Safe" in Inquisitor means two things at
once: **operationally safe** (no daemon, atomic files, auditable) and
**reputationally safe** (you can't accidentally tell a client something ships
when it doesn't).

## The summary line

> EMA asked: *can one daemon own the entire operating graph?*
> Inquisitor asks: *what's the least machinery that still keeps every decision
> auditable and every claim honest?* — and answers it with a folder of JSON, a
> small Next.js app, and a CLI that shares its state.

It's not the whole of EMA. It's the part you reach for every day — the decisions
and the proof — rebuilt to be light enough to trust and small enough to leave
running unattended.

See [`05-cross-project-usage.md`](./05-cross-project-usage.md) for how this plays
out across the actual projects, and [`../TIMELINE.md`](../TIMELINE.md) for dates.
