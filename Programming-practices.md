Here is a list of some good programming practices for the patcher.

By following these guidelines you will be able to create more portable, robust patchers for both UPP and Sybaris.

## Keep assembly dependencies low

UPP (and Sybaris) work by patching assemblies *before they are loaded* into memory. If you reference some assembly within your patcher, Mono will have to load it into memory, which prevents it from being patched.

Thus, 

* **Do not reference any assemblies you will want to patch**. If you do that, the assembly will be loaded into memory and become unpatchable! Instead, use the `AssemblyDefinition` of the assembly provided to the patcher by UPP.
* **Keep references to other assemblies to a minimum.** Remove all unused references before building your patcher. Ideally you will only have a reference to `Mono.Cecil`, `mscorlib` and some helper DLLs that are not meant for patching.

## Do not rely on UPP's or Sybaris' path structure

Many patchers and plug-ins fail in UPP because they build the paths by traversing through the game's root directory.
Instead, you can use `Assembly.Location` to get the most important paths.

Some examples:

```csharp
// Returns path to the game's "Managed" folder (where Assembly-CSharp, etc. is found)
// Based on the fact that mscorlib.dll is inside "Managed"
Path.GetDirectoryName(typeof(Assembly).Assembly.Location);

// Returns the folder where the patcher/plug-in is currently placed
// Have a habit of placing Hooks/Managed DLL in the same folder!
Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);

// Retuns the path to the Game's Root folder
// Based on the fact that the patcher is run by the game itself!
Path.GetDirectoryName(Process.GetCurrentProcess().MainModule.FileName);
```

## Have Hook/Managed in the same folder as the patcher

This will make the patcher much more portable.

## Follow the common patcher layout

The common suggested patcher layout is as follows:

* `bin` folder: put all external libraries (e.g. `ExIni.dll`, `Cecil.Inject.dll`) in here
* `patches` folder: put all patches and hooks in here
* Additional folders that are required by your plug-in
* `README.md`: Always add a README that describes your plug-in and provides a basic installation and usage guide. Markdown syntax is preferred, but not obligatory.