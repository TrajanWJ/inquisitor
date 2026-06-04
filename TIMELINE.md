# Timeline

Dated lineage from EMA to Inquisitor. Dates are drawn from project records
(`data/projects/index.json`), the product README's "Lineage" note, and file
timestamps. See [`docs/07-references.md`](./docs/07-references.md) for sources
and evidence tiers.

```
2026-04-29  EMA created
              Gleam/BEAM + Tauri agent-workspace runtime. Daemon-owned record
              store; org → space → project → lane/queue/mission/... operating graph.

2026-05-07  current-work-tracker absorbed into EMA
              The cockpit "what should I do now?" surface folds into EMA web.

2026-05-18  THE PIVOT
              • EMA marked `donor` — retired from new work, preserved as reference.
              • Execudeck created (`record-only`) to take over the cockpit /
                project-manager / durable-state role as a lightweight layer.
              The everything-in-one-daemon model is set down; its jobs split into
              lighter, file-first pieces.

2026-05-24  Inquisitor extracted
              The Wilson Premier "Planning Assistant" (a ~41k single-file page +
              data/planning-assistant.json) is lifted into a standalone Next.js
              app: Incquisitor. Seeded with projects incquisitor / ema / execudeck.

2026-05-25  Inquisitor becomes a chassis
              • Full lab shell + variant threads.
              • Floating-pickers system, with Project as a global context axis.
              • Project-scoped persistence for every surface.
              • wilson-premier-real-estate re-added as a tracked project (the
                origin domain becomes a citizen of the tool it spawned).
              First self-decision recorded: `scope-shape → audit`.

2026-05-25→ proslync deepening (ongoing)
              The client-safe presentation "Inquisitor Room": proof cockpits,
              evidence-tiered library waves, decision history with reasoning and
              risk. Where the room's presentation + client-safety dimensions
              mature. Copper/ledger theme.
```

## The split, drawn

```
   2026-04-29                         2026-05-18 pivot                 2026-05-24/25
      EMA  ───────────────────────────────┬──────────────────────────────┐
   (daemon, one graph)                     │                              │
                                     Execudeck                       Inquisitor
                              (durable state, record-only)   (decisions + lab + room)
                                                                   ▲
                                                                   │ extracted from
                                                          Wilson "Planning Assistant"
```

EMA didn't die — it became a `donor` project tracked *inside* Inquisitor. The
two successors carry its load between them: Execudeck holds durable state,
Inquisitor holds decisions and presentation — both without a daemon.
