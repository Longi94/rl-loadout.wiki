This guide will walk you through the example of extracting a body from Rocket League and converting it into a format that's consumable by Rocket Loadout. We will extract and import the Fennec. This is only the way I do it, if you found a better way, feel free to reach out!

## Requirements

* Bakkesmod (http://bakkesmod.com/)
* The newest version of UE Viewer (https://www.gildor.org/en/projects/umodel)
* Blender 2.80 or newer (https://www.blender.org/)
  * Blender PSK import addon (https://github.com/Befzz/blender3d_import_psk_psa)
  * Install the Blender addon in this repository (https://github.com/Longi94/rl-loadout/blob/master/tools/blender/rocket_loadout_blender.py)
* Paint.NET (https://www.getpaint.net/)
  * With this plugin pack: https://forums.getpaint.net/topic/16643-dpys-plugin-pack-2014-05-04/, Alpha to 255 is the most important one.
* (optional) UE Explorer (https://eliotvu.com/portfolio/view/21/ue-explorer) with a custom DLL (https://www.dropbox.com/s/nub71g9b7qesykr/AssetExtraction.zip?dl=0), copy `Eliot.UELib.dll` to the UE explorer installation folder.
* (optional) Access to the admin page and the Google Cloud Storage bucket. Ping me on [discord](https://discord.gg/c8cArY9) for those.

## Extract

First, extract the files of the Fennec. [Read more.](https://github.com/Longi94/rl-loadout/wiki/Extracting-game-files)

## Blender

Start with an empty project (delete everything by pressing 'A' then 'Delete').

### Importing

1. Import the main body mesh (`UmodelExport\body_grain_SF\SkeletalMesh3\Body_Grain_SK.psk` file) into blender `File > Import > Skeleton Mesh (.psk)`.
2. Import the sockets (`UmodelExport\body_grain_SF\SkeletalMesh3\Body_Grain_SK.uc` file) into blender `File > Import > Unreal Scripts Sockets`. This creates a bunch of empty objects that can be used as sockets.
3. Import wheel mesh information:
    1. Press F3 and search for `Import Wheel Settings`
    2. Type in the product name, `body_grain` in case of the fennec
    3. This imports wheel and hitbox information from the [spreadsheet](https://github.com/Longi94/rl-loadout/wiki/Data).
    4. If you get an error, the body is missing from the and needs to be added manually.
    5. You should see the data in the scene properties. ![Scene properties](https://i.imgur.com/enUP99W.png)

TBC...