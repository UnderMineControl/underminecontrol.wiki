# Manual Installation
1. Download the latest release of [UnderMineControl](https://github.com/calico-crusade/underminecontrol/releases/)
2. Extract the contents of the release into the root directory of your game
3. Install any mods into the Mods folder
4. Run the game
5. Profit ?????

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
* This currently only works for version 0.7.1.6 of the game (release before 1.0)
* Delete the UnderMine_Data/Managed folder and verify game install (especially if you have installed UnderMod in the past)
* Create an issue and I'll help you out if I can.

# Developer notes
* To build the project you need to include the following assemblies in the project (I cannot provide them in the solution)
   * ```0Harmony.dll```, ```BepInEx.dll```, ```BepInEx.Harmony.dll``` - Which can be found under the BepInEx/core folder after installing UnderMineControl
   * ```UnderMine.dll```, ```UnityEngine.CoreModule.dll```, ```UnityEngine.dll```, ```Assembly-CSharp.dll``` - Which can be found under the UnderMine_Data/Managed folder 
* UnderMineControl is a .net framework 4.6.1 project due to an issue with Harmony (mscorlib doesn't contain DynamicMethod in .net std)
* UnderMineControl.API and all of the mod projects are all .net standard 2.0