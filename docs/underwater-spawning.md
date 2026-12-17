# Underwater encounters

Lost Souls normally looks for air near the player. To spawn defenders only in water, set `spawnInWater` in the world's `serverconfig/lostsouls-server.toml`. A modpack can supply the same file in `defaultconfigs/` for new worlds.

```toml
[general]
spawnInWater = true
mobs = ["1=minecraft:drowned"]
```

Choose mobs that can fight underwater and that your other mods allow to spawn. This setting changes the placement of Lost Souls defenders. It leaves natural spawning, kill credit and chest locks unchanged.

## Configure individual buildings

Building data packs can set `spawninwater` to `true` for water or `false` for air. Omit the field to inherit the server setting. The same field works with `multibuildings`. Keep both building lists in the file.

For example, replace `data/lostsouls/lostsouls/buildings/zombiesonly.json` in a data pack to change the mod's bundled zombie encounters in these three building types.

```json
{
  "buildings": ["lostcities:building1", "lostcities:building2", "lostcities:building3"],
  "multibuildings": [],
  "spawninwater": true,
  "mobs": [{"name": "minecraft:drowned", "weight": 1}]
}
```

## Placement

The mob must fit underwater without colliding with blocks. With `spawnOnBlock = false` it can swim in open water. Set `spawnOnBlock = true` to require a sturdy top face immediately below it. Enabling `checkValidSpawn` also applies the mob's own obstruction check, which can reject liquids for some species.

Choose buildings with enough flooded space near the player. A dry building configured for water can stay locked because it has no valid spawn positions. Only player kills of defenders assigned to that building count toward clearing it.
