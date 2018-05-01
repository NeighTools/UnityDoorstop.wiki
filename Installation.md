## Requirements

To use UnityPrePatcher, you will need

* A Unity game

> ⚠️ 
> UnityPrePatcher does not come with any patchers preinstalled!
> To install plug-ins check out the [plug-in installation guide](./Installing-patchers)

## Download the tool

You can get the latest distribution from the [releases](https://github.com/NeighTools/UnityPrePatcher/releases).
Alternatively, you can [build the tool]() directly from the source code.

> ⚠️
> Note that UnityPrePatcher comes in two versions: x86 and x64. Pick the right version depending on the game's executable.

## Installing the tool

To install the tool, do the following:

0. **IF YOU ARE MIGRATING FROM SYBARIS**: follow the [migration guide](./Migrating-from-Sybaris).
1. Put `opengl32.dll` into the game's root directory (where the game's executable is).
2. Place `UnityPrePatcher` along with its contents into the game's root directory.

In the end, your game folder should look something as follows:
```
<Game Directory>
|
|- (Game-related folders)
|- <GameName>_Data
|- <GameName>.exe
|- opengl32.dll
|- UnityPrePatcher
    |
    |- bin
    |- patches
    |- logs
    |- PatchLoaderConfig.json
```

If you don't have the `_Data` folder nor the game exe, most likely you're installing in the wrong folder!

And you're done 👏. 

## Next steps

You can launch the game as you normally would, and UnityPrePatcher should work. However, since there are no patchers installed, you will not see any differences in the game.

Next, read how to [install patchers]().
