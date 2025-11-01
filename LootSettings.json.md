# Introduction
This config file has two parts;

**"Categories"** - here you'll configure settings for each loot category. By default, the mod generates a "general" and a "misc" category.

**Settings** - at the very bottom of the file, you'll find the global settings for the mod.

## Disclaimer
Always validate your JSON files after saving. Malformed JSON will make the mod stumble on loading, and shit will not work. Use an IDE, like VCScode, with a built in JSON validator when editing, or use an online JSON validator if that's your jam.

**Don't come running for help before you've made absolutely sure your JSON is valid.**

If your server produces a crash_*.log on start-up, which has a `[::JsonLoadFile] :: [ERROR] :: Cannot load data from "$profile:TenaciousRummaging/<configFile>.json":` line - **your JSON is not valid!**

# Categories
Example, default config:
```
    "Categories": {
        "general": {
            "CooldownTime": 1800.0,
            "HazardChance": 0.20,
            "GloveDamageMin": 5,
            "GloveDamageMax": 15,
            "Events": {
                "ZombieSpawn": {
                    "Chance": 0.0,
                    "CountMin": 1,
                    "CountMax": 2,
                    "SpawnRadius": 12.0,
                    "ZombieTypes": [],
                    "AlertNoiseStrength": 50.0,
                    "AlertNoiseRange": 30.0,
                    "FlavorText": "Your rummaging makes a lot of noise and draws immediate attention from nearby infected!"
                },
                "Smoke": {
                    "Chance": 0.0,
                    "Classname": "M18SmokeGrenade_Red",
                    "FuseSeconds": 1.0,
                    "FlavorText": "You jostle the stash and a smoke grenade hisses, flooding the area."
                },
                "Gas": {
                    "Chance": 0.0,
                    "Classname": "Grenade_ChemGas",
                    "FuseSeconds": 1.0,
                    "FlavorText": "You disturb the cache and a toxic canister pops, releasing choking gas."
                },
                "KnockOut": {
                    "Chance": 0.0,
                    "DurationSeconds": 12.0,
                    "HealthDamage": 0.0,
                    "FlavorText": "A heavy hit staggers you and you collapse unconscious."
                },
                "Shock": {
                    "Chance": 0.0,
                    "ShockAmount": 50.0,
                    "HealthDamage": 0.0,
                    "FlavorText": "A surge of electricity tears through you. Your muscles seize!"
                },
                "SirenAlarm": {
                    "Chance": 0.0,
                    "FlavorText": "An air-raid siren blares across the area!"
                }
            }
        }
    },
```

The first field after "Categories" is the loot category name, which is fully customizable by you, the admin. In the example above, we have "**general**" as the loot category name.

"**CooldownTime**" -> The cooldown, in seconds, any node with this Loot Category mapped to it will have.

"**HazardChance**" -> This value controls, in values 0.00 to 1.00 (read this as 0% to 100%), how big the chance of a player cutting themselves 
is while rummaging for loot. The default is 0.20. If the players are not wearing gloves, they will get a wound and start bleeding. If they are wearing gloves, the next two parameters comes into play and they will take a random amount of damage defined by the range in the Glove Damage parameters (below).

"**GloveDamageMin**" -> This value controls the minimum how much damage the player's gloves will sustain if the above Hazard Chance triggers. Default is 5.

"**GloveDamageMax**" -> This value controls the maximum how much damage the player's gloves will sustain if the above Hazard Chance triggers. Default is 15.

## Events

**PS**: As a general rule to remember; events will ONLY trigger on a failed Rummage attempt. On successful searches, where players find loot, OR on unsuccessful searches due to cooldown, events will NOT trigger.

**PPS**: Due to the nature of how this mod spawns zombies (randomly, in a radius), they can sometimes spawn inside 3D assets (like houses), which means they can get stuck. I didn't figure out how to solve this, so if you know a solid method for it please let me know. Thanks!

### ZombieSpawn
"**Chance**" -> This value controls the chance of this event triggering. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

"**CountMin**" -> The minimum amount of zombies to spawn if the event triggers. Default is 1.

"**CountMax**" -> The maximum amount of zombies to spawn if the event triggers. Default is 2.

"**SpawnRadius**" -> This value controls how far away zombies spawn if the event triggers. Default is 12.

"**ZombieTypes**" -> This is an array that can be configured by you, the Admin, that controls which zombies spawn when this event is triggered. By default it is empty, and will fall back to the hardcoded array of zombies (4 different ones). You can define your own zombies like this:
```
"ZombieTypes": [
     "ZmbF_BlueCollarFat_Blue",
     "ZmbF_Clerk_Normal_Blue",
     "ZmbF_DoctorSkinny"
],
```
You can find eligible zombie types in the game files, or on the official [DayZ Github Repo for types.xml](https://github.com/BohemiaInteractive/DayZ-Central-Economy/blob/master/dayzOffline.chernarusplus/db/types.xml). Search for "ZmbF" or "ZmbM" for the zombie type names.

"**AlertNoiseStrength**" -> This value controls how far away other players can hear the noise generated by the Zombie failure event. The default is set to "50.0" and is specified in meters.

"**AlertNoiseRange**" -> This value affects of many meters away the event's alert sound is heard by zombies. The default is set to "30.0" and is specified in meters.

"**FlavorText**" -> This field controls the text that is displayed in the game chat if the event triggers. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

### Smoke

This event spawns a smoke grenade on the node that's been searched. The mechanics behind it is that a smoke grenade is spawned, and then a second later the pin is pulled and the smoke starts flowing.

"**Chance**" -> This value controls the chance of this event triggering. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

"**Classname**" -> This value controls which grenade is spawned by the event. The default is "M18SmokeGrenade_Red", which can be changed for any type of grenade that requires a pin to be pulled. You can configure this event to have smoke grenades with other colors, or frag grenades (if you want to kill your players).

"**FuseSeconds**" -> This value controls the fuse length in seconds. Default is "1.0".

"**FlavorText**" -> This field controls the text that is displayed in the game chat if the event triggers. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

### Gas

This events spawns a PO-X Vial on the node that's been searched, which immediately shatters and releases its gas. The mechanics behind it is that the PO-X vial is spawned and then immediately set to Ruined state, causing it to break. 

"**Chance**" -> This value controls the chance of this event triggering. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

"**Classname**" -> This value controls which grenade is spawned by the event. The default is "Grenade_ChemGas", which can be changed for any type of item that explodes on damage. You can configure this event to spawn other items that behave like vials.

"**FuseSeconds**" -> This value controls the fuse length in seconds. Default is "1.0".

"**FlavorText**" -> This field controls the text that is displayed in the game chat if the event triggers. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

### KnockOut

This event knocks the player out cold for the configured duration. Damage can also be applied.

"**Chance**" -> This value controls the chance of this event triggering. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

"**DurationSeconds**" -> This value controls how long the player should remain unconscious in seconds. Default is "12.0".

"**HealthDamage**" -> This value controls how much damage the player should sustain when they get knocked out. Default is "0.0".

**"FlavorText**" -> This field controls the text that is displayed in the game chat if the event triggers. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

### Shock

This event shocks the players for the configured amount of shock damage. Damage can also applied.

"**Chance**" -> This value controls the chance of this event triggering. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

"**ShockAmount**" -> This value controls how much shock damage the player will get when the event triggers. Default is "50.0". A player goes unconscious at around 80 shock damage.

"**HealthDamage**" -> This value controls how much damage the player should sustain when they get knocked out. Default is "0.0".

**"FlavorText**" -> This field controls the text that is displayed in the game chat if the event triggers. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

### SirenAlarm

This event triggers a loud air-raid style alarm siren that is audible for up 1500 meters around.

"**Chance**" -> This value controls the chance of this event triggering. Accepted values are 0.00 to 1.00 (read this as 0% to 100%).

**"FlavorText**" -> This field controls the text that is displayed in the game chat if the event triggers. You can write whatever you want here, or leave it empty. If its left empty (written like `""`), the default fallback flavor text will be played. If you want no message to be displayed, insert an empty space inside the quotes like this: `" "`

# Global settings
Example, default settings:
```
    "DefaultCooldownTime": 1800.0,
    "CooldownScope": "Global",
    "DefaultGroup": "general",
    "DefaultPromptText": "Rummage here for loot",
    "NothingFoundText": "You found nothing.",
    "LootFoundText": "You find some stuff and put it beside you on the ground. (Items: {count})",
    "HazardScrapeText": "Your hands get scraped but your gloves take the hit.",
    "HazardRuinedGlovesText": "Your ruined gloves fail to protect you. You cut yourself while rummaging!",
    "HazardNoGlovesText": "You cut yourself while rummaging!",
    "DebugMode": 0,
    "EnableCsvLogging": 0,
	"Notifications": {
        "Enabled": true,
        "DurationSeconds": 5.0,
        "EnableToastIcon": 1
    }
```
"**DefaultCooldownTime**" -> This value sets the default cooldown time of nodes if nodes don't have a cooldown value configured. Numeric value, in seconds. The default is 1800, which equates to 30 minutes.

"**CooldownScope**" -> Supports "Global" or "Player". If set to "Global", cooldowns applies for everyone on the server. If set to "Player", cooldowns are specific for each player, meaning that two players can loot the same node without triggering the cooldown for each other. 

`Author's note: I encourage everyone to leave it at Global - there might be loot balance issues if everyone can loot all nodes without worrying about others looting. Also, the Global cooldown leaves a trail of nodes to be followed.`

"**DefaultGroup**" -> This controls the default loot category of new nodes when adding searchable nodes.

"**DefaultPromptText**" -> This is the default text that shows up when a player aims at a node to rummage in. If no other prompt text is specified on either Group level or Node level, this text will be what's shown. If this field is empty, we have a hard fallback in the mod's code that shows the same text as specified in the example ("Rummage here for loot"). This string has a cap of 56 letters - anything more than that will be cut off.

"**NothingFoundText**" -> This is the text that shows up when a player rummages and finds nothing. Falls back to a hardcoded "You find nothing." string if it's left empty or missing from the LootSettings.json config.

"**LootFoundText**" -> This is the text that shows up when a player rummages and finds something. It support the use of the **{count}** variable, which reads how many items are spawned on the ground next to the player. You can put **{count}** anywhere inside the string.

"**HazardScrapeText**" -> This is the text that shows up when a player triggers the Hazard Chance while wearing gloves.

"**HazardRuinedGlovesText**" -> This is the text that shows up when a player triggers the Hazard Chance while wearing gloves that are Ruined.

"**HazardNoGlovesText**" -> This is the text that shows up when a player triggers the Hazard Chance while not wearing gloves for protection.

"**DebugMode**" -> 0 or 1. If set to 1, the mod will output debug logging to the server's Script log. **WARNING**: This will create a LOT of log entries, and should not be left on for regular operation.

"**EnableCsvLogging**" -> 0 or 1. If set to 1, the mod will write another PlayerSearches log file in $profile:/TenaciousRummaging/Logs/ with CSV formatting. The regular PlayerSearches.log is always written.

"**Notifications**" -> This is an array-key for settings regarding the notification system

"**Enabled**" -> `true` or `false`. Whether the notification system should be enabled or not. It's enabled (`true`) by default. If you disable it (`false`), messages from the mod appears in the game's chat message box, at the lower left of the screen.

"**DurationSeconds"** -> 0.5 to 15.0. This controls how many seconds the notifications should be visible for on the player's screen. If you set it below 0.5 or above 15, the mod will automatically adjust it back to the default (5.0).

"**EnableToastIcon"** -> 0 or 1. This setting either enables or disables the "TR"-icon next to the messages from the mod. The default is 1. If you set it to 0, the icon will disappear.
