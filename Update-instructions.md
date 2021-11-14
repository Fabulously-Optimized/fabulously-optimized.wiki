### CurseForge Launcher
Method 1:
1. Select _Minecraft_ from the grid or sidebar
1. On My Modpacks, hover on _Fabulously Optimized_
1. Click `⇄`
1. Select the topmost version, then `Continue`.
1. Modpack will now update. 
1. After updating you can run it and check the version difference in the bottom right corner.

Method 2:
1. Select _Minecraft_ from the grid or sidebar
1. On My Modpacks, click _Fabulously Optimized_
1. Click `⫶`, then `⇄ Change Version`.
   * Don't see that option? Go to `Profile Options` and uncheck "Allow content management for this profile". You can re-enable that after the update.
1. Select the topmost version, then `Continue`.
1. Modpack will now update. 
1. After updating you can run it and check the version difference in the bottom right corner.

### MultiMC
1. Go to [Files](https://www.curseforge.com/minecraft/modpacks/fabulously-optimized/files)
1. Click `Download` on the latest _MultiMC_ version
1. Drag the ZIP-archive to MultiMC window
1. Click that version, then `Instance folder`
1. Click the previous version, then `Instance folder`
1. Copy the important files and folders over:
   * `saves` for your local worlds
   * `resourcepacks`, if you use any (do not copy the _Mod Menu Helper_ though)
   * `screenshots`
   * `servers.dat` for your multiplayer servers
   * `options.txt`, if you want to keep your vanilla option changes
1. Close the folders and run the new version
1. If everything looks right, delete the old version

### MultiMC (auto-update)
In most cases:
1. Run the existing version, wait for the progress bar to fill up
1. Check the version difference in the bottom right corner.

To update the Fabric Loader (some mods require it):

1. Click the instance
1. Click `Edit Instance`
1. On Minecraft, select the Fabric Loader, click `Remove`
1. Click Install Fabric, click OK
1. Close the window, you can now play the game.

If there is a new Minecraft version:

1. Go to [readme](https://github.com/Fabulously-Optimized/fabulously-optimized#downloads), click "Alternative downloads"
2. Click the version number you need in the MultiMC (auto-update) section  
1. Drag the ZIP-archive to MultiMC window
1. Click that version, then `Instance folder`
1. Click the previous version, then `Instance folder`
1. Copy the important files and folders over:
   * `saves` for your local worlds
   * `resourcepacks`, if you use any (do not copy the _Mod Menu Helper_ though)
   * `screenshots`
   * `servers.dat` for your multiplayer servers
   * `options.txt`, if you want to keep your vanilla option changes
1. Close the folders and run the new version
1. If everything looks right, delete the old version

### GDLauncher
1. Right click the _Fabulously Optimized_ instance
1. Select `🔧 Manage`
1. Select `Modpack` from the right
1. Click `Select a version` and choose the topmost option
1. Click `Switch Version`
1. Modpack will now update.
1. After updating you can run it and check the version difference in the bottom right corner.

### Minecraft Launcher (the vanilla)
Currently the only way to update is to "reinstall" the pack.

1. Download and install [Fabric Loader](https://fabricmc.net/use/) (choose EXE for Windows and JAR for others; this step can be skipped if the loader hasn't updated)
1. Open Minecraft Launcher, click `Installations` and then click 📂 on the Fabric installation
1. Go to [Files](https://www.curseforge.com/minecraft/modpacks/fabulously-optimized/files) on Curseforge
1. Click `Download` the latest _MultiMC_ version of the pack
1. Open the zip file, go to _Fabulously Optimized x.x.x_ > _.minecraft_
1. Copy all folders to your .minecraft folder, if asked - replace the files
1. If you want [FO default settings](https://github.com/Madis0/fabulously-optimized/wiki/Changed-options) as well, delete `options.txt` (your vanilla options will be reset)
1. Launch the installed Fabric profile
1. If you now see "Fabulously Optimized" in the right bottom corner and its version number is newer than before, you're done!
