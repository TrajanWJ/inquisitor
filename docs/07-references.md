# 07 · References

Pointers into the source material this documentation is grounded in. Paths are
relative to `~/Desktop/` on the author's workspace; they are recorded here as
provenance, not as links you can follow from the public repo.

## The product (running tree)

```
build/incquisitor-active/
  README.md                         # canonical product README (surfaces, CLI, projects, lineage)
  AGENTS.md                         # agent guide (proslync focus, current work)
  app/layout.tsx                    # mounts ProjectProvider + the 3 floating pickers
  app/{lab,incquisitor,situation,library,feedback,proof,studio,brief}/...
  lib/projects/types.ts             # Project type — "mirrors the EMA frontmatter convention"
  lib/projects/seed.ts              # seeded projects: incquisitor / ema / execudeck
  lib/room/types.ts                 # room section types
  components/lab/_shell/lab-registry.ts   # threads × 3 options
  components/room/project-rooms/    # per-project room overrides (e.g. wilson)
  cli/incq.ts                       # the no-HTTP CLI entry
  prompts/new-project.md            # reusable "add a project" prompt
  data/projects/index.json          # projects + currentProjectId (gitignored at rest)
  data/projects/<slug>/incquisitor.json   # per-project decision store
  data/projects/<slug>/lab.json            # per-project lab variants
```

## The origin (seed)

```
clients/wilson/wilson-premier-website-active/
  app/wpp-may-lab/planning-assistant/page.tsx   # ~41k single-file origin tool
  data/planning-assistant.json                  # the original decision store
  data/planning-assistant.round-1-archive.json  # an archived round
```

## The canonical room expression

```
clients/proslync/proslync-presentation-assets-final-active/apps/master-planning-site/
  src/components/proslync-inquisitor-room.tsx   # "Incquisitor Room" — full section structure
  src/lib/types.ts                              # EvidenceTier, ArtifactType, ClientSafeClaim, ...
  src/lib/proslync-room-data.ts                 # situation / questions / decisions / labs / library
  src/lib/artifacts.ts                          # frontmattered markdown artifact read/write
```

## The system it evolved from

```
Active builds/EMA-0.0.6/                         # EMA runtime (Gleam/BEAM + Tauri)
Active builds/EMA-0.0.6/docs/decisions/2026-05-07-cwt-absorbed-by-ema.md
Active builds/EMA-0.0.6/docs/decisions/2026-05-18-*                      # pivot-era ADRs
Projects/EMA/project.md                          # EMA project record
```

EMA public remote: `https://github.com/TrajanWJ/EMA-CENTRAL-EVERYTHING`

## Related siblings

- **Execudeck** — `Projects/execudeck/project.md`, harness at
  `Active builds/pi-ema-harness/`. The record-only state layer from the same
  2026-05-18 pivot.

---

## Evidence tiers for this documentation

Applying Inquisitor's own discipline to its own story:

| Claim                                                            | Tier                       |
|-----------------------------------------------------------------|----------------------------|
| Surfaces, CLI, storage model, project chassis                   | `proven-in-app` (read from product source) |
| Origin = Wilson planning-assistant, extracted 2026-05-24        | `present-in-static-build` (README "Lineage" + file dates) |
| Extended 2026-05-25 with lab shell / pickers / per-project state | `present-in-static-build` (README "Lineage") |
| EMA pivot dates (created 04-29, donor 05-18); Execudeck split   | `source-requirement` (project records in `index.json`) |
| Evidence-tier + client-safe doctrine                            | `product-doctrine` (proslync room types + this doc) |
| "Simpler, safer evolution of EMA" framing                       | `product-doctrine` (synthesis of the above) |

Nothing here is tier-inflated: where a claim is interpretation rather than
verified fact, it is marked `product-doctrine`, not `proven-in-app`.
