# How to install the mod on your server

Look, there are many different server managers and they all use different mechanics when it comes to installing the mod, but in general you need to:

1. Download the mod from Steam. You can find the mod's page on Steam Workshop [here](https://steamcommunity.com/sharedfiles/filedetails/?id=3576065083)
2. Put it in your server's folder for mods (often just directly in the server folder)
3. Reference the mod in your launcher's mod arguments: `-mod=@TenaciousRummaging`

Here's an example StartSever.bat for a server on Windows:

```
@echo off
start DayZServer_x64.exe -config=ServerDZ.cfg -port=2302 "-mod=@TenaciousRummaging" -profiles=ServerProfile -dologs -adminlog -netlog
```
4. Start your server once, let it load properly. The mod will now write it's initial configuration JSON files in `$profile:/TenaciousRummaging/`.
5. Shut down your server and start editing the configs.

-OR-

6. Spawn the AdminStone and start adding nodes to your nodes database.

Somewhere along they way here, you probably need to read our guides on the mod's JSON config as it might not be totally self-explanatory. Its recommended to start with [the LootSettings.json guide](https://github.com/v1spern/Tenacious-Rummaging/wiki/LootSettings.json)

# How to install the mod on your gaming client (PC)
1. Go to the mod's [Steam Page](https://steamcommunity.com/sharedfiles/filedetails/?id=3576065083) and hit Subscribe.
2. In the DayZ Launcher, hit the "Mods" button on the left menu and make sure you've ticked the box on Tenacious Rummaging to load it.