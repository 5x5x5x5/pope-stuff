# Vatican Museums Self-Guided Tour — Build Spec

This is a spec for **Claude Code** to build a static, offline-first, self-guided
tour app for the Vatican Museums. The user stands in a room, reads the
description, sees what rooms they can move to next, and taps to navigate.

## Context

The Vatican Museums are a complex of ~22 collections linked by ~7 km of
galleries. The standard route is enforced **one-way** from the Gallery of Maps
onward (Raphael Rooms → Sistine Chapel). Before that, there is genuine branching
— visitors can choose to hit the Pinacoteca first, skip the Egyptian Museum, do
the Braccio Nuovo or not, etc.

This means the navigation model is a **directed graph with a dominant spine**,
not a simple linked list.

## Data honesty

The seed `data/rooms.yaml` was produced from general knowledge + the official
Vatican Museums visitor map PDF. Adjacency is encoded at three confidence tiers
on each edge (`confidence: high | medium | low`). Before shipping:

- **Never render a `low`-confidence edge as a hard navigation instruction.**
  Present it as "likely connects to…" or behind a visible "unverified" flag.
- The in-collection room sequencing for the **Egyptian Museum (Rooms I–IX)**,
  **Etruscan Museum (~22 rooms)**, and **Pinacoteca (Rooms I–XVIII)** is
  approximate. The official Vatican floor plan is the source of truth; a
  contributor with an on-site visit should reconcile.
- The main one-way spine (Cortile della Pigna → Chiaramonti → Pio-Clementino →
  upper floor → Maps → Raphael → Sistine) is `high` confidence.

If you add content, do not silently upgrade confidence tiers. That's the one
rule that keeps this useful rather than fabricated.

## Tech stack

Opinionated, because this stays small:

- **Python 3.12+, managed by `uv`** (Astral toolchain per project conventions).
- `ruff` for lint/format. Type hints throughout. Prefer pure functions.
- **Jinja2** for HTML templating. **No framework.** A single `build.py` that
  reads `data/rooms.yaml` and writes static HTML/CSS/JS to `dist/`.
- Output is a **Progressive Web App** — service worker + web app manifest so
  visitors can install it and use it offline (Vatican wifi is unreliable; once
  inside, most visitors lose signal).
- Styling: Tailwind via CDN script is fine for MVP; no build step for CSS.
- Client JS: vanilla, minimal. No framework. The whole app should work with JS
  disabled (links are just anchor tags to sibling HTML pages).

Reject any suggestion to add React, a bundler, or a database. The content is
static; the graph is ~80 nodes; there is no state worth persisting beyond
`localStorage` for "bookmarks" and "visited" flags.

## Directory layout

```
vatican-tour/
├── CLAUDE.md                  # this file
├── README.md                  # human-facing project overview
├── pyproject.toml             # uv + ruff config
├── build.py                   # YAML → static site
├── validate.py                # graph + content validation
├── data/
│   ├── rooms.yaml             # room nodes + edges
│   └── schema.md              # data model documentation
├── templates/
│   ├── base.html.j2
│   ├── room.html.j2
│   ├── index.html.j2          # start / orientation page
│   └── map.html.j2            # optional: collection-level overview
├── static/
│   ├── app.css                # any custom CSS beyond Tailwind
│   ├── app.js                 # bookmarks, visited tracking, "where am I"
│   └── sw.js                  # service worker for offline
├── reference/
│   └── walkthrough.md         # the source content (copy of your walkthrough)
└── dist/                      # build output, gitignored
```

## The data model (summary — see `data/schema.md` for full detail)

```yaml
rooms:
  - id: string              # kebab-case, stable
    name: string
    name_it: string         # Italian, optional
    collection: enum        # one of the 22 collection slugs
    floor: enum             # "1F" | "2F" | "basement" | "courtyard"
    description: string     # Markdown, 2–4 paragraphs
    highlights:
      - work: string
        artist: string      # optional
        year: string        # optional
        note: string
    visit_time_min: int
    crowd_level: enum       # low | medium | high | extreme
    photo_allowed: bool
    accessibility: string   # lift access, step-only, etc.
    entry_notes: string     # e.g., "reservation required"
    edges:
      - to: room_id
        type: enum          # forward | branch | return | shortcut | one_way_exit
        label: string       # user-facing link text
        confidence: enum    # high | medium | low
        note: string        # optional rationale, e.g., "via Simonetti Staircase"

collections:
  - id: string
    name: string
    floor: string
    visit_time_min: int
    summary: string

metadata:
  main_spine: [room_id, ...]   # canonical one-way flow
  branch_points: [room_id, ...]
  last_updated: iso8601
  source_confidence_notes: string
```

## Tasks for Claude Code

Complete these in order. Each should work standalone (commit-able).

### Task 1 — Project scaffolding

1. `uv init`; configure `pyproject.toml` with dependencies: `jinja2`, `pyyaml`,
   `markdown-it-py` (for markdown rendering in descriptions), `rich` (dev
   ergonomics), `pytest`. Dev deps: `ruff`, `pytest`.
2. `.gitignore`: `dist/`, `.venv/`, `__pycache__/`, `.ruff_cache/`.
3. Write `README.md` (see below for content).
4. Keep `walkthrough.md` in `reference/` — the source content for expanding
   room descriptions.

### Task 2 — Schema + validation (do this before `build.py`)

Write `data/schema.md` documenting every field.

Write `validate.py` that:

- Loads `data/rooms.yaml`; fails on schema violations with useful errors.
- **Graph checks:**
  - Every `edge.to` references an existing `room.id`.
  - The `main_spine` is a valid path (every consecutive pair is an edge with
    `type in {forward, one_way_exit}`).
  - No orphan rooms (every room is reachable from `entrance_atrium`).
  - No room has zero outbound edges unless it's explicitly marked as a
    terminal (the Sistine Chapel's exits to St. Peter's or back through the
    library).
- **Content checks:**
  - Every room has a non-empty `description` (warn on <100 chars).
  - No edge has `confidence: high` unless it's on the main spine or in a
    hard-coded allowlist (all Pio-Clementino transitions and Raphael Rooms
    sequence).
- Prints a summary: total rooms, edges by type, edges by confidence, any
  low-confidence edges that should be flagged in UI.

`validate.py` should run in CI and locally via `uv run validate`.

### Task 3 — The builder

`build.py`:

- Reads `data/rooms.yaml`.
- For each room, renders `templates/room.html.j2` → `dist/rooms/{id}.html`.
- Renders `dist/index.html` from `templates/index.html.j2` with a collection
  overview and "Start at entrance" CTA.
- Optionally renders `dist/map.html` showing the collection-level graph.
- Copies `static/` → `dist/static/`.
- Generates `dist/manifest.json` (PWA manifest) and `dist/sw.js` (service
  worker that caches all HTML + static on install).
- Emits `dist/rooms.json` — a flattened graph for the client JS to use for
  search and "nearest room" features.

Prefer pure functions: `load_rooms(path) -> list[Room]`,
`render_room(room, all_rooms) -> str`, `build(output_dir) -> None`.

Use dataclasses or Pydantic (pick one and stay consistent) for the Room model.
Pydantic is overkill but gives you free validation. Dataclasses + the separate
`validate.py` is probably cleaner.

### Task 4 — Room page template

Each `dist/rooms/{id}.html` should present, in order:

1. **Header** — collection, floor, room name (+ Italian name).
2. **Crowd + time badge** — e.g., "extreme crowd · ~15 min".
3. **Description** — the prose.
4. **Highlights** — a compact list of key works with 1–2 lines each.
5. **"Where to next"** — buttons grouped by edge type:
   - **Continue** (forward edges): primary button style.
   - **Detour** (branch edges): secondary.
   - **Go back** (return edges): muted tertiary, only if present.
   - **Shortcut** (shortcut edges): with a subtle icon.
   - Each edge shows its label and, if `confidence != high`, a small
     "unverified — ask a guard" caption.
6. **Footer** — "I'm somewhere else" (→ collection picker), "Bookmark this
   room", "Mark visited".

Mobile-first. Large tap targets. High contrast. No autoplay anything.

### Task 5 — Client state (vanilla JS)

`static/app.js`:

- `visited: Set<room_id>` in `localStorage`; visually mark visited rooms in any
  list view.
- `bookmarks: Set<room_id>` same.
- A bottom-sheet "Where am I?" that lets the user search rooms by name and jump
  to that room's page if they got lost.
- No analytics, no network calls beyond the initial page load.

### Task 6 — PWA / offline

- `sw.js` with cache-first strategy for all same-origin assets.
- `manifest.json` with a sensible name, icons (placeholder SVG is fine for
  MVP), `display: standalone`, `start_url: /`, theme color.
- The first visit caches the full site; after that, no network needed.

### Task 7 — Tests

`tests/test_validate.py` — load a known-good fixture and an intentionally-broken
one, assert validator behavior.

`tests/test_build.py` — run the build into a tempdir, assert every room's HTML
exists, assert internal links resolve.

## Style notes for generated UI

- No cute tour-guide anthropomorphism. No "Hi, I'm Raffa the Raphael!".
- Respectful, information-dense prose. The user is an adult who walked into the
  Vatican Museums; they can handle a complete sentence.
- If a work is unmissable (Laocoön, *School of Athens*, ceiling of the Sistine),
  lead with what to look at first and why — don't bury the lede in historical
  preamble.
- Length: room descriptions should be ~80–250 words in the primary card, with a
  "read more" expand for longer context where it exists in `walkthrough.md`.

## What NOT to do

- Don't add login, accounts, or user profiles.
- Don't add a backend. This is a static site.
- Don't add a map image of the Vatican unless you can license one cleanly.
  A diagram of the collection-level graph (SVG, hand-built) is fine.
- Don't make up adjacencies you can't justify from the source.
- Don't translate the UI to other languages yet. Ship English-only, design
  for i18n (i.e., don't hardcode strings in templates without a `_()` seam).

## Ship criteria

- `uv run validate` passes.
- `uv run pytest` passes.
- `uv run python build.py && python -m http.server --directory dist 8000` serves
  a working tour.
- Open on a phone, turn off wifi, still works.
- All `confidence: low` edges visibly marked in the UI.

---

## Notes from Task 1 scaffolding (2026-04-24)

Task 1 is committed on main at the initial scaffolding commit. The repo name
is `pope-stuff` per the project's opening line (the spec's `vatican-tour/`
directory-layout block refers to the repo root; this repo is named `pope-stuff`
on GitHub but lays out the same way internally).

Three documents are **forthcoming** and block further progress:

- `data/rooms.yaml` — the graph seed
- `data/schema.md` — full schema documentation (needed before `validate.py`)
- `README.md` — project overview (Task 1 step 3 points to it; content not yet provided)

A fourth document, `reference/walkthrough.md`, is mentioned in Task 1 step 4 as
source content — also not yet provided.

### Invocation note

The spec mixes `uv run validate` (implies installed entry point) with
`uv run python build.py` (direct invocation). This repo uses
`[tool.uv] package = false` — an uv application, not an installable package —
so the correct forms are:

- `uv run python validate.py`
- `uv run python build.py`
- `uv run pytest`

If the spec's `uv run validate` form is required in CI, adding a proper
`[build-system]` + `[project.scripts]` block would restore it. Deferred.

### Deviations from spec to note

- Pytest appears in both the main-deps list (Task 1 step 1) and the dev-deps
  list (same step). Installed under dev deps only.
- `rich` is called "dev ergonomics" in the spec but listed as a main dep.
  Installed under dev deps.
