# Getting started
## Assumptions
This tutorial assumes you have basic knowledge of C# and features of visual studio (2017+), if not here are some resources you should check out:
* [C# Introduction](https://docs.microsoft.com/en-us/dotnet/csharp/tutorials/intro-to-csharp/)
* [Visual Studio Introduction](https://visualstudio.microsoft.com/vs/getting-started/)

It also assumes you have already installed UnderMineControl and have it working with the Example plugin that comes pre-installed, if not you can check out the tutorial for that [here](https://github.com/calico-crusade/underminecontrol/wiki/Getting-started#manual-installation)

## Notes
Mods can either be made in .net framework 4.6.1+ or .net standard 2.0, there isn't much of a difference between which you develop against, however, I would suggest .net standard.

## Setup
Here are the steps to get you started making your first mod in UnderMineControl:
1) Create a new class library project (.net standard or .net framework 4.6.1), I'm calling mine "MyFirstMod"
2) Add the following references to the project
   * The UnderMine and Unity libraries (found: ```<your steam apps folder>\UnderMine\UnderMine_Data\Managed\```)
      * ```UnderMine.dll``` - This contains all of the UnderMine classes and game related code
      * ```UnityEngine.CoreModule.dll``` - This contains all core classes for Unity
      * ```UnityEngine.dll``` - This provides logging and access to other unity resources
   * The UnderMineControl API (found: [here](https://github.com/calico-crusade/underminecontrol/releases) or ```<your steam apps folder>\UnderMine\BepInEx\plugins\UnderMineControl\```
      * ```UnderMineControl.API.dll``` - This contains the API I have carefully crafted!
3) Make your mod entry point, either create a new class (or use the pre-created Class1.cs), I'm calling mine "SomeMod"
4) Add using references to UnderMineControl.API and Thor
```CSharp
using UnderMineControl.API; // This is my API's namespace
using Thor; // This is the namespace for the UnderMine.dll
```
5) Implement the interface ```IMod``` on the class, which requires the method ```public void Initialize()``` on it. This method is what gets called when the game first starts up. This will be the entry point for your mod.
6) Inject any of the API references that you need into the constructor of the class and make placeholder variables for them
```CSharp
public class SomeMod : IMod
{
	private readonly IGame _game;
	private readonly IPlayer _player;

	public SomeMod(IGame game, IPlayer player)
	{
		_game = game;
		_player = player;
	}

	public void Initialize() { }
}
```
7) Then start writing your mod! 

## Result
In the end you should have something that looks like this:
```CSharp
using UnderMineControl.API;
using Thor;

namespace MyFirstMod
{
	public class SomeMod : IMod
	{
		private readonly IGame _game;
		private readonly IPlayer _player;
		private readonly IEvents _events;
		
		public SomeMod(IGame game, IPlayer player, IEvents events)
		{
			_game = game;
			_player = player;
			_events = events;
		}
		
		public void Initialize()
		{
			// Your mod code goes here
		}
	}
}
```

## Other Examples
There are 2 handy mod example libraries included in this repository. [ExampleMod](https://github.com/calico-crusade/underminecontrol/blob/master/UnderMineControl.Mods.Example/ExampleMod.cs) which is the mod that comes pre-installed with UnderMineControl and [Cheat Menu](https://github.com/calico-crusade/underminecontrol/blob/master/UnderMineControl.Mods.CheatMenu/CheatMenuMod.cs) which adds some cheaty keybinds to the game that I was using to test the functionality of the game!

## Publishing
To publish your mod and have it work with UnderMineControl once it's installed you will need to create a *.umcmod.json file that lets the API know it needs to load your mod. The file can be named anything as long as it has .umcmod.json as the extension. Here is what the mod file looks like:
```JSON
{
	//This is the name of your mod
	"Name": "Example Mod",
	//This is a description of your mod
	"TagLine": "Adds an example mod to the game",
	//This is your name
	"Author": "calico-crusade",
	"Versions": {
		//This is the current version of your mod
		"Mod": "1.0.0.0",
		//This is the version of the game your mod supports
		"Game": "0.7.1.6",
		//This is the version of the API your mod supports
		"Api": "1.0.0.0"
	},
	//This is the list of all of the files that contain "IMod" implementations in them
	"EntryFiles": [
		"UnderMineControl.Mods.Example.dll"
	],
	//This is the URL to the home page for your mod
	"Url": "https://github.com/calico-crusade/UnderMineControl"
}
```

### Important notes
The "EntryFiles" field is the most important one as it tells the Mod API what DLL to load and in what order. This locations of these files correspond to the location of the JSON file. 

The Versions aspect of the file does nothing for right now. This is for a future implementation to check for dependencies and different game/api versions. 

### Packaging up all of your files
To distribute your mod, I would suggest zipping up your libraries and json files as if they are to be installed from the root game directory. Since the mod files should go in the "Mods" folder this would look something like:
```
Mods\YourUniqueModName\YourModName.umcmod.json
Mods\YourUniqueModName\YourModName.dll
Mods\YourUniqueModName\Assets\SomeImage.png
```
That way to install your mod, someone just has to extract it into the root directory of the game.

Hopefully all of this confusion will go away once I get NexusMods and Vortex working correctly.