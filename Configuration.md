UPP provides two configuration files: `upp_config.ini` that is used by `opengl32.dll` and `PatchLoaderConfig.json` that is used by the patcher loader.

## Initializing configuration files

To initialize configuration files, run the game once. The default configuration files will appear as follows:

* `upp_config.ini` will appear in the game's root directory (right next to `opengl32.dll`)
* `PatchLoaderConfig.json` will appear in `UnityPrePatcher`

## Options for `upp_config.ini`

Use the configuration file to enable or disable UnityPrePatcher

### Options

#### `enabled`

**Default: `true`**  
**Possible values: `true` or `false`**

Specifies whether to enable or disable UnityPrePatcher. When disabled, the game will run as if UnityPrePatcher was never installed.

#### ´loaderPath´

**Default: `UnityPrePatcher`**  
**Possible values: Any valid, existing path on the computer**

Specifies the path where `UnityPrePatcher` folder is located.  
The option can be used to reduce clutter by moving out `UnityPrePatcher` from the game's folder.

## Options for `PatchLoaderConfig.json`

Use the configuration file to configure the functionality of the patching process.  
Most of the options are for debugging and logging.

### Options

#### `debug` section

The section contains options for various logging and debugging capabilities.

##### `debug.logging` section

The logger capability of the patcher.

###### `debug.logging.enabled`

**Default: `true`**  
**Possible values:** `true` or `false`

Specify whether enable or disable patcher log creation.  
If enabled, the logs will be saved in `UnityPrePatcher\logs`.

###### `debug.logging.redirectConsole`

**Default: `true`**  
**Possible values:** `true` or `false`

Specify whether the standard output should be redirected to the logger.  
Use this to log debug messages from each patcher individually.

##### `debug.outputAssemblies` section

Patch result outputting feature. Use this to output the patched assemblies as files for debugging purposes.

###### `debug.outputAssemblies.enabled`

**Default: `false`**  
**Possible values:** `true` or `false`

If enabled, UPP's patcher loader will output the patched assembly to a file.  

###### `debug.outputAssemblies.outputDirectory`

**Default: `"UnityPrePatcher\\debug\\assemblies"`**  
**Possible values:** any valid path (absolute or relative to the **game's executable**; existing or nonexisting).

Specifies the folder where to output the patched assemblies, if `debug.outputAssemblies.enabled` is set to `true`.