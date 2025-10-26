# Introduction
This config file is the database that contains all nodes that you, the admin, make rummagable (searchable) on your server.

The file starts out empty, and will only contain nodes after you add some yourself. You can either do this by adding nodes via the in-game AdminStone tool, or you can coy someone else's JSON. The choice is yours.

Regardless of how you choose to do this, once you have nodes in your SearchableNodes.json, you need to set the LootGroup parameter to link it to one of your configured loot groups. More on that below.

## Disclaimer
Always validate your JSON files after saving. Malformed JSON will make the mod stumble on loading, and shit will not work. Use an IDE, like VCScode, with a built in JSON validator when editing, or use an online JSON validator if that's your jam.

**Don't come running for help before you've made absolutely sure your JSON is valid.**

If your server produces a crash_*.log on start-up, which has a `[::JsonLoadFile] :: [ERROR] :: Cannot load data from "$profile:TenaciousRummaging/<configFile>.json":` line - **your JSON is not valid!**

# Searchable Nodes

Once you add a node, an entry in the SearchableNodes.json will look like this:
```
    {
        "IsClassWide": 1,
        "ClassName": "1136264",
        "ModelName": "garbage_pile1",
        "Position": "<0.000000, 0.000000, 0.000000>",
        "LootGroup": "garbage",
        "Comment": "This is a common garbage pile",
	"PromptText": "Get your hands dirty in the garbage pile"
    }
```

"**IsClassWide**" -> This is a marker to tell the mod if the node is a Class Wide node or a Static Node.

"**ClassName**" -> This is the DayZ config class of the target object. For Class-wide nodes, it is the selector. For Static nodes, it is used for reference/validation and can be used as a fallback by the mod, but is not required. For Interior nodes (furniture), it is the parent building's class. The Interior node itself is handled separately, but it uses ClassName to anchor it to the building type.
You, as an admin, should probably just let the AdminStone handle this field, although you can always experiment.

"**ModelName**" -> This is the object's P3D model path. Static Nodes and Class-wide nodes use this field for validation. Interior Nodes doesn't need this field either, but populates it with a token (`__interior_tok__`) to make it more visible that the node entry is an Interior object.

"**Position**" -> World position for the node's anchor. Static Nodes uses this as an instance anchor to determine which node it is in the world. Class-wide nodes ignores this field. Interior Nodes uses this field as position map for interor coordinates of it's parent's class - i.e. the building's internal coordinates.

"**LootGroup**" -> Contains the name of the loot group that should have it's loot spawn when this node is rummaged. Must exists in [LootGroups.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/LootGroups.json) to work!

"**Comment**" -> The Comment-field is intentionally left blank, and is there to allow admins to store a comment on the node. (Myself I find it useful to describe the node so it's easier to remember wth the node is).

"**PromptText**" -> This is the text that shows up when a player aims at a node to rummage in. If nothing is specified here, the prompt resolve will fall back to the Group setting first, and then to the Default setting. This string has a cap of 56 letters - anything more than that will be cut off.

## Examples

### Minimal configs for each type of node

#### Static Node
```
{
  "IsClassWide" 0,
  "ClassName": "",
  "ModelName": "misc_postbox1",
  "Position": "7425.42 8.30 2543.77",
  "LootGroup": "mail-box-loot"
}
```
#### Class-wide Node
```
{
  "IsClassWide" 0,
  "ClassName": "1234488",
  "ModelName": "garbage_pile1",
  "Position": "",
  "LootGroup": "garbage"
}
```
#### Interior Node
```
{
  "IsClassWide" 0,
  "ClassName": "land_house_2w02",
  "ModelName": "__interior_tok__",
  "Position": "0 -3 -2",
  "LootGroup": "general"
}
```