# Introduction
This configuration file keeps track of node cooldowns, and is for the most part fully automated.

Cooldowns gets stored in either the `global` field, or in the `player` field - dependant on which `CooldownScope` is set in the [global loot configuration](https://github.com/v1spern/Tenacious-Rummaging/wiki/LootSettings.json).

As the array gets populated with cooldowns, you, the admin, can open the file and delete any cooldowns you don't want to apply. Note that this can only be done when the server is shut down as the actual running cooldown database is kept in memory.

_The other fields are for the mod's internal use and should not be tampered with._

To purge cooldowns, follow this simple procedure:
```
1. Shut down the server

2. Open /TenaciousRummaging/Cooldowns.json

3a. If your server is set up to use Global cooldowns: Delete all NodeKeys between the curly-brackets ({ }) in ""global": { }""

3b. If your server is set up to use Player cooldowns:

* If you want to delete cooldowns for a specific player: 
    Delete all NodeKeys between the curly-brackets ({}) in the ""keys": { }" array under the relevant ""id":"

- OR - 

* If you want to delete cooldowns for ALL players: 
    Delete everything between the squared brackets ([ ]) in ""players": [ ]"

4. Save the file

5. Start your server. No more cooldowns :)
```

## Disclaimer
Always validate your JSON files after saving. Malformed JSON will make the mod stumble on loading, and shit will not work. Use an IDE, like VCScode, with a built in JSON validator when editing, or use an online JSON validator if that's your jam.

**Don't come running for help before you've made absolutely sure your JSON is valid.**

## Cooldown examples & parameter explanation

### Default config
```
{
    "version": 1,
    "world": "chernarusplus",
    "saved_at_utc": "",
    "global": {},
    "players": []
}
```
"**version**" -> File format version. Current code expects `1`, any other value will be ignored.

"**world**" -> The map name. If this doesn't match the running world, the file will be ignored on load and will have to be manually deleted by an admin (you!) for the mod to start tracking cooldowns again.

"**saved_at_utc**" -> Currently not in use, reserved for future feature.

"**global**" -> Array for global-scope cooldowns.

"**player**" -> Array for of rows for player-scope cooldowns.

### Node keys

An "outside" node cooldown in the `global` scope (default scope) looks like this:

`"O:chernarusplus:garbage_pile4:124|12|538": 60000`

An "interior" node cooldown in the `global` scope looks like this:

`"I:chernarusplus:land_house_1w01:1024|819:12|4": 60000`
- O or I, just a marker for whether it's a static-node/class-wide node or interior node.
- ModelName
- Coordinates
- Time until cooldown clears, in milliseconds remaining.

#### The cooldown array when the CooldownScope is set to Global
```
  "global": {
    "O:chernarusplus:garbage_pile4:124|12|538": 1740000,
    "I:chernarusplus:land_house_1w01:1024|819:12|4": 60000
  },
```

#### The cooldown array when the CooldownScope is set to Player
```
  "players": [
    {
      "id": "76561198000000000",
      "keys": {
        "O:garbage_pile4:220|16|441": 820000,
        "I:chernarusplus:land_house_1w01:1024|819:12|4": 55000
      }
```
The key difference is that each Player (sorted by the `id` field) has their own array of cooldowns saved, the rest is identical as the same NodKeys are saved for cooldown-tracking.

### Regarding time values & lifecycles of these

Values stored are milliseconds remaining (`remaining_ms`), not absolute timestamps. This makes it easier to work with!

**On save, when the server shuts down**: the system converts each in-memory `expiry` to `remaining_ms` = `expiry - now`, and only writes entries with `remaining_ms` when its bigger than 0.

**On load, when the server starts**: it reconstructs expiries as `expiry` = `now + remaining_ms`. Non-positive values are discarded.

This should avoid clock skew and makes the file portable across restarts. This also protects against players trying to loot high-value nodes right before restart, with the hopes of that node being off cooldown once the server comes back up. Nu-uh!
