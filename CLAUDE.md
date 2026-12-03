# CLAUDE.md — agent guide for owreference

Successor to the [Old World Reference Spreadsheet](Old%20World%20Reference%20Spreadsheet.xlsx) (alcaras's). Astro static site, dark-mode, replicating the 40 sheet tabs as XML-canonical pages that auto-update each patch.

**Live:** https://alcaras.github.io/owreference/ · **Source:** https://github.com/alcaras/owreference

---

## The core idea

The game ships its own data as XML at `~/Library/Application Support/Steam/steamapps/common/Old World/Reference/XML/Infos/`. We **sync from there each patch**, parse, and render. The site is a deterministic projection of the game's own files.

Every fact in the site should be **derivable from XML**. The legacy spreadsheet is a starting point for layout intent, not a data source. We do keep a small `src/data/annotations/*.yaml` layer for content the XML doesn't express cleanly (or until the humanizer covers it), but **prefer XML when both are available**.

---

## Pipeline

`make patch` runs the whole pipeline:

```
make sync       scripts/sync_patch.sh     → rsync Steam's Reference/ → ./reference/
make art        scripts/extract_art.py    → pinacotheca-style sprite pull → public/img/{crests,yields,resources,techs,specialists,families,tribes,archetypes}/
make data       scripts/build_*.py (40+, see Makefile data: target) → src/data/*.json
                scripts/build_entities.py → registry of entities + alias index → src/data/entities.json
                scripts/build_backlinks.py→ src/data/backlinks.json
make audit      scripts/audit_coverage.py → HARD GATE: any XML effect field the game
                                            renders but we drop fails the pipeline
                scripts/verify_source_constants.py → warns when watched game-source
                                            functions changed (hand-curated constants)
make changelog  scripts/changelog.py      → diffs EVERY src/data/*.json vs snapshot → CHANGELOG.md
make build      npx astro build           → dist/
make check      scripts/check_links.py    → no broken internal links / unresolved <Term>s
make contrast   scripts/audit_contrast.mjs→ WCAG AA text contrast on the built site (headless Chrome)
```

**Windows** (patch 1.0.85750 ran there): no `make`/`rsync` in Git Bash. Mirror
`<Steam>/steamapps/common/Old World/Reference/{XML,Source,Graphics}` with `robocopy /MIR`,
write `data/patch.json` from `appmanifest_597180.acf` by hand (first copy
`reference/Source` to `reference/Source.prev` with a `BUILD` file, as the script does), and run each `$(PYTHON)`
line of a Makefile target with `~/.venvs/owreference/Scripts/python.exe`, stdin closed
(`</dev/null`) and `PYTHONUTF8=1` (the default cp1252 codec breaks bare `read_text()`).
`extract_art.py` finds `OldWorld_Data/`. Set `git config core.fileMode false` (the Mac
checkout's 755 bits otherwise mark every XML modified). The Mac lockfile lacks
`@rollup/rollup-win32-x64-msvc`: `npm install --no-save` it at the installed rollup version.

Setup: `make install`. Python runs from a uv venv at `~/.venvs/owreference` (pinned
3.14, `requirements.txt`) that the Makefile picks up as `$(PYTHON)`; a Homebrew Python
upgrade once stripped PyYAML from bare `python3`, and `build_data.py` then silently
dropped the yaml bonuses. The repo lives in Dropbox, so `scripts/dropbox_ignore.sh`
(run by `make install` / `make build`) flags `node_modules`, `dist` and `.astro` as
not synced; a synced `node_modules` fills with "foo 2" conflict copies.

Per-patch flow: `make patch` (= sync art data audit changelog build check) → review CHANGELOG → `git push` → GH Actions deploys. New `build_*.py` outputs join the changelog automatically; new XML fields trip the audit until handled.

---

## File layout

```
reference/XML/Infos/*.xml            # synced from Steam install, DO NOT hand-edit
scripts/
  humanize.py                        # XML effect tree → human strings (curated phrasing)
  effects.py                         # registry-driven completeness backstop (see below)
  terrain_groups.py                  # terrainTarget.xml reader: the named terrain
                                     #   groups every TerrainValid/TerrainInvalid
                                     #   names (label + /terrain anchor slug)
  data/helptext_registry.json        # extracted from game source HelpText.*.cs:
                                     #   every field the game renders + its TEXT template
  audit_coverage.py                  # patch tripwire: populated vs renderable vs handled
  verify_source_constants.py         # hashes watched game-source functions (drift alarm)
  check_links.py                     # post-build link + unresolved-<Term> check
  build_data.py                      # XML+humanizer → src/data/nations.json
  build_*.py                         # one per dataset/tab (40+, registered in Makefile)
  build_entities.py                  # entity registry + alias index
  build_backlinks.py                 # backlinks PKM-graph
  extract_art.py                     # UnityPy Sprite extraction
  sync_patch.sh                      # rsync from Steam install
  changelog.py                       # diffs ALL generated JSON vs last snapshot
src/
  data/
    nations.json, entities.json, backlinks.json   # generated
    annotations/nations.yaml                       # legacy curation (declining over time)
    tabs.ts                                        # catalog of all 30 tabs
  pages/
    nations.astro                    # flagship — the design reference
    index.astro                      # tab index
    [slug].astro                     # generic placeholder for unbuilt tabs
    yields/[slug].astro              # yield/concept detail page with backlinks
  components/
    Term.astro                       # linked entity reference (icon + name)
    LinkedText.astro                 # auto-link known aliases in free text
  layouts/Base.astro                 # site shell (hdr, foot, page-meta)
  lib/entities.ts                    # runtime helpers around entities.json
  styles/
    theme.css                        # tokens + table styles
    nation-tokens.css                # generated: per-nation CSS vars
public/img/                          # extracted game art, committed for GH Pages
data/
  patch.json                         # current build tag + sync timestamp
  snapshots/{version}/               # JSON snapshots for changelog diffing
from-design/                         # design-pass references (do not import)
```

---

## Design rules (LOAD-BEARING — don't drift)

These came from the user, the design pass, and iteration. Don't relitigate:

1. **Dark mode only.** Base `#0e0f12`, gold accent `#c9a04a`, parchment-tone UI. No light mode.
2. **In-game colors only.** Pull hex from `color.xml`. Don't invent palette colors.
3. **Cells colored by what they GIVE (yield).** Bonus/shrine cells get `.yield-{key}` classes via `classifyYield(text)`. The nation color shows only in the column header strip, not as cell bg.
4. **Cell layout:** full background fill, 25% black scrim for readability. Refined+micro density variant (only — drop Comfy/Tight from the design prototype).
5. **No all-caps anywhere** except mono labels in the footer. Cinzel mixed-case for headings.
6. **Everything is a link, PKM-style.** Wrap free text in `<LinkedText text={...} />`. Anchors like `Egypt`, `Wood`, `Orders` should resolve to their entity pages.
7. **Backlinks shown on every entity page** via `src/data/backlinks.json`.
8. **Shrine cells:** type-as-headline (Cinzel, with type glyph prefix) + deity name italic below + effect text.
9. **Family cells:** in-game per-family hex from `color.xml` as bg + family-class icon inline + class name (headline) + family name (italic below).
10. **Yield tokens (`theme.css`):** match the legacy spreadsheet Intro tab legend (Science purple, Civics peach, Training pink, etc.), adapted for dark mode.
11. **Nation picker popover** on the page meta lets users hide/show specific nation columns; composes with the header search.
12. **Fonts:** Cinzel for display, Inter for body, JetBrains Mono for footer labels / kbd badges.
13. **Every piece of text clears WCAG AA (4.5:1) on the surface it actually sits on** —
    `make contrast` (headless Chrome over `dist/`, `scripts/audit_contrast.mjs`) measures
    it and fails on any miss. The palette is built for it: the `--text-*` ramp in
    `theme.css` (`--text-faint` is real text — deity/family names, placeholders — so it is
    L 0.66, not the old 0.48 that a reader called unreadable grey; `--text-ghost` is the
    only quieter step and is for aria-hidden decoration), and per-yield tokens
    `--yield-bg` (ink: bars, glyphs) / `--yield-fill` (surface under text) / `--yield-fg` /
    `--yield-ink` (the yield as text on the dark base) / `--yield-tint` (a chip inside a
    fill). Never paint text on `--yield-bg` directly, never dim text with `opacity`, and
    never pick a foreground by luminance threshold — measure (`best_fg` in
    `build_data.py` compares both candidates under the scrim the tag paints).

---

## Writing rules (LOAD-BEARING)

Learned the way Meta's "Unslopping AI" (RL-XAR, facebookresearch.github.io/RAM/blogs/unslop)
learns a writing rubric: from the gap between expert text and model text. The expert
text here is the owner's hand revision of the model-written `/border-expansion` prose
(commit `521dbf5`); every rule below is a change that revision made. The article's own
findings agree: good sections own one job rather than miniaturising the whole, and
disciplined, on-scope selection beats breadth.

1. **Each section owns one job.** The lede says what the page is for, in one or two
   sentences. It is not a compressed copy of the page. No "if you only read one
   paragraph" summary that restates later sections.
   *Model:* "Your border does not creep outward by itself. Land joins your Territory
   only within range of something you do: founding a city takes everything within 2
   tiles, a specialist…" (a whole page in one paragraph).
   *Expert:* "This page outlines the simple rules that the game uses to expand your
   borders, whether through a Border Boost card, urban expansion, or buying tiles."
2. **Select for the player.** Keep a detail only if it changes a decision or explains
   something the player sees. Cut code internals: function names, "passes" and queues,
   "asserted", dead code, lists that are empty in the data, flags no entry uses, and
   help-text-versus-code discrepancies unless the in-game text would mislead. Of the
   edge cases, keep the two or three that bite; the owner cut nine "gotchas" to three.
3. **The player's words and viewpoint.** "You", "your borders", the in-game names. No
   pseudo-variables ("for an owned tile T and an unowned neighbour N"); describe the
   tiles. A formula appears only when the reader computes with it, followed by what it
   means in words.
   *Model:* "Resource pull. N has a resource and T has none."
   *Expert:* "Your borders will expand to a tile neighboring one of your tiles that has
   a resource when your tile doesn't have a resource."
4. **Captions: one sentence, what happened and why.** A second note line only when the
   board cannot be read without it (the revision deleted almost every `.note`).
   *Model:* "Only the horses join: the wheat touches only the marble tile and the sheep
   only the horse tile." + a note on range 2.
   *Expert:* "Your borders only expand to the horses, since you can't 'chain' resources
   from another resource tile."
5. **Plain labels and headings** that name the thing: "Tiles", "Tile acquisition
   rules", "What can expand borders", "a buyable tile", "starting tile".
6. **Show, then generalise.** "Let's use Border Boost as an example." "Here's an event
   that grabs +2 tiles." Bullets for separate rules, one rule per bullet, rather than
   one bullet packed with five clauses.
7. **Economy.** One idea per sentence. No restating, no hedges or filler ("note that",
   "exactly", "simply", "in other words"), no similes, no flourishes, no "not X but Y"
   for effect. A friendly direct tone is fine ("Same deal with the fish.").
8. **Grounding stays in the pipeline, not on the page.** Source citations
   (`File.cs:line`, function names) live in the builder's docstring, the commit message
   and this file. Reader pages carry no "Where this comes from" list; the revision
   deleted `/border-expansion`'s. Numbers on the page still come from the data through
   placeholders, never typed by hand.

`scripts/audit_prose.py` (run by `make check`) checks the mechanical tells in the built
pages: it fails on a source citation (`Game.cs:123`) or a "Where this comes from"
section in visible text, and warns on ledes over 60 words and code vocabulary
("asserted", `getFoo()`). Judgement calls (selection, scope, voice) are not
machine-checkable; the before/after pairs above are the reference.

---

## How to build a new tab page

Pattern, in order:

### 1. Identify the data source

Look at the spreadsheet tab to understand intent (column layout, row structure, what's color-coded). Then map each piece to its XML source:

| Spreadsheet says | XML source |
|---|---|
| Nation list, names, colors | `nation.xml`, `color.xml` |
| Family list, classes, in-game hex | `family.xml` (use `abNation` over `TeamColor` — YEUZHI typo!), `familyClass.xml`, `color.xml` |
| Shrine names, types, effects | `improvement.xml` (Class=IMPROVEMENTCLASS_SHRINE) |
| Tech tree | `tech.xml` (+ `text-tech.xml`) |
| Wonders, Laws, Buildings, Promotions | their respective `*.xml` |
| Bonuses (any entity's "what does it do") | walk `effectPlayer`/`effectCity`/`effectUnit`/`bonus` via `humanize.py` |
| Character ratings, archetypes | `archetype.xml`, `trait.xml` |
| Resource icons | `public/img/icons/resources/{slug}.png` (already extracted) |

The pre-extracted entities live in `src/data/entities.json` (367 of them, with aliases). Use `getEntity()` and `linkify()` from `src/lib/entities.ts`.

### 2. Build the data layer

Add a `scripts/build_<thing>.py` that:
- Reads from `reference/XML/Infos/`
- Uses `from humanize import load_xml_indexes, render_nation_effects, render_effect_city, render_bonus, ...`
- Emits `src/data/<thing>.json` with **deterministic key ordering** (`json.dumps(..., sort_keys=True)`)
- Updates `Makefile`'s `data:` target

Wire it into the index of generated data so `make data` runs it.

### 3. Render the page

`src/pages/<slug>.astro` — base off `src/pages/nations.astro`. Key beats:

- Use `<Base title="..." active="<slug>" pageMark="<emoji>" pageStats={[...]}>` from `src/layouts/Base.astro`
- For tabular data: `<table class="ntbl">` with sticky `.rowlabel` left column and sticky `.nhdr` top row. Use existing CSS classes — don't invent new ones unless the layout truly differs.
- Cells should classify yield via `classifyYield(text)` and apply `.yield-{key}` for color.
- Wrap free text in `<LinkedText text={...} />` for auto-linking.
- For entity references where you have the ID, use `<Term id="UNIT_HOPLITE" />` to get icon+name+link.
- Empty cells: `<td class="cell ... is-empty"><span class="cell__dash">—</span></td>`.

### 4. Promote in the catalog

In `src/data/tabs.ts`, change the tab's `status` from `'placeholder'` to `'built'`. The index will pick it up automatically.

### 5. Verify

```sh
make data && npx astro build
# Page should appear at /<slug>
```

---

## Effect rendering: curated phrasing + registry backstop

Two layers, one output:

1. **humanize.py** renders the fields it covers with curated, spreadsheet-validated
   phrasing. Its coverage is declared in `humanize.HANDLED_FIELDS` (per section:
   effectCity / effectPlayer / effectUnit / bonus).
2. **effects.py** renders *every other populated field* generically, grounded in
   `scripts/data/helptext_registry.json` — a machine extraction of the game's own
   HelpText builders (which field → which TEXT template, arg semantics, ÷10 scaling).
   humanize's renderers call `effects.extra_lines(entry, section, exclude=HANDLED, …)`
   at the end, so a brand-new patch field renders (honest generic phrasing) instead
   of silently vanishing.

`audit_coverage.py` ties it together: populated ∧ game-renderable ∧ ¬(curated ∪
backstop ∪ conscious-skip) ⇒ pipeline failure. To improve phrasing for a field,
move it from backstop to curated: render it in humanize.py AND add it to
`HANDLED_FIELDS` there. To consciously hide a field, add it to `effects.SKIP_FIELDS`
with a reason comment. Never delete registry entries to silence the audit; re-extract
the registry instead when Mohawk ships new HelpText code (the extraction recipe is in
the git history of `scripts/data/helptext_registry.json`).

---

## Humanizer reference

`scripts/humanize.py` turns the structured effect XML into one-line strings. Key entry points:

- `load_xml_indexes(xml_dir)` → preload everything; pass to renderers as `indexes`
- `render_nation_effects(effect_player_id, indexes)` → list[str] of all effects
- `render_effect_city(entry, per_city=True, indexes=indexes)` → list[str]
- `render_effect_player_scalars(entry)` → list[str] for bool/int/pct scalar fields
- `render_effect_unit(entry)` → list[str] for pillage/kill/fatigue
- `render_bonus(entry, indexes)` → list[str] for stockpile, free units, free projects
- `render_shrine_effects(improvement_entry)` → list[str] for shrine yield output + tile modifiers

Common XML fields the humanizer handles:
- `aiYieldRate` (per-turn yields) — divide value by 10 for display
- `aiYieldModifier` (percentage modifier)
- `aaiEffectCityYieldRate` (conditional per-effect yield)
- `aaiTileYieldRate*` / `aaiTileYieldModifier` (tile bonuses)
- `aiImprovementClassModifier` (e.g., +50% Shrines)
- `aaiImprovementClassYield` (e.g., +0.5 Orders/Pastures)
- `aiImprovementRiverModifier` (e.g., +40% Farm on River)
- `aiUnitCostModifier` / `aiUnitTraitCostModifier` (e.g., -25% Settler Cost)
- `aiMissionYieldCostModifier` (e.g., -50% Civics Mission)
- `aiMilitaryKillYield` (e.g., +2 Orders/Kill)
- `aeFreeEffectUnit` (e.g., Focus 1)
- `aeEffectCityEffectCity` (resource-triggered, e.g., Elephants give Ivory)
- Nested `<EffectPlayer>` pointing to a TEXT_PROJECT_* → "Unlocks X"

Add new fields to the humanizer as you encounter them. Always test against the spreadsheet to validate.

`{lowercase:link(TOKEN,N)}` markup in game-text strings is stripped to "Token Words" — see `_strip_link_templates`.

---

## Source-of-truth rules

1. **XML wins on facts.** If the XML says "+10 SCIENCE/City" and the yaml says "+1 Sci/City", the XML is what we render. The yaml is provisional.
2. **Yaml annotations are a fallback / curation layer** for things the humanizer doesn't cover. Migrate them into XML-driven rendering when possible.
3. **The xlsx is read-only history.** It seeded the yaml on day one. We don't consult it after that.
4. **Game-data quirks** (typos like `YEUZHI`, separate `family.xml` entries with mismatched references) should be papered over in our build scripts with a code comment explaining why. Don't fix the upstream — that's the user's Steam install.

---

## Quirks already discovered (don't re-debug)

- **Yuezhi families:** `family.xml` uses `TEAMCOLOR_NATION_YEUZHI` (typo — E before U) while the nation is `NATION_YUEZHI`. Always read `abNation` first, fall back to `TeamColor`. Also alias the `NATION_YEUZHI` color entries to `NATION_YUEZHI` in `build_data.py`.
- **Shrine type = signature yield:** WAR→training, KINGSHIP→civics, WISDOM→science, SUN→orders, WATER→money, LOVE→growth, UNDERWORLD/HEARTH→culture, FIRE→iron, HEALING→growth, HUNTING→food. See `SHRINE_TYPE_YIELD` in `nations.astro`.
- **Family class icons** live at `public/img/archetypes/<class>.png` (lowercase, no `_seat`). The `-seat` variants are the family-seat-flair icons; don't use for class label.
- **Game yield values are 10× display:** `YIELD_SCIENCE +10` means "+1 Science" in user-facing text. Divide by 10.
- **The "Bonuses" cell layout** is a single row, vertical stack of `.effect` mini-tiles (one per humanized effect) — not 3 separate rows. Some nations have 1 effect, some have 4.
- **Effect text falls back to yaml** when `effectsXml` is empty (only Aksum/Tamil currently — and they have partial XML coverage now too).
- **Cells that don't classify to a yield** get `.yield-misc` (slate). Don't hand-assign row defaults — let `classifyYield(text)` decide, and use `skipClassify: true` on rows where the text describes non-yield content (UU names/traits, royal family members).
- **Value scaling is per-field, never blanket ÷10.** Rates (`aiYieldRate` etc.) are 10× display, but: `aiYieldStockpile` grants are ×10 in code so XML = display (`Player.cs:15843`); `aiYieldHarvest`/`aiYieldReveal` display raw; goal/subject yield thresholds are display units (`PlayerGoal.cs` divides before comparing); vegetation chop yields raw. The helptext registry records `valueScale` per field — trust it.
- **`MOVEMENT_MULTIPLER` = 9** (typo is the game's): 9 = 1 MP. Occurrence terrain-change chances are per-10,000.
- **`difficulty.xml` is the Prosperity dial, not difficulty levels** — the picker presets ("The Able"…) live in `difficultyMode.xml`. AI always plays at Prosperity "Thriving" (`globalsType.xml AI_DIFFICULTY`).
- **`development.xml` is the advanced-start setup option** (AI starting cities/techs/no-wonder turns), not city development.
- **`subject.xml` is the event-system casting layer** (role templates events bind), not vassals. No SaP "Sons of Adad" — `-sap` = The Sacred and the Profane.
- **`diplomacy.xml` holds only the 4 states**; diplomatic *actions* are missions in `mission.xml`; war-score deltas are source-only (`City.cs`/`Unit.cs`).
- **Council seat rating yields scale triangularly, with the YIELD's own offset** —
  `InfoHelpers.getRatingYieldRateCouncil → modifyRating → Utils.triangleOffset`.
  Multiplier at rating R is `tri(R + off) − off`, falling back to plain R while
  `R + off ≤ 0`; `off` is `yield.xml iTriangleOffset` (Money +1, Civics −1,
  Culture −2, Science −2, everything else 0). **Patch 1.0.84658 changed this**: the
  council path used to hard-code offset 0 (only the *court* path passed the yield's
  offset), which is what "reduced culture from Ambassador / science from Spymaster,
  adjusted Chancellor Money and Civics" means. Opinions still pass 0
  (`getPlayerOpinionCouncil` and the Tribe/Religion/Family variants), rounded out
  to 5. Consumers: `build_council.py`, `build_jobs.py`, `build_stat_scaling.py`,
  and the ×△ markers on `/council`, `/jobs`, `/stat-scaling`. Grand Vizier's seat
  lives in `council.xml` (gated `EVENTPACK_SCANDAL`) since 1.0.85750, which deleted
  `council-btt.xml`; the builders still read both names, so either layout works.
- **Tribe-kill camp acceleration is GONE (1.0.84658).** `Unit.makeDead` used to cut
  the countdown of the dead unit's nearest tribe settlement to `(turns*4)/5` while
  it was >4 (the "7→5 jump"). That block was removed with no replacement —
  `miImprovementUnitTurns` is now touched only by `Tile.cs` (tick, develop +2,
  reset) plus two read-only call sites in `HelpText.Game.cs` / `ClientUI.cs`.
  Mohawk's notes never mentioned it. The only way to slow a camp is still to keep
  its garrison at the cap (`skipImprovementUnitTurns`). `tribe_camps.json`
  records `code.killAccelRemovedIn`; page `/camp-spawning`.
- **Bonus-card tech zTypes lie about prereqs** (`TECH_FORESTRY_BONUS_SCIENTIST` requires Metaphysics) — always read `abTechPrereq`, never parse the zType.
- **`resource.xml` has no category field** — luxury = union of `effectCity aeLuxuryResources`; strategic = unit `EffectCityPrereq` chains. Worked-resource yields live on `improvementClass.xml`, not `improvement.xml`. `zIconName` redirects shared art (Marble→stone.png, Ore→iron.png).
- **Terrains have no base yields in XML** — tile yields come from improvements/resources; `aiDefendEffectUnit` is an *attack penalty into* the tile; `TerrainValid` targets are OR'd; `iRemoveCost` is Orders, not worker-turns.
- **`TerrainValid` / `TerrainInvalid` never name a terrain — they name a terrain
  *group*** (`terrainTarget.xml`): "Fertile Land" is Arid ∪ Temperate ∪ Lush at any
  height, "Habitable Land" is those three plus Urban, "Peaks" is the Mountain ∪
  Volcano *heights*. One group is an AND across the dimensions it constrains
  (`Terrains` / `Heights` / `Vegetations`, each list an OR, an **empty list meaning
  unconstrained**) plus optional `bFreshWaterAccess` and `AdjacentTerrain`
  (`Tile.isTerrainTarget` → `TileData.isTerrainTarget`, TileData.cs:395). A
  `<Vegetations>NONE` entry is the real constraint "tile must be bare", not an empty
  list. Read them through `scripts/terrain_groups.py` so the site shows the game's own
  label and links it to that group's row on `/terrain` (`#group-<slug>`); three
  builders used to prettify the token themselves ("Fertile") and nothing defined the
  term anywhere, which is how the Rural Improvements page ended up saying "Fertile"
  with no explanation on `/terrain`.
- **Specialist price rises 5% per specialist, per CITY** —
  `globalsInt.xml SPECIALIST_COST_PRODUCED_MODIFIER` × `City.getSpecialistProducedCount()`,
  added to the rural/urban `iSpecialistTrainTimeModifier` effects and multiplied into the
  **Civics** price only (`Player.getSpecialistBuildCost`, Player.cs:17828; the Food/Citizen
  price runs through `getSpecialistCostModifier` in `getSpecialistYieldCost` instead). The
  counter only ever goes up, and only two things write it: a city finishing a SPECIALIST_BUILD
  (City.cs:8528, which includes every tier upgrade) and the advanced-start `City.develop`
  (City.cs:7829); `Player.start` seeds it from the city's existing specialists. So **free
  specialists never raise it** — event/bonus grants (`PlayerBonus.cs:8579`/`:7267`),
  Jerwan-style `AdjacentImprovementSpecialists` free specialists
  (`Tile.changeImprovementFreeSpecialists`), and a specialist carried over by a Worker
  improvement upgrade (Unit.cs:12059) all place one without touching the count — and nothing
  lowers it, not removal, not losing the city. Page `/specialist-cost`, data
  `scripts/build_specialist_cost.py`, watched in `verify_source_constants.py`.
- **Pillage payout is `aiYieldPillage` × Utils.modify(Σ effectUnit `iPillageYieldModifier`)**,
  whole yields (no ÷10 — `Player.processYieldWholeTile`), and the ONLY modifier in the game is
  `EFFECTUNIT_ASSYRIA` +100 (reached through `EFFECTPLAYER_NATION_ASSYRIA <EffectUnit>`, so
  every Assyrian unit exactly doubles). Culture (non-`bGlobal`) goes to the pillager's nearest
  city, or nowhere. `Game.canPillageTile` needs `iPillageTurns ≠ 0`: wonders, tribe settlements,
  holy sites, Pillar of Edicts and ruins have none; −1 (shrines, Estates, Slums) = pillageable
  but never destroyed. Unfinished or `bRemovePillage` (Fort) improvements are cleared outright and
  still pay. Countdown ticks in `Tile.doTurn`. `Game.razeCity` harvests raw `aiYieldPillage`
  with no modifier. Burn = same tile change, no payout, no cooldown, `yield.xml iBurnCost`
  (50 Training). **Repair is NOT the build cost**: `InfoHelpers.getBuildCost(bExisting)`
  applies `globalsInt IMPROVEMENT_REPAIR_MODIFIER` (−50) and then the improvement's own
  `iRepairModifier` (only the Aksum Steles: −20/−50/−70, so a 400-Stone Legendary Stele
  repairs for 60), floor 1; the player-level `iRepairModifier` (Stateira) comes after.
  Page `/pillage`, data `scripts/build_pillage.py`, watched in `verify_source_constants.py`.
- **Culture gates**: `RequiresCulture` = exactly that level; `MinimumCulture` = at least. Past Legendary, each culture step costs 5,000×(step+1) and is +1 VP.
- **Ambition "tier" = which ambition slot (1st–10th)** it can be offered as; goals have no per-goal reward fields (Legitimacy/VP flow indirectly).
- **DLC event text lives in oddly named files**: Wonders & Dynasties → `text-wonders-dynasties-events.xml`, Wrath of Gods → `text-calamities-events.xml` (there is no `text-eventStory-wd/-wog.xml`). ~16 eventStory entries legitimately have no `Name` (hidden setup events); ~372 have no class/trigger (engine-invoked).
- **Occurrences aren't all WoG** — badge by `GameContentRequired`, not by file. `occurrenceEffect.xml` is cosmetic only.
- **Unit combat modifiers live in TWO places**: the unit's own `aeEffectUnit` AND the EffectUnit attached to each of its traits (`Unit.cs getEffectUnits` adds one per `UnitTrait`). `UNITTRAIT_MOUNTED → EFFECTUNIT_MOUNTED` carries +50% melee vs Siege; `UNITTRAIT_CAMEL` +50% vs Horse. Any effect walk that skips trait effects silently drops these (that bug shipped once — horses didn't counter onagers). Use `unit_effect_ids()` in `build_unit_damage.py`, not the raw `aeEffectUnit` list. The four vs-trait arrays map to kinds: `aiUnitTraitModifier`=both ways, `…Attack`=attacking only, `…Melee`=when the *attacker* is melee (both sides), `…Defense`=defending only (`Unit.cs attackUnitStrength`/`defendUnitStrength`).
- **Hints have no info XML — they are text keys only**: the loading-screen
  hints live as `TEXT_HINT_*` (`text-hint.xml`), `TEXT_BTT_HINT_*`,
  `TEXT_SAP_HINT_*` and `TEXT_INDIA_HINT_*` (in `text-eoti.xml`, not a
  `text-hint-eoti.xml`). Retired hints are XML *comments*, so `ElementTree`
  drops them for free. `improvement.xml`'s `<Hint>` is a different feature —
  the improvement tooltip's build advice. Because hints are written in
  `link(TOKEN)` markup, `build_hints.py` keeps each mention as a segment with
  its token, and `hints.astro` links exactly those (entity registry →
  `/concepts#slug`) with no `LinkedText` alias pass — alias matching mislinks
  words the game deliberately left plain ("each game" → the Game resource).
- **DLC labels are derived, and AKSUM is Wrath of Gods.** `additionalContent.xml`
  maps each store DLC to the GameContentType tokens it grants (`aeGameContent`)
  and its `Name` to the marketed title in `text-misc.xml` (Empires of the Indus
  resolves from `text-eoti.xml`). `scripts/dlc.py` builds that map once —
  `dlc_by_content()` for display, `dlc_token_by_content()` for reading a SAVE,
  which records `DLC_*` store tokens in `<GameContent>` while every info entry
  names a content *type*. It lives outside build_missions/build_mission_catalog
  because those two import each other.
  Eleven hand-written maps across nine builders used to disagree, and four of
  them called AKSUM "Sacred & the Profane (Aksum)" — it ships with
  `DLC_CALAMITIES`, whose name is **Wrath of Gods**, and which also grants
  CALAMITIES (one DLC, several content types; Heroes of the Aegean likewise
  grants CAMPAIGN_GREECE *and* NATION_HITTITES). The guess survived three months
  because nothing in the data contradicts it: Aksum's 69 entries sit in the BASE
  xml files rather than a `-wog` one, and `bonus-event-sap.xml` really does
  mention RELIGION_PAGAN_AKSUM.
  `scripts/verify_dlc_labels.py` (run by `make audit`) keeps it fixed: it fails
  when the derived map comes back EMPTY, when any `GameContentRequired` token in
  the XML is granted by no DLC (a new pack, or a rename), when a builder
  hardcodes a label against a known content token, or when a retired wrong label
  reappears in generated data. Each of those four is proven to fail by
  reintroducing the defect — a guard that cannot fail is not a guard.
- **Event bonuses have their own renderer and their own audit.** An event's
  `aeBonuses` fire the moment it opens, **one bonus per subject slot, before any
  choice** (`PlayerEvent.doEventStory`, PlayerEvent.cs:13818); an option's fire per
  slot when picked (`SubjectBonuses` pairs name the slot by index or alias). The
  game prints them via `HelpText.buildBonusHelpRolePlaying` (the event popup), which
  the original registry extraction never enumerated, so every occurrence start/end
  ("Starts Era of Peace", "Starts Civil War for you") and ~60 other fields were
  silently dropped from event cards. Event/mission rewards go through
  `build_missions.humanize_bonus` → `scripts/event_bonus.py` (occurrences, war/peace,
  throne, state religion, laws, subject-aimed lines, phrased from each event's own
  subject list) → registry backstop (`effects.extra_lines`). Lines that change the
  whole nation carry `kind: occurrence|nationwide`; cards show them in the "As it
  opens, before you choose" block (`EventOnOpen.astro`), badge them in the summary
  (`EventNationBadge.astro`) and can filter to them. `/occurrences` lists the
  events that start or end each one (`build_occurrence_events.py`).
  `audit_coverage.py` fails if HelpText.Bonus.cs reads a bonus member the registry
  lacks (fix: `python3 scripts/extract_bonus_help_fields.py`, which adds entries,
  never removes) or if any populated bonus field renders no line. Its bonus glob is
  `bonus-event*.xml`; the old `bonus-event-*.xml` skipped `bonus-event.xml` itself.
- **Names come from the game's text, never from the zType.** `link(TOKEN,N)` markup
  resolves through `scripts/link_names.py` (the entry's `Name` text, N-th `~` form,
  as `HelpLinkParser.GetHelpLink` does), and every text loader reads a file's DLC
  siblings through `with_dlc()` (`text-unit.xml` + `text-unit-hittite.xml`). Title-
  casing tokens looked right while zTypes matched names, then shipped "Hittite
  Chariot 1" for the Heavy Chariot and "Library 3" for University. The game calls
  NATION_HITTITE **Hatti**; "Hittite" stays an alias. Mohawk ships a patch's new
  strings in `text-new.xml` and rewrites old ones in `text-change.xml` /
  `text-locked-change.xml`: `with_dlc()` and `text_files()` load those LAST, so every
  text loader must let a later file win (no `setdefault` / `k not in out`).
- **Patch-notes baseline = old XML through the CURRENT pipeline.** The previous
  build's snapshot holds whatever the pipeline produced back then, so site fixes
  made between patches show up as "patch changes". After `make sync`, rebuild the
  old snapshot from HEAD's `reference/XML` with today's scripts (a scratch
  `git worktree`, plus the old source in `reference/Source.prev`) before `make changelog`.
  `sync_patch.sh` syncs `reference/Source` too now; it used to skip it.
- **The previous patch's game source is kept in `reference/Source.prev/`** (gitignored,
  its build id in `Source.prev/BUILD`). `sync_patch.sh` rotates it only when the Steam
  build id changes. Mohawk fixes things in code that leave no XML trace (1.0.85750's
  "Fixed Sentinel effects being applied twice"); diff `Source.prev` against `Source`
  to explain those. 1.0.85750 itself has no previous copy: it overwrote 1.0.85345's.
- **Mods folder (`reference/XML/Mods/`) is excluded from the repo** to keep size down. The pipeline only reads from `reference/XML/Infos/`.
- **`reference/Graphics/` and `reference/Source/`** are excluded too (binary game assets, Unity controllers).
- **Cognomen tracker OCR — the OCR is reliable; don't blame Tesseract.** On a real F5 capture Tesseract.js read **every digit correctly** (17/17 scoring stats, zero number errors). What looks "garbled" is *gutter noise*, not bad text: bullet glyphs (●) become `e`/`eo`/`®`/`¢`, the left UI rail bleeds in as `J{`/`U`/`|` prefixes, and right-edge game-world text appends junk like `54 C`, `5 in`, `1 Is`. The fix was always in the **parser**, never the image. Don't add OpenCV.js / heavier preprocessing on a hunch — diagnose against a real screenshot first.
- **"National Wealth" (Stats screen) = the goods bar's "Total Value"**: Money + the
  SIMULATED liquidation of each goods stockpile — `Game.calculateYieldTransaction`
  (Game.cs:15359) sells unit by unit, dropping the price each sale via
  `calculateGoodPriceChange`, clamped to the yield's miMinPrice. NOT stockpile ×
  current price: a huge stockpile is worth much less per unit than the ticker says
  (in-game check: 7,035 Food valued 12,893.9 = 1.833/unit avg — not any flat price
  step). Nothing else counts (no non-goods yields, cities, units). Label keys
  `TEXT_UI_STATS_RESOURCE_VALUE` / `TEXT_UI_STATS_TOTAL_VALUE`; the binding class
  (StatsPopup) is not in the shipped source, but the tooltip and Stats graph showed
  the identical 19,931, and the per-good averages match the simulated walk-down.
- **Forced city autobuild is ONE flag with TWO carriers.** `EFFECTCITY_SHARED_POWER`
  (Grand Vizier: reached via `EFFECTPLAYER_SHARED_POWER_VIZIER.NoGovernorEffectCity`,
  applied to every city without a governor) and `EFFECTCITY_PROJECT_AUTONOMOUS_RULE`
  (hidden event project) both set `bAutoBuild`; only the latter adds `bNoBuildUnits`.
  `Game.cs` refuses the BUILD_* actions on `isAutoBuild()` cities but NOT on the
  player's "Start City Automation" toggle (`isAutomated()`), which shares the planner
  but keeps the queue editable. The picker is `PlayerAI.doAutomatedCityBuilds →
  getBestBuild`, with buying off for humans (`shouldBuyYields` needs `isAIAutoPlay`).
  Since 1.0.84658 `BuildValue.bLowPriority` sorts emergency units (`canDamage ∧
  ¬bRegular` — Militia, Conscripts) and over-target military *behind every* ordinary
  candidate regardless of value (1.0.85345 moved it into `PlayerAI.isLowPriorityUnit`:
  any land military unit once ALL land military > target; before, every non-latest
  unit, workers and settlers too, went low priority on that count), and
  `isBuildUnitValid`'s land cap is asymmetric:
  up-to-date regulars compare the latest-upgrade count to 1.5× the target, while
  obsolete and emergency units compare ALL land military — emergency against the
  plain target, with no 1.5× headroom.
  The Vizier's *only* trait influence on the picker is `iUnitBuildModifier` through
  `bTraitsAffectAutobuild` (only that seat has it); his traits otherwise act as
  Governor effects because `City.governor()` returns the acting governor. Autonomy
  grant/end events must be DETECTED from bonuses that add/remove
  `PROJECT_AUTONOMOUS_RULE` (8 grants, 4 ends) — a hand list missed half of them.
  Pages: `/grand-vizier`, `/autonomous-rule`; data `scripts/build_autobuild.py`.
- **Borders: `Game.doBorderFill` runs EVERY turn** (`Game.doTurn`, Game.cs:12788), re-running
  the four spread rules (`Tile.getOwnerChangeTiles`) at range 0 from every owned tile — so
  adjacent resources and flank-shielded water join by themselves; only founding (range 2),
  specialist / improvement / add-urban (range 1), buying (range 0) and scored growth reach
  further. `Tile.doBorderFill`'s per-city neighbour count compares TEAMS, so the far-side
  city of the first matching axis (NW–SE, NE–SW, E–W) always wins; its distance/population
  tie-breaks are dead code. Tribe settlements sit on urban ACTIVE city sites (that, not
  `isNonAlliedTribeSite`, is what really blocks them). `checkMinorCity` has no tribe test.
  Port + asserted boards: `scripts/build_borders.py`, page `/border-expansion`.
- **Astro frontmatter scanner: never write `/ 2` inside a template literal in a helper
  function.** The compiler's tokenizer reads `/ 2)}" ... "/` as a regex literal, the rest of
  the frontmatter is mis-tokenised and esbuild fails with `Unexpected "export"` at a
  meaningless line. Use `* 0.5`. (Cost an hour on HexBoard.astro.)
- **F5 panel ≠ all cognomen stats.** The panel lists ~50 lifetime stats but only **47 feed cognomen scoring** (`calculator.inputStats`). `Worker Turns`, `Children Had`, `Trees Removed` etc. are real panel rows that score nothing — the parser's `ignored` bucket counting them is **correct behaviour, not a miss**. Verify against `inputStats` before "fixing" an ignored stat.

---

## Available components

- `<Base title active pageMark pageStats>` — site shell with header (nav + search), page-meta (title + stats pills), footer (patch info + repo links). Footer reads `data/patch.json`.
- `<Term id|entity label showIcon iconOnly>` — render a single linked entity reference. Icon comes from `entity.icon`; URL from `entity.page`.
- `<LinkedText text showIcons>` — scan free text for known aliases and wrap each in `<Term>`. Use this for any free-text cell content.

---

## Available helpers (TypeScript)

From `src/lib/entities.ts`:
- `entities` — list of all entities
- `getEntity(id)` — lookup by id
- `getEntityBySlug(type, slug)` — lookup by (type, slug)
- `linkify(text)` — returns `LinkedSegment[]` for rendering
- `classifyYield(text)` — returns the first yield key found (lowercased), or null
- `yieldColors` — `{YIELD_KEY: hex}` from the registry

---

## Cognomen tracker — screenshot OCR import

`src/pages/cognomens-tracker.astro` lets users fill the tracker from the in-game
**F5 leader panel** two ways, both converging on **one parser** (`parseAndFill`):

1. **Paste/type the Stat(s) text** — original flow.
2. **Paste / drag-drop / pick a screenshot** — OCR'd client-side, fed into the
   same `parseAndFill`. A single `document` `paste` listener auto-detects:
   `clipboardData.items` with an `image/*` file → OCR; otherwise text flow.

Pipeline (all in the page's `is:inline` script — no build step, no server):

- **Tesseract.js** is **lazy-loaded from jsDelivr CDN** (`@5.1.1`) only the first
  time an image is supplied (`loadTesseract()`), so the page stays light and the
  static/offline build is uncompromised. Offline → it tells the user to paste text.
- **`preprocess(img)`**: canvas upscale (~1600px max), grayscale, **Otsu**
  threshold with **auto-polarity** (majority class = background → forced white),
  returns a data URL. This is enough; resist adding more.
- **`parseAndFill(raw)`** is OCR-tolerant by design:
  - **Value** = first integer *after* the first `:`/`=` (`rest.match(/(\d[\d,]*)/)`),
    so trailing edge-bleed (`54 C`, `5 in`) is ignored.
  - **Label** = text before that colon, `normLabel`'d, then matched against
    `calculator.statAliases` by exact key **or suffix** (`norm.endsWith(' '+key)`,
    longest wins), so bullet/UI-rail gutter junk (`J{ e Worker Turns`) is stripped.
  - The `Cognomen:` line is skipped from stat-fill and used as a cross-check
    (`expected` → compared to the computed `best.title`).
- `statAliases` comes from `scripts/build_cognomens.py` (`_norm_label` — keep the
  JS `normLabel` in sync with it). 99 alias keys → 47 scoring stat tokens.

When changing the parser, **test against a real OCR dump**, not synthetic text —
the gutter-noise shapes (`eo`, `|J{ e`, `Jie`, trailing ` of`/` Is`) are the
whole point. A node one-liner loading `calculator.statAliases` + the real paste
is the fastest regression check (see git history of commit `5c37ecd`).

---

## Page prose files + in-place editor

Four pages keep every line of their prose in a markdown data file instead of
the template: `src/data/zoc-prose.md` (`/zone-of-control`),
`src/data/border-expansion-prose.md` (`/border-expansion`),
`src/data/family-envy-prose.md` (`/family-envy`) and
`src/data/specialist-cost-prose.md` (`/specialist-cost`). The page imports
the file with `?raw`, calls `createProse()` from `src/lib/prose.ts` and renders
each `## key` slot with `data-prose="key" set:html={inline('key')}` (single
line) or `data-prose-blocks set:html={blocks('key')}` (paragraphs, `- ` bullets,
`1. ` numbered lists). Board text is `board.<id>.caption` / `.note`, passed to
`<HexBoard caption note captionKey noteKey>`. `{placeholders}` come from the
page's `VARS` (a string with inline markdown, or `{ html }` for prepared markup
such as entity links) and render as locked `.prose-var` chips. Markdown that
works: `**bold**`, `*em*`, `` `code` ``, `[text](url|#anchor)`.

Editing in place: `npm run edit` (save server on :4399 + `astro dev` on :4321),
open the page with `?edit`, click any outlined text, ⌘S. `src/lib/prose-editor.js`
(inlined only under `import.meta.env.DEV`) serialises the DOM back to that
markdown and POSTs it to `scripts/prose_editor.mjs`, which rewrites only the
changed `## key` sections; Vite reloads. Nothing of this reaches the build.

Two gotchas: (1) the page `<style>` must be `is:global` (namespaced selectors),
because `set:html` markup gets no Astro scope attribute, so `.zc-section p`
would silently not apply; (2) board captions also still live in
`build_*.py`/`*.json` as the data-level fallback, but the page shows the prose
file's copy, so edit captions in the prose file.

## Common pitfalls

- **Don't import `Bonus 1/2/3`-style rows for new pages without reason.** The spreadsheet's row structure was a workaround for fixed-column tables. With Astro we can render lists naturally.
- **Don't hardcode lists of nations or family classes** — they come from XML. The DLC may add more (e.g., Maurya, Tamil, Yuezhi are DLC).
- **Don't add yield aliases for mechanic words** ("Pillage", "Ranged", "Mercs") — those are unit/combat mechanics, not yields. They were tried and produced wrong colors. See `YIELD_ALIASES` in `build_entities.py`.
- **Don't override the cell color via row defaults** unless the row is truly about that yield (e.g., a "Cost" row in iron). Honest "misc" slate is better than wrong color.
- **Never re-derive an entity's slug from its XML id.** `build_entities.py`
  resolves `page` + `slug` from the generated page datasets (`homes`): the anchor
  a page renders is *its dataset's* slug, which is usually underscored
  (`coin_debasement`, `african_elephant`, `garrison_3` for Citadel) and often on
  a page you wouldn't guess (uniques are on `/unique-units`, tribal units on
  `/tribes`, cathedrals on `/world-religion-buildings`, named royal families on
  `/families/<class>`). Hyphenating the id instead is how ~200 entities ended up
  linking to page-top or to a page that never rendered them. If a new entity type
  has no matching dataset row, give it a real home or leave `page` empty (Term
  renders it as plain text) — never point it at a page that doesn't list it.
- **Every entity's anchor must exist in `dist/`.** The audit is a one-liner: for
  each entity, `id="<slug>"` in `dist/<page>/index.html`. Adding rows to a page
  means giving each row that `id`.
- **Don't write new CSS classes when existing ones work.** Reuse `.cell`, `.rowlabel`, `.nhdr`, `.shrine__*`, `.fam__*`, `.effect`, `.chip` first.

---

## Open work (as of 2026-06-09)

- **Field-coverage is audited, not aspirational** — `make audit` fails on any populated
  field the game renders that neither humanize.py nor effects.py covers. To raise
  phrasing quality, promote fields from the generic backstop into curated humanize.py
  rendering (see "Effect rendering" section).
- **Backstop phrasing polish** — generic lines like "+10% Vegetation From Modifier / Trees"
  are honest but clunky; promote the common ones to curated phrasing as they're noticed.
- **Header nav and the home index share one source of truth** — `SECTIONS` +
  `TABS` in `src/data/tabs.ts`, in array order. 15 sections; single-page sections
  (Wonders, Laws, Ambitions) render as plain links, not dropdowns. The grouping
  follows the official manual's chapter order (nations → families → characters →
  religion → cities/tile improvement → laws → combat) with reference tables and
  calculators in Tools, mirroring the manual's appendix. Adding a page = add a
  `TABS` entry under the right section comment; nothing else to wire up.
- **Registry re-extraction** — when a patch changes `reference/Source` HelpText code,
  re-extract `scripts/data/helptext_registry.json` (recipe in its git history).

If you're an agent building a new tab, this doc plus `src/pages/nations.astro` and
`scripts/build_data.py` are your reference.
