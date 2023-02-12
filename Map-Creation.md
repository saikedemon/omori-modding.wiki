# Required Tools
To start creating custom maps (or editing vanilla ones) you will need a few things:
* RPGMAKER MV (for data editing)
* Tiled (for tile editing)
* Playtest copy of the game assets ([see the mod workspace page](https://github.com/saikedemon/omori-modding/wiki/Mod-Workspace-Setup))

# Setting Up Tiled
As stated on the resources page, Tiled is the application of the game's maps and tilesets. Note: This is the visual aspect of the maps, the data and events stored in the maps are accessed via RPGMAKER.

## Tiled 1.0.3
This is an older version of Tiled, and it is the version that is the most stable out of the box for omori modding. You just [follow the instructions here](https://github.com/mapeditor/tiled/releases/tag/v1.0.3) to install it and you're ready to make maps!

## Later Versions of Tiled
For any versions of Tiled beyond 1.0.3, more specifically the latest version, the maps created on it will be unstable when put into the game. [The latest version is linked here.](https://github.com/mapeditor/tiled/releases/latest). To correct this there are a few things you will have to do.

First, Download the `TerrainTiles.json` file found [here](https://github.com/FoGsesipod/Terrain-Fix), and replace it with the one in your playtest copy. The file should be located in the "maps" folder.

Next, download the Tiled Map Fixer plugin on the page linked [here](https://gist.github.com/rphsoftware/51cc72721c25eeea54de50850abd8ea6) to the `js/plugins` folder.

The maps should now work fine on your playtest copy and when packaged into a proper mod!

# Creating a New Map
Maps can be created 