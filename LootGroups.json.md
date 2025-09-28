# Introduction
This JSON file contains the actual loot groups you map to the searchable nodes.

## Disclaimer
Always validate your JSON files after saving. Malformed JSON will make the mod stumble on loading, and shit will not work. Use an IDE, like VCScode, with a built in JSON validator when editing, or use an online JSON validator if that's your jam.

**Don't come running for help before you've made absolutely sure your JSON is valid.**

# Loot groups

Default file / example file:
```
{
	"groups": {
		"general": {
			"chance": 0.70,
			"minItems": 1,
			"maxItems": 2,
  			"cooldownMessage": [
				"This spot looks like it has been recently searched.",
				"Fresh scuff marks - someone beat you to it.",
				"Too tidy. Someone picked through here already."
			],
			"items": [
				{ "type": "Rag", "weight": 50, "MinHealth": 0.70, "MaxHealth": 0.90, "MinQuantity": 2, "MaxQuantity": 6 },
				{ "type": "Matchbox", "weight": 25, "MinHealth": 0.20, "MaxHealth": 0.50, "MinQuantity": 1, "MaxQuantity": 12 },
				{ "type": "DuctTape", "weight": 25, "MinHealth": 0.80, "MaxHealth": 1.00, "MinQuantity": -1, "MaxQuantity": -1 }
			]
		},
		"misc": {
			"chance": 0.50,
			"minItems": 1,
			"maxItems": 3,
  			"cooldownMessage": [
				"Fresh feathers and footprints - this coop was checked moments ago.",
				"Empty scraps and a bent latch. Someone just searched here.",
				"You spot disturbed dust; it's been picked clean."
			],
			"items": [
				{ "type": "Paper", "weight": 30, "MinHealth": 0.20, "MaxHealth": 0.90, "MinQuantity": -1, "MaxQuantity": -1 },
				{ "type": "Bone", "weight": 20, "MinHealth": 0.15, "MaxHealth": 0.50, "MinQuantity": 1, "MaxQuantity": 3 },
				{ "type": "MetalWire", "weight": 10, "MinHealth": 0.20, "MaxHealth": 0.60, "MinQuantity": -1, "MaxQuantity": -1 },
				{ "type": "WaterBottle", "weight": 15, "MinHealth": 0.10, "MaxHealth": 1.00, "MinQuantity": 1, "MaxQuantity": 50 }
			]
		}
	}
}

```

## Parameter explanation

**Name** -> The first field after `"groups": {` is the name of the loot category. By default, the mod generates two loot categories - "general" and "misc". This name MUST BE IDENTICAL across all the three configuration JSON files, else your settings won't work.

### Loot group parameters

"**chance**" -> This value controls the chance of a loot success when the player is rummaging. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

"**minItems**" -> The minimum amount of items to spawn on a loot success. This can actually be set to 0, to have a success spawn no loot (if you're evil).

"**maxItems**" -> The maximum amount of items to spawn on a loot success.

"**cooldownMessage**" -> This field controls the text that is displayed in the game chat if the node is on cooldown when a player rummages it. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

"**items**" -> This holds the actual loot table array. See below for details.

### Category Loot Table

"type" -> The programmatical name of the item. Reference the [official types.xml](https://github.com/BohemiaInteractive/DayZ-Central-Economy/blob/master/dayzOffline.chernarusplus/db/types.xml) for the correct item names. A typo here will not break the mod, but the item will never spawn.

"weight" -> This value tells the internal roll engine how high this item should be considered when choosing an item to spawn on a rummage success. Accepts values 0 to 100, where a 0 will never get chosen and a 100 will always get chosen.

"MinHealth" -> This value controls which condition the item spawns in, setting a minimum health value for the item to have when it spawns.

"MaxHealth" -> This value controls which condition the item spawns in, setting a maximum health value for the item to have when it spawns.

```
Note: Here's a short guide: 
Pristine: 70 - 100, 
Damaged: 30 - 50, 
Badly Damaged: 1 - 30, 
Ruined: 0.
```

"MinQuantity" -> This value is for controlling the minimum amount of an item's internal store it can spawn with. 

"MaxQuantity" -> This value is for controlling the maximum amount of an item's internal store it can spawn with.

```
Note:
You need to look up the correct Min/Max Quantity for the item you're configuring this loot table entry for. 
For example, the Vitamin Bottle has a maximum quantity of 50, and should not be configured with a MaxQuantity above that number.
The default value here is "-1", which is the value that should be set for any item without an internal store, like for example a Shovel.
```

## Additional information

If you wonder how the actual spawning mechanics work, there is a dedicated wiki page for that.