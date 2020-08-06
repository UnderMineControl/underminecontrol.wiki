# Manual Installation
Installing UnderMineControl is pretty simple. It also comes with an Example mod pre-installed so you can check if it's working.
1. Download the latest release of [UnderMineControl](https://github.com/calico-crusade/underminecontrol/releases/)
2. Extract the contents of the release into the root directory of your game
3. Install any mods into the Mods folder
4. Run the game
5. Load up a game save

Once you've loaded a game save, if you hit F11 on your keyboard you should see your HP get halved. If it did, you have successfully installed UnderMineControl! If not you can check out the [troubleshooting](https://github.com/calico-crusade/underminecontrol/wiki/Getting-started#troubleshooting) section below.

To install a mod, just drop all of the files that come with the mod inside the "Mods" folder in the root of your game. To uninstall a mod, just remove the mods files from the same folder. I hope to automate this soon with [NexusMods](https://www.nexusmods.com/undermine/) and [Vortex](https://www.nexusmods.com/about/vortex/?)

# Automated Installation
Coming soon...

# Uninstall
Delete the following files/folders and then verify game install
* ```BepInEx``` folder 
* ```Mods``` folder
* ```changelog.txt``` file
* ```doorstop_config.ini``` file
* ```winhttp.dll``` file
* ```UnderMine_Data/Managed``` folder

# Troubleshooting
* Version 2.0 works for UnderMine 1.0
* Version 1.0 works for UnderMine 0.7.1.6
* Delete the UnderMine_Data/Managed folder and verify game install (especially if you have installed UnderMod in the past)
* Create an issue and I'll help you out if I can.

# Developer notes
* To build the project you need to include the following assemblies in the project (I cannot provide them in the solution)
   * ```0Harmony.dll```, ```BepInEx.dll```, ```BepInEx.Harmony.dll``` - Which can be found under the BepInEx/core folder after installing UnderMineControl
   * ```UnderMine.dll```, ```UnityEngine.CoreModule.dll```, ```UnityEngine.dll```, ```Assembly-CSharp.dll``` - Which can be found under the UnderMine_Data/Managed folder 
* UnderMineControl and all of the mods are .net framework 4.6.1 libraries.