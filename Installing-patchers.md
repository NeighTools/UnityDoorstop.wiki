Patchers are (relatively) small DLL files that contains the assembly patching code. A patcher's file name *always* ends with `.Patcher.dll`!

UnityPrePatcher loads the patchers very early in the game's startup and applies them on the game's assemblies in-memory. This way the original DLLs are never modified, which makes UnityPrePatcher very easy to remove or update.

Since patchers are created by other developers, there might be differences in the installation process.

Below, a *generic* patch installation process is outlined.  
**Always follow the patcher creator's guides first!**

## Structure of a plug-in/patcher

A common patcher will contain

* One or more **patcher DLLs** that have `.Patcher.dll` in the file name.
* Zero or more **hook/managed DLLs** that the patcher might inject into the game. They don't have any name requirements.
* Zero or more **helper libraries** that can be used by any patcher to carry out some common tasks.

## Installing a patcher

To install the patcher, do the following:

1. Put all patcher DLLs (the ones that end with `.Patcher.dll`) into `UnityPrePatcher\patches`.
2. Put all hooks/managed DLLs into `UnityPrePatcher\patches`.
3. Put all helper libraries into `UnityPrePatcher\bin`.

> 🤔 *What if I don't know which DLL is which?*
>
> When in doubt, put **everything** into `UnityPrePatcher\patches`. This will clutter the UPP directory layout, but it will **always work**.

## Testing the patcher

Run the game to test if everything is working fine. 

Additionally, you can check the logs saved in `UnityPrePatcher\logs`. After launching the game, pick the newest one and look for a line like this:

```
[Info] Adding <Patcher>.<Something>
```

where `<Patcher>` is the name of the patcher DLLs. If there is such a line, the patcher was found and loaded successfully. 

If there are any lines that start with `[Error]`, check that you have followed the installation guide, and attempt to report the issue to the patcher creator.
