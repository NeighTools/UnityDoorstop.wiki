Here is a list of some good programming practices for the patcher.

By following these guidelines you will be able to create more portable, robust patchers for both UPP and Sybaris.

## Keep assembly dependencies low

UPP (and Sybaris) work by patching assemblies *before they are loaded* into memory. If you reference some assembly within your patcher, Mono will have to load it into memory, which prevents it from being patched.

Thus, 

* **Do not reference any assemblies you will want to patch**. You can use strings and Cecil to traverse through the assembly's content easily.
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