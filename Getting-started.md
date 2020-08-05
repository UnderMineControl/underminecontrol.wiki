# Manual Installation
1. Make sure you have a clean installation of UnderMine (you can do this by deleting UnderMine_Data/Managed and then verifying game files)
2. Download the latest release of [UnderMineControl](https://github.com/calico-crusade/underminecontrol/releases/)
3. Extract the contents of the release into the root directory of your game

# Automated Installation
Coming soon...

# Developer notes
* To build the project you need to include the following assemblies in the project (I cannot provide them in the solution)
   * ```0Harmony.dll```, ```BepInEx.dll```, ```BepInEx.Harmony.dll``` - Which can be found under the BepInEx/core folder after installing UnderMineControl
   * ```UnderMine.dll```, ```UnityEngine.CoreModule.dll```, ```UnityEngine.dll```, ```Assembly-CSharp.dll``` - Which can be found under the UnderMine_Data/Managed folder 
* UnderMineControl is a .net framework 4.6.1 project due to an issue with Harmony (mscorlib doesn't contain DynamicMethod in .net std)
* UnderMineControl.API and all of the mod projects are all .net standard 2.0