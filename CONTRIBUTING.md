# Contributing to Gear Me Up

## Running it locally

You need JDK 11 or newer.

```
./gradlew run
```

On Windows you can also run `.\run-dev.ps1`, which finds your JDK and calls `gradlew.bat run`. Jagex accounts need
the one-time setup from [Using Jagex Accounts](https://github.com/runelite/runelite/wiki/Using-Jagex-Accounts) to log
in to the development client. `./gradlew test` runs the DPS tests.

## Boss data

Everything is generated from the files in `tools/`:

- `tools/knowledge.json`: monster-type items, tomes, slayer helms, weapon tiers, armour tiers and the generic
  "Any monster" entry.
- `tools/research/*.json`: per-boss setups, weaknesses and tips.
- `tools/research/npc_stats.json`: combat stats from the wiki, made by `fetch_stats.py` (version choices are in
  its `TARGETS` table).
- `src/main/resources/com/gearmeup/npc/*.png`: boss pictures from the wiki, made by `fetch_images.py`.
- `tools/convert.py`: builds `bosses.json`. It assigns categories and nicknames, removes prayer advice from tips,
  and merges in the combat stats.

To refresh everything (from `tools/`):

```
python -I fetch_stats.py ../src/main/resources/com/gearmeup/bosses.json research/npc_stats.json
uv run --with pillow python -I fetch_images.py research/npc_stats.json ../src/main/resources/com/gearmeup/npc
python -I convert.py knowledge.json ../src/main/resources/com/gearmeup/bosses.json research/varlamore_new.json research/gwd_wildy.json research/slayer_classic.json research/dt2_raids.json --stats research/npc_stats.json
```

Item names match case- and space-insensitively by "contains", so `"Slayer helmet (i)"` also matches coloured
slayer helmets.
