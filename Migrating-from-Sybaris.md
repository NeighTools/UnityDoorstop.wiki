UnityPrePatcher was made to be Sybaris compatible. However, since UPP introduces a new folder structure and new functionalities, here is a very basic guide to help migrating from Sybaris.

If you are using Sybaris, most likely you're doing that for C(O)M3D2. This guide will cover only those games -- migration for other games should be very similar.

## Migration from Sybaris 1.x

> ⚠️ UnityPrePatcher lacks Mod loader features. You can attempt to replace them with other patchers (like [ModLoader](https://github.com/Neerhom/COM3D2.ModLoader)).
>
> If you must have the Mod loader, please refrain from migrating until there is a replacement for the functionality!

1. **Back up** these: `opengl32.dll`, `Sybaris` (DLLs are enough)
2. Install UPP as per the [installation guide](./Installation). *Overwrite any files when asked*
3. **Remove `opengl32.dll`**. This is because UPP uses a much smaller `winhttp.dll` instead.
4. Move the **contents** of `Sybaris\Loader` to `UnityPrePatcher\patches`
5. Remove the following DLLs from `UnityPrePatcher\patches`:
    * `Sybaris.Loader.dll`
    * `Mono.Cecil.dll`
    * `Mono.Cecil.Inject.dll`
    * `Mono.Cecil.Rocks.dll`
    * `Sybaris.ModLoader.Patcher.dll`
6. Move the following DLLs from `UnityPrePatcher\patches` to `UnityPrePatcher\bin`:
    * `ExIni.dll`
7. Move the **contents** of `Sybaris\Plugins\UnityInjector` to `UnityPrePatcher\patches\UnityInjector`

## Migration from Sybaris 2.x

> ⚠️ Some plug-ins have hardcoded Sybaris paths, which breaks the plug-ins when migrating.
>
> Please inform about these by creating an issue.

1. **Back up** these: `opengl32.dll`, `Sybaris` (DLLs are enough)
2. Install UPP as per the [installation guide](./Installation). *Overwrite any files when asked*
3. **Remove `opengl32.dll`**. This is because UPP uses a much smaller `winhttp.dll` instead.
4. Move the **contents** of `Sybaris` to `UnityPrePatcher\patches`
5. Remove the following DLLs from `UnityPrePatcher\patches`:
    * `Sybaris.Loader.dll`
    * `Mono.Cecil.dll`
    * `Mono.Cecil.Inject.dll`
    * `Mono.Cecil.Rocks.dll`
6. Move the following DLLs from `UnityPrePatcher\patches` to `UnityPrePatcher\bin`:
    * `ExIni.dll`

### Special notes on some plug-ins and patchers

Please inform if some plug-in needs some special treatment to start working.

* **UnityInjector**: A new patcher is in the works. Currently works by having `UnityInjector.dll` and `UnityInjector` folder inside `UnityPrePatcher\patches`.

### Installing Sybaris plug-ins to UPP

Most of Sybaris plug-ins have the following structure:

```
- <Plug-in archive>
|
|- Loader
|- UnityInjector
```

These plug-ins can be installed as follows:

1. Put the contents of `Loader` to `UnityPrePatcher\patches`
2. Put the contents of `UnityInjector` to `UnityPrePatcher\patches\UnityInjector` **if** you are using the original UnityInjector plug-in (not the BepInEx version of it).

Alternatively, put all `.Patcher.dll` and other DLLs to `UnityPrePatcher\patches` and all `.Plugin.dll` to `UnityPrePatcher\patches\UnityInjector`.