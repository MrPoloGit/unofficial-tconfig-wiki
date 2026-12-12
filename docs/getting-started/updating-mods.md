# Updating Mods for New tConfig Versions

This is a simple, clean tutorial on how to rebuild modpacks against the latest version of tConfig, for anyone who has difficulty doing so. Note that this only works in cases where the mod itself doesn't need to be edited to support the latest version, which is rarely needed.

## Requirements

- tConfig installed correctly and working. Note that tConfig might need to be run as an admin to install all the files correctly. Make sure you have `ModPack Builder.exe` in your main Terraria folder (generally `C:\Program Files (x86)\Steam\steamapps\common\Terraria`) or a shortcut to it on your desktop (tConfig can create this automatically during installation).
- The source files of the modpack you want to rebuild. You can't recompile a modpack without its sources. Sources can usually be found in the modpack's archive, or downloaded separately.

## Setting up the Environment

The first thing you need to do is make sure your mod environment is set up correctly so that tConfig will detect it. This guide assumes tConfig was installed correctly; see the [Install Guide](install-guide.md) for more info.

1. Navigate to `C:\Users\<you>\Documents\My Games\Terraria\`.
2. There should be a folder inside called `Modpacks`. Open it. If it doesn't exist, create a new folder with that name.
3. Extract the mod's sources folder into the `Modpacks` folder. Sources can come as a separate download, or bundled inside the modpack itself. If a modpack has no separate sources folder, try opening its `.obj` file with WinRAR or a similar archive tool.

## Transferring your Source Folder

What you need to do now is drag the source folder into your `ModPacks` folder. As an example, we'll use Yoraiz0r's Dual Wield mod.

1. Download the mod from wherever it's hosted - generally a `.rar` or `.zip` file. Open it with WinRAR or a similar tool (7-Zip or WinZip work fine too). You should see something like three files inside: the source folder, the mod's `.obj` file, and the mod's installer. What you need is the source folder.

   (The original guide included a screenshot of this extracted archive here.)

2. Drag the source folder into your `ModPacks` folder.

   (The original guide included a screenshot of the `ModPacks` folder with the source folder added here.)

3. With the source folder in your `ModPacks` folder, run the ModPack Builder and compile it. The ModPack Builder can be found in your Terraria main folder (`C:\Program Files (x86)\Steam\steamapps\common\Terraria`) or through the desktop shortcut created during tConfig's installation.

   (The original guide included a screenshot of the ModPack Builder listing the source folder here.)

4. Enter the number of the mod you want to build in the ModPack Builder and press Enter. The builder will check the number you entered and build the mod linked to it.

   (The original guide included a screenshot of the build in progress here.)

5. Watch for the mod going through the compiling process. Check that a highlighted line appears at the end - this means the compile succeeded. If there are any errors, the builder will show them (usually as a large wall of error-log text that's easy to notice), and that final line will be missing. See the [Error Compendium](../guides/error-compendium.md) if you run into compile errors.

Once it's done, your mod is ready to load. You should now see two new files in the `ModPacks` folder with the same name as the source folder, which means the process completed correctly. You can now run tConfig and enjoy your updated mod.

Note: if you get a compiling error, it means the mod cannot be recompiled for the latest version of tConfig without editing its sources. If this happens, please let the mod's author know about it.

## See also

- [Install Guide](install-guide.md)
- [Error Compendium](../guides/error-compendium.md)
