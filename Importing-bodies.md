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

## Item db

Use bakkesmod to extract a list of all RL items.

1. Open Rocket League with Bakkesmod running
2. Press F6 to bring up the console.
3. Run the `dumpitems` command.
4. This creates an `items.csv` file under `rocketleague\Binaries\Win32`

## Extracting game files

1. Find the product name of the bnody in the `items.csv`. In case of the Fennec, it's `body_grain` (with the `Product_TA ProductsDB.Products.` prefix.
2. Run UE Viewer with the following flags. It will take a few seconds for it to read all the files for the first time:
```
umodel.exe -path=<RL install path>\TAGame\CookedPCConsole -game=rocketleague -uc
```
3. Once it opens, search for `body_grain`.
4. There will be two results, one that ends in `_SF` and one that ends in `_T_SF`. The `_T_SF` files contain the thumbnail images of items. Select `body_grain_SF.upk` and click on `Export`. This will export any assets found in that file.
   1. If the thumbnail is missing from the bucket, go ahead and export that too.
5. You can find the exported files in the export folder. Open an upk file by double clicking on it in UE Viewer, then click on `Tools > Open export folder`.

## Blender

1. Start with an empty project (delete everything by pressing 'A' then 'Delete').
1. Import the main body mesh () into blender `File > Import > Skeleton Mesh (.psk)`

TBC...