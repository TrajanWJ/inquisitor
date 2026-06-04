# 01 · What Inquisitor is

Inquisitor (stylized **Incquisitor** on its own surfaces) is a single chassis
that does four jobs for a project at once:

1. **Track decisions** — turn open questions into answered decisions that keep
   their reasoning, alternatives, and risk.
2. **Run a lab** — hold competing variants (threads × three options) and
   remember which one each project picked.
3. **Hold a situation + library** — the current operating picture and an index
   of evidence/assets, each item tiered by how proven it is.
4. **Capture feedback safely** — a client-facing review loop that defaults to
   language you can actually stand behind.

The unifying axis is the **project**. Everything is namespaced by project, and a
single picker swaps the whole surface from one project's reality to another's.

## Shape

- **Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind v4,
  framer-motion. Dev server on **port 3030**; `/` redirects to `/lab`.
- **Storage:** file-backed atomic JSON under `data/` (temp-file write + rename,
  so a crash never leaves a half-written record). No database, no daemon, no
  server of record.
- **Two front doors, one state:** the web app and the `incq` CLI read and write
  the *same files*. Anything you do in the GUI is visible to the CLI and vice
  versa.

## Surfaces

| Route          | What it is                                                  |
|----------------|-------------------------------------------------------------|
| `/lab`         | Workbench landing — every variant thread as a card          |
| `/lab/<t>`     | Thread index — signal tiles + three option cards            |
| `/incquisitor` | Decision queue — a three-column workbench                   |
| `/situation`   | Project posture and operating tiles                         |
| `/library`     | Project artifact / asset / evidence index                   |
| `/feedback`    | Target-based comment capture                                |
| `/proof`,`/studio`,`/brief` | Room sections for presentation/proof work      |

Three **floating pickers** are mounted on every page (in `app/layout.tsx`):

- **bottom-left — Project picker** (the global context axis): rich popover, every
  project with its accent block, kicker, and status pip.
- **bottom-center — Page picker:** a tab bar of lab + every thread.
- **bottom-right — Reserved slot:** a dashed placeholder. The third dimension is
  intentionally visible but unbound — a design statement that the system expects
  to grow one more axis later.

## The CLI (`incq`)

`incq` is a *no-HTTP* CLI — it doesn't talk to the running web app, it edits the
same files directly, so the terminal and browser are always consistent.

```bash
incq                      # short status of the current project
incq next                 # the next open question
incq answer <q> <opt>     # record a decision (single / --multi / --text / --priority)
incq note <q> "..."       # attach reasoning
incq project set <slug>   # switch the global project context
incq lab pick <thread> 2  # choose a variant for the current project
incq export               # markdown snapshot of the whole decision set
```

Project context resolves in this order: `--project` flag →
`INCQUISITOR_PROJECT` env → `currentProjectId` in `data/projects/index.json`.

## The mental model in one sentence

> A project is a folder of plain JSON; Inquisitor is the lens that turns that
> folder into a decision queue, a variant lab, an evidence library, and a
> client-safe room — and the CLI and the web are just two windows onto the same
> folder.

See [`03-anatomy-of-the-room.md`](./03-anatomy-of-the-room.md) for the full
structure, and [`04-evolution-from-ema.md`](./04-evolution-from-ema.md) for why
"plain JSON, no daemon" is the whole point.
