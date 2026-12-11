# Preamble
DCNLLS is best summarized as an all in one set of C# dotnet developer tools for Godot. Many features you would find in other engines like the Source Engine or Unreal Engine can be found here as well, primarily features for managing multiplayer & singleplayer, more complex visual logic(for UI or high level gameplay elements), and level management.

All of these systems are designed with the idea in mind of being somewhat flexible while also being very approachable. The level and logic systems for example can be setup by engineers to make it relatively easy for game designers, UI designers and level designers to do their work with next to no programming. 

# Quick Start Guide
To start, there are 4 project settings we need to set for DCNLLS to function: Loading Scene, Level Manager, and Profile Database. 

## The Level Manager
The Level Manager is a resource with the `LevelManager` script. Its job is to act as a database containing information about all the levels of the game, allowing the Lobby and `LoadMaster` to negotiate on syncing and loading levels. The `LevelManager` holds an array of `LevelInfo`s, which each store an ID(without spaces), a name(can be anything), a description(can also be anything), and a path to the scene to use. The scene must have its root node as a node of the type `LevelRoot`.

## Loading Scene
The Loading Scene is the scene that is used while the game is loading the next level. When the `Lobby` loads a level, it first removes the current level from the scene tree. Then, it sets the current scene to the specified Loading Scene. From there, the `LoadMaster` node present in the scene tree will handle the rest of the loading process for the new `LevelRoot`. 

For a Loading Scene to function, all it needs is the `LoadMaster` node to be present in the scene. There can only be 1 `LoadMaster` active at a time. The `LoadMaster` will automatically be informed of the level to load by the `Lobby` and `LevelManager`, and it will automatically remove itself once it is finished. However, the scene the `LoadMaster` is in will not be removed automatically. Instead, it is up to the user to use its `LevelLoadingFinished` signal to implement the logic for removing the Loading Scene. For example, the Loading Scene could be a black color rect which covers the screen and when `LoadMaster` fires its `LevelLoadingFinished` signal it fades out and deletes itself.

## Profile Database
The Profile Database is technically the only item here which is optional, however it is still suggested to implement it. It contains a list of all the game specific configuration options the user can set. By default, profile options for the Display, Graphics, and some misc game configuration settings are included(they must be manually added to the `ProfileOptionsDatabase`'s list of settings however).

Setting it up is very simple, like the LevelDatabase, you create a resource of the `ProfileOptionDatabase` type and you set the path of the setting to it. Then you add your profile options and set its defaults.

## Putting it all together
Now lets get the game to launch with all these systems in play. For the main scene, you will want to create a scene with a `LevelRoot` as its root node and a `LoadMaster` in it. We will refer to this scene as Intro. Your Intro scene should require as little to be loaded as possible, as to make the boot times quick. In the `LoadMaster`'s properties set `AutoLoad` to false so it only loads once the scene has fully loaded, and create a new `LoadLevelInfo` resource for `OverrideLoadInfo`. The `LoadLevelInfo` is sent to the `Lobby` and used to determine what level to load and how. Using the `LevelRoot`'s `OnGameLoaded` signal you should call the `BeginLoad` method to begin loading after the game is fully booted.

Now before we continue with our Intro scene, we should also make a main menu level. Yes, even the main menu should be a level! To do this, we simply create another scene with its root node as a `LevelRoot`, then we in our Level Database create a new `LevelInfo` which points to our main menu scene. Once you have done this, you should also go into your project settings and set Default Level to the ID of the main menu level.

Once that is done, we can return back to our Intro scene, and set the `OverrideLoadInfo`'s `LevelId` property to the ID for our main menu. With that done, we now have a game that starts up, then loads into the main menu of the game. With a Loading Scene, we can add even more levels and load between them using the `Load_{Level}` commands in the developer console. All of this will be synced between all players seamlessly.