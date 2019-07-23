Rocket League uses Unreal and meshes and textures can be extracted from upk files using UModel. However RL files are encrypted, you have two options.

1. Use a [modified version of UModel](https://github.com/AltimorTASDK/UModel/releases/tag/rocketleagueauto) that decrypts RL files.
2. Use the [original UModel](https://www.gildor.org/en/projects/umodel) along with along with [RLUPKTool](https://github.com/AltimorTASDK/RLUPKTool). Drag the encrypted upk onto RLUPKTool to decrypt them.

The first optiont might still fail with a few files, you might want to try the second option in that case.

All this was made possible thanks to [Gildor](https://www.gildor.org/en/about) and [AltimorTASDK](https://github.com/AltimorTASDK)

## UModel

* Set the path to where the cooked game files are, like `...Steam\steamapps\common\rocketleague\TAGame\CookedPCConsole`.
* Select 'Override game detection' and select Unreal engine 3 and Rocket League.
* Leave all other options and click on 'OK'.
* UModel might take a few seconds to read all the files.
* Find the file you want to extract from and double click on it to view its contents (files ending in _T_SF are all thumbnails of items).
* Find the mesh or texture you want to extract with PageUp/PageDown buttons.
* Extract with `Tools/Export current object`.
* Extracted files will be in a folder called `UmodelExport` in UModels working directory.

Since UModel might crash you may want to create a script/shortcut to launch UModel with the correct configuration:
`umodel.exe "-path=C:\Program Files (x86)\Steam\steamapps\common\rocketleague\TAGame\CookedPCConsole" -game=rocket`