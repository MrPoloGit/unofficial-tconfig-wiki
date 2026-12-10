# Install Guide

tConfig is very easy to set up, but you must follow the directions carefully, otherwise some things may not work. You will need a legitimate copy of Terraria purchased through Steam.

## Installing tConfig

Please note: most antivirus software will report tConfig as a potential threat. This is simply because the software doesn't recognize it. You will have to disable your antivirus temporarily to install tConfig. Never run any programs you don't trust!

1. Download the latest version of tConfig.
2. Run the installer and extract it to `C:\Program Files (x86)\Steam\steamapps\common\Terraria\`.
3. Create desktop shortcuts for the following, which the installer places in that folder:
   - `tConfig`
   - `ModPack Builder`
   - `tConfigServer`

## Updating tConfig

Updating tConfig is very straightforward. Assuming you have an existing version installed correctly, you simply need to download the latest version and run the installer again - it will patch the files it needs to. If everything went smoothly, you should be able to enjoy the latest version.

If you have a modpack that stops working after an update, see [Updating Mods for New tConfig Versions](updating-mods.md) for how to recompile it against the new version.

## Uninstalling tConfig

Warning: all your mods are in the same directory as your player and world saves! Be very careful when removing them, or you may accidentally delete your saves. This is another reason it's strongly recommended that you back things up before modding.

To perform a clean uninstall of tConfig (to completely remove it from your system), make sure you remove all of the pieces covered below - the installer, your mods, and any save data you don't want to keep - rather than just deleting the main folder.

## Managing Mods

### Installing a Mod

1. Download a Modpack for the mod you wish to use.
2. Place the Modpack in `C:\My Documents\My Games\Terraria\ModPacks` (`C:\Users\[user name]\Documents\My Games\Terraria\ModPacks` on Windows 7).
3. The mod is now installed, but it must be enabled.

### Enabling a Mod

1. Launch the game.
2. Go into tConfig Settings from the main menu.
3. Enable the mod by checking it in the list.

### Deleting a Mod

1. Find the mod in the ModPack folder, located at `C:\My Documents\My Games\Terraria\ModPacks`.
2. Delete the mod. It will no longer show in the options menu.

Note: please be careful when deleting, as you may be unable to restore a deleted file.

### Creating a Mod

Refer to the various tutorials for making your own content, and download the ModPacks Builder (used to compile a mod so it will run in Terraria) - it's included with the main tConfig install.

## Managing a Server

Running a server with tConfig is almost identical to running one in vanilla Terraria. There are two main ways to set it up:

### Port Forwarding

When you have admin rights to your router, you can configure it to allow traffic through on certain ports. See [Port Forwarding](port-forwarding.md) for a more in-depth guide.

### Hamachi

Using Hamachi requires administrator rights to your own computer to install it.

---

Regardless of the method chosen, enable your mods in Terraria, then start `tConfig_Server.exe` from the Steam folder. This will allow others to connect using the mods.

Please note: everyone connecting will need the same versions of Terraria and tConfig, but the server will sync the mods to a client automatically, provided that client has the same version of tConfig and Terraria.

## See also

- [Port Forwarding](port-forwarding.md)
- [Updating Mods for New tConfig Versions](updating-mods.md)
- [Resources](resources.md)
