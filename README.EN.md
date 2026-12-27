Русский: [README.md](README.md)

# gwd_toxic_air — "Toxic Air"

A GlobalWar addon: the air around some smarts is poisonous. Without a respirator and a working filter the player coughs
and loses health. A Lua script, configs, strings, two items (DLTX) and a HUD line. No base files are replaced or
patched. Needs the library addon `gwd_zones` (`depends`).

## How it works

- **Zones.** Virtual zones of `gwd_zones` (no object in the world, not saved): a sphere around a smart. Built on the
  start of every level of the white list (`[settings] levels` in `gwd_toxic_air.ltx`). A smart gets a zone if it is
  named in `[smarts]` (radius, strength, mode) or falls into the share `percent` (per level - `[level_percent]`; chosen
  by the smart name, so the same on every start). Base smarts (`smart.props.base > 0`) and `exclude_smarts` get no
  zone on their own.
- **Zone modes.** `always`; `surge` - `after_surge_hours` game hours after a surge (`surge_on_end`); `weather` - while
  the weather name (`level.get_weather()`) contains a string of `[weather] match` (default `foggy`).
- **Protection = respirator + filter.** A respirator is a helmet (slot 12) or a suit (slot 7) listed in `[masks]` (base
  helmets have no gas mask flag, so it is a list of sections: `helm_respirator`, `_2`, `_gp5`, `_joker`, `_half` = 0.5,
  `*nbc_outfit` suits). A filter is an item of `[filters]` in the inventory with a condition above `empty_below`; the
  best one is used.
- **Without protection** (no respirator, no filter, filter spent) once a second a `chemical_burn` hit of the strength of
  the zone (`[power]`: damage per second, filter wear, cough period) and a cough (sound `actor\pain_*` + a short screen
  effect). A half mask (0.5) lets half of the damage through. The chemical protection of the suit/helmet works as usual.
- **Filter wear.** While the player is in a zone in a respirator with a filter the filter condition drops with game time
  (`drain` per game minute x the option "wear" / capacity of the section). A step is capped at 120 game seconds (sleep
  does not eat a filter at once). A warning below `low_below`.
- **Items** (`mod_system_gwd_toxic_air.ltx`): `gwd_toxic_air_filter` and `gwd_toxic_air_filter_adv` (3x capacity). Class `II_ATTCH` like
  mutant parts, `use_condition = true` - the condition bar shows in the inventory. **The icon is temporary - a battery**
  (`af_dummy_battery`); for a release an own `ui_icon_equipment\items\gwd_ta_filter.dds` is needed. Sold by technicians
  (`supplies_addons_tech`), prices like other gwd_* sets.
- **HUD** (`addons.register_hud_widget`): a line "Toxic air | filter 63%" at the bottom of the screen, in a zone and
  while a respirator is worn (an option).
- **The addon changes no parameter of the actor** (no speed, no weight) - only health hits, filter condition and one
  screen effect. So there is no delta conflict with `gwd_body_health` / `gwd_skills`. `gwd_body_health` does not
  spread `chemical_burn` over body parts by default.
- **Unload** (`on_unload`): subscriptions, the HUD widget, commands, virtual zones, the screen effect. Filters given stay
  as ordinary items in the inventory.

## Console

- `gwd_toxic_air_here [N]` - N nearest smarts of the level with names (for `[smarts]`); marks `[base]` and `[toxic]`.
- `gwd_toxic_air_test [radius] [weak|medium|strong]` - a toxic zone around the player until the level changes; `off`
  removes it.

## Options (tab "Toxic Air", order 992)

| Option | Default | Meaning |
|---|---|---|
| Enable | yes | switching off removes the zones |
| Damage, % | 100 (10-300) | multiplier of `[power]` |
| Filter wear, % | 100 (10-300) | multiplier of the wear |
| Zones after a surge, h | 6 (1-48) | |
| Zones in fog | yes | the `weather` mode |
| Warnings | yes | |
| Indicator | yes | |

## Not done (later)

A "whole level" zone, an oxygen tank, filter repair, NPCs in toxic air (the `npc_affected` option of the spec),
weakening of radiation by masks (a shared protection helper with `gwd_radiation_zones`), an own filter icon.
