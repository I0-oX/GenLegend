# D&D — Gen Legend

Tools for Players and Dungeon Masters: generate Player Characters, NPCs, maps, and in time a companion for building worlds. The first public product is the Player Character generator.

The living handbook is [the Wiki](https://github.com/JulTob/GenLegend/wiki). 

Tickets (questae) live in `Documenta/Questae/` (new) and `Curia/Questae/` (older, being merged into Documenta). Decisions live in the Agora.

## Run

```bash
make run
```

`make setup` builds `.venv` from `requirements.txt` the first time (Python 3.10+, 3.14 recommended). `make dev` reloads on edits. The server is `app.main:app` (uvicorn); there is no other entry point.

## Prove

```bash
make smoke-player
```

Boot and generate seed 42. `make replay-player` proves a seeded request replays exactly; `make sweep-player` builds every Guild at levels 1 and 5 (`WIDE=1` builds every level, Species, Background and Specialization and renders every sheet, about nine minutes). The pre-push hook runs the smoke.

## Slab face

The Home generator face is a [slab](https://github.com/stencil-hq/slab) document: `app/slab/forge.slab` compiles to the web component in `app/static/slab/` plus its fonts in `app/static/fonts/`, all committed so no deploy builds anything. To change the face, edit the `.slab` and run `make slab` (pinned CLI, needs `bun`), then `make smoke-player`; `make slab-check` fails when the committed build drifts from the source. slab owns everything inside the element — layout, type, states — so there is no CSS for it beyond the `.forge-host` wrapper in `app/static/style.css`. Touch is handled in the document itself: `when coarse` (slab's `pointer: coarse` env ident) grows the picker rows from 38u to the 44u touch-target floor on phones and tablets, while a mouse desktop keeps the tight row. The chrome that would otherwise run past a phone edge — the header pills and the footer links — stacks under `when w<560`, the same breakpoint the pickers already use. `app/static/js/app.js` is the only seam: it feeds choices in and pushes the picks back as the `char_species` / `char_class` / `char_background` / `btn_gen_char` inputs the server al…

The look is a candle-lit grimoire. Home, the header, the footer and the reforge bar are the closed book: black-dyed vellum (`app/slab/vellum.slab` → `<gl-vellum>`), gold leaf for titles and tooling, bone ink, vermilion marks, oxblood wax for the one loud action, dark panels blind-tooled with a gilt double rule. The character sheet is ink on a parchment leaf (`app/slab/parchment.slab` → `<gl-parchment>`) laid on that dark table. `app.js` sets `body[data-view]` and `index.html` shows one ground per view; both grounds re-scatter their procedural mottle per load (the parchment from the character's hash). The faces are self-hosted OFL files in `app/static/fonts/` registered by `app.js` (`FONTS`): Grenze Gotisch for titles and scores, Alegreya SC for labels and ledger values, IM Fell English (roman and italic) for everything read. The candle's light on Home is the `.candle` layer in `app/static/site/index.html`, a compositor-only flicker that stops under `prefers-reduced-motion`.

## Icon credits

Sheet symbols — ability discs, stat chips, feature chips — are line art from [game-icons.net](https://game-icons.net) under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), served from `app/static/icons/` as provided by the Iconify `game-icons` collection (no glyph modified; attribution for the full set at <https://game-icons.net/about.html>). Emoji outside that table still render as text.

## One line: `main`

`origin/main` on GitHub is the product. There is no other remote branch. Local `main` tracks it and is never force-moved (Decree 0008).

Every piece of work is a questa branch, fast-forwarded into `main` when its gate passes:

```bash
git fetch origin
git worktree add ~/Desktop/DnD-session-<short> origin/main
cd ~/Desktop/DnD-session-<short>
git checkout -b questa/QST-####-short-slug
```

`make install-hooks` once per clone. Older lines from the 2026 recovery are local archive tags (`archive/*`, `salvage/*`, `safepoint/*`); they are evidence, not product, and are not pushed.

## Deploy

**Merging a pull request into `main` publishes the site.** That is the whole procedure. GitHub proves the code first, then deploys it. The change is live in about five minutes.

To republish without changing code: Actions → **Prove and Publish** → **Run workflow**, branch `main`.

### Vercel

Vercel is the second place the site can be published, alongside Cloud Run. It
runs the same `app.main:app`: FastAPI is a plain ASGI application, and Vercel's
Python runtime loads an ASGI app named `app` — which `app/main.py` defines.
`vercel.json` trims the bundle to what the app actually imports.

Connect the repository in the Vercel dashboard (Project Settings → Git) and
every push to `main` publishes, exactly as on Cloud Run. Nothing else to set:
the framework is detected from `requirements.txt`, and `.python-version`
(3.14) picks the interpreter.

To publish by hand from a checkout: `vercel deploy --prod`. To try a change
without publishing: `vercel dev`.

### Reading the result

Two jobs run. **Prove** checks every pull request and every push to `main`. **Publish** deploys, and only from `main`, and only once Prove is green.

A green tick means the robot finished, not that the site changed. Open `genlegend.eu` and look at the thing you changed. Hard-refresh (`Ctrl+Shift+R`) before believing the page is unchanged.

Publish showing **`skipped`** in grey is not a failure. It skips on every pull request, by design, because only `main` publishes. If it skips on a push to `main`, the three variables below are missing.

### The three variables

Settings → Secrets and variables → Actions → **Variables**. Variables, not Secrets: none of them is a password, and hiding them only makes the next failure harder to read.

| Name | Value |
| --- | --- |
| `GCP_PROJECT_ID` | `gen-legend` |
| `GCP_SERVICE_ACCOUNT` | `github-deployer@gen-legend.iam.gserviceaccount.com` |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `projects/1068852386499/locations/global/workloadIdentityPools/github/providers/github` |

Set once, on 21 September 2026, by `scripts/setup-github-deploy.sh`. **No key exists anywhere.** GitHub proves who it is, and Google answers with a token good for minutes — so there is nothing long-lived to leak. If the variables are ever lost, re-run that script from Cloud Shell; it is safe to repeat and prints them again.

### Deploying by hand

Only when GitHub cannot, or to test a build before it is committed:

```bash
gcloud run deploy gen-legends --source . --region us-central1 --allow-unauthenticated
```

**The service is `gen-legends`, with an s.** `genlegend.eu` maps to it, and to nothing else. Deploying to `gen-legend` builds fine and changes nothing a visitor sees, because it quietly creates a second service the domain does not point at.

`gen-legend`, without the s, is the Google Cloud *project* — the box that holds the service, the billing and the permissions. Both names are correct, one layer apart. The service URL spells the nesting out: `gen-legends-1068852386499.us-central1.run.app` is the service, then the project's number. The `s` is a plural somebody typed in 2023, not an abbreviation for anything.

`--source .` uploads the working directory as it stands, not the last commit, so deploy from a clean checkout of `main` or you ship whatever you were editing. The GitHub route has no such trap: it always deploys the commit.

If the deploy stops on `Missing required argument [--clear-base-image]`, the service is still set to let Cloud Run manage a base image for it, which a Dockerfile build cannot do. Add `--clear-base-image` once; the setting stays cleared.

### Container

```bash
docker build --build-arg BUILD_SHA=$(git rev-parse --short HEAD) -t gen-legends .
docker run -p 8080:8080 gen-legends
```

Cloud Run builds this same Dockerfile.

### A pause button, if you ever want one

By default `main` publishes by itself. To make it wait for your word instead: Settings → Environments → New environment, named exactly `production`, then tick **Required reviewers** and add yourself. Publish then stops and emails you until you approve. Untick to go back to automatic.
