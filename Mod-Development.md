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