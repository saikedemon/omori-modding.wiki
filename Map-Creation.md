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
Maps can be created from RPG Maker's main interface. You can either right click on the maps list toward the left or press the enter key to create a new map. You'll know if you're doing it right if the menu shown below appears.

![mapcreation](https://user-images.githubusercontent.com/87251065/218343523-b3a230e7-baf9-4532-a987-dcd0810a5a76.PNG)

The creation menu is straightforward but if you're struggling to understand it I would advise watching tutorials on how RPG Maker MV works. What's important here for Omori modding specifically is that you remember the id and the width and the height set, but if you need a refresher that information can be found toward the bottom of the screen.


![mapID](https://user-images.githubusercontent.com/87251065/218343634-55431148-0b1b-4037-a2b7-65139010b4e5.PNG)

In the image shown here, the map's id is 516, and the dimensions are 40x40 (in order of widthxheight). I recommend remembering the location of these items as you'll reference them often!

Now you have to make the Tiled map file. If you don't do this, the map will not load in game! This is usually the next step you'd want to take anyways as you can only set tiles and collision in Tiled. 

Open Tiled. A template file for maps can be found in the game's maps folder, titled `map00_Template_32x32.json`. It is highly recommended to use this file as a base for your own map, but if you're interested in learning how to create the maps from scratch a Youtube tutorial can be found [here](https://www.youtube.com/watch?v=jsTH5DHw-g0). To use the file as a base, open it then go to 
`File>Save As...` at the top left menu. You will want the save the map as map[id], in the maps folder. For example, using the map in the previously shown image, the map's name would be `map516.json`. It is important that you save the map in the maps folder and not the data folder. The data folder contains the map data from RPG Maker and not Tiled!
