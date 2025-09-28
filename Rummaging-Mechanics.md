# Rummaging Mechanics
A short report on how rummaging is performed, how loot is rolled and how events/hazards are triggered.

_"Very well, let us both learn together" -Miriel, Pastor of Vows._

## 1) Cooldown gate

1. The Rummmage-action resolves which node the player targets in the order of static/class-wide first, and then interior node.

2. The mod then builds a cooldown key (and inserts it into `Cooldowns.json`) and fetches the category name (`LootGroup` in `SearchableNodes.json`) of the node in question.

3. Further on it looks up the category cooldown, `CooldownTime` per category in `LootSettings.json`,  and `CooldownScope` (global vs player).

4. Then, if the node is on active cooldown, it shows a randomized message from LootGroups.json, defined in each category's `cooldownMessage`array. This returns immediately, and there is no roll, no events, and no loot happening. Only a text message is displayed for the player to enjoy.

## 2) Attempt a roll (success vs. fail)

1. If the node is not on cooldown, it will attempt a roll. To do this, it first needs to read the category chance rules so it loads the loot group definition for the category in `LootGroups.json`. 

It interprets `chance` in two modes, depending on how the admin has written their config:
* If chance <= 1.0, it’s treated as a fraction (e.g., 0.70 → 70%).
* If chance > 1.0, it’s treated as a percentage as-is (e.g., 35 → 35%). 
Values are then clamped to [0, 100].

2. Meanwhile, the node cooldown is started before the roll happens. This means that even failures consume the cooldown window, and this is by design so that a player cannot attempt to Rummage a node more than once per cooldown cycle.

3. Now the roll happens. It rolls once: an integer 0 to 100, which is then scaled to 0.00 - 1.00 in steps of 0.01. We now have a `result` value that can be evaluated against the loot category's `chance` value. The roll fails if the `result` is bigger than the `chance`.

On a fail, the mod will show the player a short “You found nothing.” message, and it will now continue to evaluate if a failure event triggers, and at the same time it runs the hazard logic (glove damage/bleed) for the category.

If a player is really unlucky, they can fail the loot roll, succeed on the Hazard roll that gives them a wound, AND succeed on the Failure Event roll which perhaps spawns a gaggle of zombies on their tail, or knocks them out cold. Fun stuff :)

## 3) Item count on success

If the roll `result` is less than the loot category's `chance`, the mod must now evaluate how many items that will drop. It first looks up the category's `minItems`/`maxItems` values, and then does a random roll to determine the amount of items. 

If `minItems` is 0, it’s possible to end up with 0 actual spawns—that’s handled below. Talk about having a nasty admin.

## 4) Weighted item selection per spawn attempt - _**this is where it gets interesting!**_

1. The mod starts with the group’s item list, taken from the items array in the chosen category in `LootGroups.json` (where each item has a type and a weight).

2. It then cleans the weights, meaning it treats any negative weights as 0 (that item can’t be picked). Zero weight means “never pick this,” but it can stay in the list.

3. Onwards, it adds up the weights: `total weight` = `sum of all item weights that are bigger than 0)`. This is the golden value of the weighting system.

4. If `total weight` is 0 or smaller, there’s nothing to choose from and this attempt yields no item. It can happen if the admin has written every item to have 0 weight. (I don't know why anyone would do this, but the logic can handle it.)

5. Now, imagine you're at the carnival and we're playing “tickets in a hat”:
* Think of each item’s weight as how many tickets it has in the hat. If an item's `weight` value is 30, it has 30 tickets in the hat.
* Imagine that ItemA has 10 tickets (tickets no. 0-9), ItemB has 30 tickets (tickets no. 10-39), and ItemC has 60 tickets (tickets no. 40-99), for a total 100 tickets in the hat (yes, we start at zero. I know the carnival wouldn't do this..)
* We now draw one random ticket and get a number (let's call it `x`). If this number falls within the ticket numbers of ItemA we get that item, of ItemB we get that item, and so on.

Programatically, it goes through the items in the order they appear in the list and keeps a running `sum`.

After adding each item’s weight to `sum`, it checks that: if `sum` > `x`, then pick this item.

Example cut points with A=10, B=30, C=60:

`x = 0..9 → A (10/100 chance)`

`x = 10..39 → B (30/100 chance)`

`x = 40..99 → C (60/100 chance)`

6. After weighting is done, it will spawn the picked item. When an item is picked, it will try to create it in the world near the player. If creation fails (bad class, blocked, etc.), that attempt produces no item (sorry, there’s no reroll. This is just a failsafe to not break anything further.). If this happens (you succeed on a rummage, but no loot spawns), check your item arrays in the JSON configs.

7. Before finalizing the spawn it applies any per-item overrides, like `MinHealth`/`MaxHealth` and, for items with quantity, `MinQuantity`/`MaxQuantity`.

8. If there are more items to spawn, the mod then repeats this process (steps 1-7). Notice that the same item can spawn twice; there is no logic that prevents duplicate items from spawning. (Sumbit this as a feature request if you really, really need it).

## 5) Post rummage success

After the Rummage success is evaluated, and that whole loop is done, there are a few things that can happen:
* If Rummaging failed and the player is showed the “You found nothing.” text string, then the failure event evaluation logic is triggered, as well as the  hazard logic.
* Or, the player found some stuff. The mod prints a “You find some stuff…” text message with the count, and plays a short “loot found” audio sting. And then, it actually runs the hazard logic! (it can still nick your gloves/hands on success, depending on configured `HazardChance` (`LootSettings.json`) and glove state).

## 6) Failure events & hazards

1. On a Rummage failure (explicit fail; "You found nothing." text message), the Failure Event Trigger may do either:

* A Zombie spawn event (spawns `CountMin`-`CountMax` zombies around you; immediately aggroes spawned zombies + nearby zombies within `AlertNoiseRange`).
* Smoke event (a smoke grenade, or other custom configured pin-type grenade)
* Gas (PO-X vial, or other custom configured "explodes-on-ruined-state" type of item)
* Shock (player receives configured amount of shock and/or health damage)
* KO (player is knocked unconscious for configured amount of seconds)
* Siren-Alarm (a loud air-raid type siren alarm plays, alerting other players within 1500 meters)

All these events are configurable per loot category, and is set in the `LootSettings.json` file.

2. Lastly, we have the Hazard mechanic. The Hazards logic (glove damage/bleed) run independently on both success and failure:

The `HazardChance` value is treated like a `Chance` value, and the roll is evaluated just like the loot roll is. A higher roll than `HazardChance` = No hazard to the player, a lower roll than `HazardChance`s value = hazard to the player.
 
* if the player has intact gloves, they take randomized damage defined by `GloveDamageMin` and  `GloveDamageMax`, set per category in `LootSettings.json`
* if the player's gloves are ruined, or they have no gloves, the receive a bleeding wound.

---

That's about it. Feel free to contact me on Discord if you have questions :)