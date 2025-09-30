# How to use the AdminStone

Firstly, you have to spawn in the AdminStone somehow. You can't find this item in the game (unless you're a crazy person who added it to the server spawns).

_**Keep in mind**_ that the only gating we do for determining an Admin is that a player is holding the AdminStone in their hands. This means you can give a stone to a Player you trust to help you out with adding nodes, but don't let anyone who shouldn't have it get it.

##### _Tip: If the prompt doesn’t show, you’re probably aiming at terrain or a non-target; take a step, re-aim, or pick a different angle._

## 1) Add a Static Search Node (one specific object instance)

###### Use this when you want exactly that prop to be searchable (e.g., a single dumpster behind a store).
###### Static Nodes are good for having specific items findable in specific places. Maybe you need a specific item to be findable in just one or two locations?

1. Put the AdminStone in your hands.

2. Look at the object (crosshair on the model mesh) until you get the "**Make this specific node rummageable (Static node)**" prompt. You may have to scroll between available actions.

3. Press left mouse button to perform the "**Make this specific node rummageable (Static node)**" action.

4. The node is now added to `SearchableNodes.json` as a **Static Node**

You’ll get a text confirmation. The server saves the node with ModelName + quantized position.

## 2) Add a Class-Wide Search Node (all instances of a class)

###### Use this to make every placed instance of a class searchable (e.g., all trash containers).

###### Good for props repeated across the map (trash bins, mailboxes, bird hutches).

1. Put the AdminStone in your hands.

2. Look at the object (crosshair on the model mesh) until you get the "**Make this class rummageable (Class-wide)**" prompt. You may have to scroll between available actions.

3. Press left mouse button to perform the "**Make this class rummageable (Class-wide)**" action.

4. The node is now added to `SearchableNodes.json` as a **Class-wide Node**

All objects with that ClassName become searchable.

## 3) Add an Interior Furniture Search Node (fine-grained node inside a house)

###### Use this for cupboards, dressers, beds, etc., inside buildings.

###### This action will only appear as a prompt when looking at furniture pieces inside buildings.

1. Put the AdminStone in your hands.

2. Stand inside the building; aim toward the furniture.

3 Look at the object (crosshair on the model mesh) until you get the "**Make this furniture rummageable (Interior)**" prompt.

4. Press left mouse button to perform the "**Make this furniture rummageable (Interior)**" action.

The server records the building and a furniture token (derived from your local position/selection). Clients will only see the search prompt near that furniture spot, but across all buildings of the same type.

## _Worth noting_

###### Regarding Class-wide Nodes vs. Static Nodes

When a node has been added to `SearchableNodes.json" twice, once as a Class-wide Node and once as a Static Node, the resolver works it out in this order when a Player is rummaging:

1. Exact static match (same model key + same quantized coordinates-token for that object); it returns the Static Node.

2. Near static match (any Static Node for that model within a radius of 1.0m of the object’s position); it return the Static Node.

3. Class-wide match (an entry with `"IsClassWide": 1` in `SearchableNodes.json` for that model); is only used if no static matched.

So, after all that, if both a Static Node and a Class-wide node exist for the same object, the Static Node is selected.

**This means that if you have a node added as a Class-wide Node, and you later add an object of the same class as a Static Node, the Static Node can have it's own loot category and settings without disturbing the rest of the object class, and they can all exist at the same time.** :)

---

When you're done adding nodes, you should go configure their loot categories and other settings in [LootSettings.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/LootSettings.json), set the lootgroup and a comment on the nodes in [SearchableNodes.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/SearchableNodes.json), and define the actual loot tables in [LootGroups.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/LootGroups.json).

---

# Tips & tricks

Firstly, its highly recommended that you spin up a dedicated Test Server for adding nodes. It's not that great to do in a live environment. You can copy over your JSON files later.

**What you can do to keep track of things when you are adding nodes:**
1. Get Notepad++, or another text-editor that allows you to view a file live (tailing).
2. Enable debugging in your [LootSettings.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/LootSettings.json) (set value to 1),
3. Open the server's Script Log in your text-editor (Notepad++) and enable tailing (in Notepad++, click the Eye on the top toolbar). Leave it open to track things you do in game, which nodes you add etc.
4. Open the [SearchableNodes.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/SearchableNodes.json) file in another Notepad++ pane and enable tailing, then you can see when you add stuff that it's actually added to the file.,

Works best on a second monitor. If you don't have one, put DayZ in windowed mode and keep the text-editor window open next to it.

Also, remember that [SearchableNodes.json](https://github.com/v1spern/Tenacious-Rummaging/wiki/SearchableNodes.json) is not possible to edit while the server is running, as any edits will get overwritten. When you add a new node, copy it to a separate document if you want to keep notes about it.