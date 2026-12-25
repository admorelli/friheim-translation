# Friheim Translation — agent guide

English translation data for kRO Renewal, forked from ROenglishRE
(llchrisll's fan translation project): translated item/skill/texture text,
Lua table entries and addons under `Translation/`, `Additions/`, `Addons/`,
with helper tools under `Tools/`. Friheim is a free, no-pay-to-win Ragnarok
Online Renewal server family (Pure 1–5x, Swift 6–20x, Storm 50–100x; first
server: Midgard Pure; PACKETVER 20220406).

## Boundaries

Belongs here: translation content and its small conversion/checking tools —
the English strings/tables the client displays, Friheim-specific wording
overrides (clearly separated, see below), and addon data that is pure text.

Does not belong here:

- Official game data: `data.grf`/`rdata.grf`, BGM, official textures/sprites
  or extracted client files are player-supplied and **never committed** to
  any Friheim repo. Translated *text* is this repo; the official assets it
  labels are not. Do not commit `official_data.grf`/`kro_data.grf` or other
  prebuilt GRFs here either — delivery is the launcher's pinned-download job.
- Client/server/launcher code → `friheim-client`, `friheim-server`,
  `friheim-launcher`; GRF/SPR/ACT tooling → `friheim-tools`; branding/config
  templates → `friheim-assets`.
- Gameplay decisions: a translation must never change what an item/skill
  *does*. Rates, prices, limits and rules live on the authoritative server;
  if text and server behaviour disagree, fix the text (or flag the server
  bug) — never encode a rule change as a "translation".
- Version locking lives in the umbrella repo `admorelli/friheim`
  (`versions.lock.json` pins this repo's commit); translation updates ship
  by bumping that lock, not by floating on branch head.

## Content layers instead of code layers

Project-wide layering is Presentation → BLL → DML; here it is content
discipline:

- **Presentation content** — the strings/tables players read
  (`Translation/Renewal`, `Pre-Renewal`, `Compatibility`): accurate, consistent
  terminology, correct encoding/placeholders. This is the only layer most
  changes should touch.
- **BLL-equivalent decisions** — terminology and naming policy (item/skill/
  map names, Friheim feature names like Auction House/teleporter): decide
  once, apply everywhere, record the decision; do not let each file invent
  its own term. No gameplay rules hide in this layer.
- **DML-equivalent mechanics** — file formats, Lua table structure, encoding
  conversion, the `Tools/` generators: mechanics only, no wording decisions
  and no UI. A tool change must not silently rewrite translated content.

Dependencies point one way: tools process content; content never depends on
a specific tool's quirks. Support scripts stay separate and reusable.

## YAGNI over upstream ROenglishRE

- Keep the fork diff minimal and easy to rebase/merge from upstream: prefer
  Friheim overrides in clearly marked files/addons over editing upstream
  translation files in place. Every in-place edit is a future merge conflict
  — justify it.
- Follow upstream structure and conventions (Renewal first; source priority
  kRO → jRO → iRO → … as upstream documents). Do not reorganise folders,
  rename files or reformat tables wholesale.
- No speculative translation of content Friheim does not ship yet; translate
  what the locked client/server actually displays.
- Reuse upstream tooling before writing new converters; a new tool only for
  a repeated, real need, kept small and documented.

## Good practice

- Preserve placeholders, colour codes, line breaks and encoding exactly;
  a broken format string is a client bug, not a typo.
- Consistent terminology across items/skills/NPC text; search before
  introducing a new rendering of an existing term.
- Small focused commits (one area/feature per commit); no secrets, no game
  data, no generated GRFs in git. Check `git status` before committing —
  tools here like to emit files.

## Verification

There is no build; verify content mechanically and in the client:

```bash
git status --short        # only intended text/tool changes, no GRFs/data
git diff --stat           # scope matches the stated change
```

Then load the changed tables in the Friheim client against the local server
(umbrella Compose stack) and eyeball the affected windows/NPC text; check
for missing-string fallbacks, broken placeholders and encoding mojibake.
Record progress in `TODO.md`/project `PROGRESS.md`; on long tasks report
status roughly every 5 minutes. Do not push unless explicitly asked.

## Future work: shared AI harness (APM) — not yet

Planned, not implemented: a shared AI-agent harness for all Friheim repos
via APM (Microsoft Agent Package Manager), proposed repo
`admorelli/friheim-harness` (`.apm/{skills,instructions,agents,prompts,hooks}/`,
`apm.yml` + `apm.lock.yaml` per repo, `apm install --frozen`). Until then
this `AGENTS.md` is the source of truth; do not create that repo or install
APM unless explicitly asked. Tracked in the umbrella `TODO.md`.
