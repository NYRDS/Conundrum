# Conundrum («История одного короля»)

Remixed Pixel Dungeon story mod (RU): a king's tale told through 60+
predesigned puzzle/story floors — trap floors, sokoban rooms, mazes, a metro,
a throne room, and scripted endings. Original author: PixeI (2018); mirrored
and maintained here by NYRDS.

- **Distributed version:** v24 (`version.json`)
- **Layout:** flattened — this repo root IS the mod content root
  (mirrors the zip's inner `Conundrum/` directory byte-for-byte after
  strictification fixes; the distributed zip copy lives outside this repo at
  `../../repos/Conundrum-packed/Conundrum` and must be kept in sync)
- **Engine requirement:** `rpd_version` gate in `version.json`

## Live-testing

```bash
# boot gate (kinds construct, level loads):
bash ../../mod_compat_sweep.sh
# in-game bot battery (grades coverage + lua errors):
TARGETS=Conundrum bash /path/to/remixed-dungeon/tools/mod_levels_test.sh
```

The bot battery uses the PACKED copy (`Conundrum-packed/`), not this repo —
older engines needed the zip's generated atlases. Both copies are identical
after the 2026-09/12 fix rounds, so either can be tested.

## Directory structure

| Path | Role |
|---|---|
| `version.json` | mod manifest: version, name, description, author, `rpd_version` engine gate |
| `levelsDesc/Dungeon.json` | **level registry** — the level graph (`Levels`: id → `{kind, depth, size, file, music, treasury}`; `Graph`: adjacency; `Entrance`). Kinds used: `PredesignedLevel`, plus custom generators (`maze.json`-style) |
| `levelsDesc/*.json` | predesigned floors: `width,height,map[]` (tile ids), `tiles/water` pngs, `entrance,exit`, `objects[],items[],mobs[]`. Named by floor+branch: `1a..3d`, `4b,4c..8b` (the `a/d` branches of floors 4-10 were cut by the author after v22 — `Dungeon.json` still lists `4a,4d,5a…10d` files that **do not exist anywhere**; those registry rows are dead but harmless — the graph never routes there) |
| `levelsDesc/*Random.json` (`caveRandom`, `metroRandom`, `profoundRandom`) | parameter sets for random floors inside the story |
| `levelsDesc/sokoban.json`, `maze.json`, `hole.json`, `yendor.json`, `yog.json`, `throneroom.png`-adjacent floors | set-piece puzzles / bosses |
| `mobsDesc/*.json` | 6 mob kinds (story NPCs + enemies), each with `spriteDesc` + optional `scriptFile` |
| `spritesDesc/*.json` | sprite sheets (`Y.json`, `Yspinner.json` → `Yspinner.png` …). Textures resolve from this repo's pngs |
| `scripts/` | 1 lua script (level logic) |
| `sound/` | 4 audio files (story cues) |
| `strings_ru.json` | RU strings, one `[key, value]` pair per line (StringsManager line format — never reformat into a json object) |
| `*.png` at root | level tilesets (`tiles0..4.png`), mob sheets, UI art |
| `Bestiary.json` | bestiary chapter for the mod's mobs |

## Engine integration notes

- Level tiles are plain tile-id maps; the deprecated statue/barricade terrains
  (35/36/21) in a map are converted to level objects by the engine — this mod
  has none, its floors use plain tiles + explicit `objects[]`.
- `levelsObjects/` no longer exists here: the stale engine-sheet shadows
  (`objects.png`, `barrels.png`, `portals.png`, `traps.png`) were removed
  2026-12-20 — the mod never referenced them, and stale copies shadowed the
  engine's current `levelObjects/` sheets (wrong/dead trap & portal art, and a
  boot-fatal statue frame range if a map ever gains tile 35).

## Fix history (local maintenance line)

- 2026-09-10: JSON strictification (BOMs, trailing commas, `=` → `:`,
  broken escapes), lua formatting normalization, `levelsDesc/3a.json` author
  typo (`falce`) fixed; synced repo v22 → distributed v24.
- 2026-12-20 QA round: removed 4 stale `levelObjects/` engine-sheet shadows +
  `nschg (1).json` junk file (both copies: this repo and `Conundrum-packed`);
  restored `Y.png` / `Yspinner.png` sprite sheets (present in the packed
  copy, absent from both the v24 zip and this repo — the spriteDescs shipped
  without their textures, which is why old-engine boots died on
  "Missing file: Yspinner.png"); **synced the whole strictified tree into
  `Conundrum-packed`** — the packed copy was still zip-verbatim, its
  `levelsDesc/yog.json` kept the author's hjson-ish `"objects" = [` syntax
  (parse fail → `PredesignedLevel` "width not found" crash loop → the
  in-game test bot wedged at 0 levels whenever its sweep reached yog).

## Known quirks

- `Dungeon.json` references 17 nonexistent `4a..10d` level files (author cut
  the branches, left the rows). Leave as-is; flagged by `mod_lint.py` as
  informational.
- The packed copy is the shipping artifact — apply any fix to BOTH this repo
  and `../../repos/Conundrum-packed/Conundrum`.
- **Bot-battery pacing:** new games start on `yog` (depth-0 `isSafe`
  `noFogOfWar` scripted throne-room intro) and the story floors are large,
  so the random levelsTest bot leaves only ~1-2 floors per 10 min — below
  the generic 3-leaf bar. Boot gate + 0 fatal errors is the meaningful
  signal for this mod; 0 lua errors / 0 ModError confirmed 2026-12-20.
