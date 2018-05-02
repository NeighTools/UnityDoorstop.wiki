Currently UnityPrePatcher provides exactly the same patching interface as Sybaris.  
While under the hood UPP functions a bit differently from Sybaris, from the patcher developer's perspective, UPP functions exactly the same way as Sybaris.

Here is a basic guide to write a patcher.

## Requirements

To write a patcher, you will need the following tools:

* A compiler capable of compiling for .NET 3.5.
    * Alternatively, and IDE -- Visual Studio 2017 will do fine
* Mono.Cecil 0.10 (comes packaged with UPP inside `UnityPrePatcher\bin`)
    * Add as a reference to the project

## Sybaris patchers

This is the "original" way to write patchers that is compatible with Sybaris

### Patcher structure

A *patcher DLL* is a .NET 3.5 assembly that contains one or more *patchers*.

UPP considers a *patcher* as any type (i.e. class) that has the following two members:

* `static string[] TargetAssemblyNames;` -- A string array that contains names of the assemblies to patch (including the `.dll` extension).
* `static void Patch(AssemblyDefinition)` -- A method that is called once for each requested assembly. The parameter is the assembly's contents.
    * The method might not get the assemblies in the exact same order as specified in `TargetAssemblyNames`! Make sure to check which `AssemblyDefinition` is being provided!

### Example patcher

```csharp
using System;
using System.IO;
using System.Linq;
using System.Reflection;
using Mono.Cecil;
using Mono.Cecil.Cil;
using MethodAttributes = Mono.Cecil.MethodAttributes;

namespace BepInEx.UPP.Patcher
{
    public static class BepInExPatcher
    {
        /// <summary>
        ///     A list of assemblies to be patched.
        /// </summary>
        public static string[] TargetAssemblyNames = {"UnityEngine.dll"};


        /// <summary>
        ///     Patch the provided assembly.
        /// </summary>
        /// <remarks>
        ///     This is called on each requested assembly separately.
        ///     Thus if you have multiple assemblies specified in <see cref="TargetAssemblyNames" />, you need to check which one
        ///     you are currently patching.
        /// </remarks>
        /// <param name="assembly">One of the requested assemblies.</param>
        public static void Patch(AssemblyDefinition assembly)
        {
            // All console messages will be seen in the log (if enabled)
            Console.WriteLine("Doing some patching!")

            // Get a reference to Console.WriteLine
            MethodInfo consoleWriteLine = typeof(Console).GetMethod("WriteLine", new Type[] { typeof(string) });
            MethodReference consoleWriteLineMethod = assembly.MainModule.ImportReference(consoleWriteLine);

            // Get Application type found in UnityEngine.dll
            TypeDefinition sceneManager = assembly.MainModule.Types.First(x => x.Name == "Application");

            // Create a constructor for the type (since there is no constructor defined for it)
            TypeReference voidType = assembly.MainModule.ImportReference(typeof(void));
            MethodDefinition cctor = new MethodDefinition(".cctor",
                                                          MethodAttributes.Static
                                                          | MethodAttributes.Private
                                                          | MethodAttributes.HideBySig
                                                          | MethodAttributes.SpecialName
                                                          | MethodAttributes.RTSpecialName,
                                                          voidType);

            // Write some custom IL
            ILProcessor ilp = cctor.Body.GetILProcessor();
            ilp.Append(ilp.Create(OpCodes.Ldstr, "Hello, Unity!"));
            ilp.Append(ilp.Create(OpCodes.Call, consoleWriteLineMethod));
            ilp.Append(ilp.Create(OpCodes.Ret));

            // Add the constructor to the Application type
            sceneManager.Methods.Add(cctor);
        }
    }
}
```