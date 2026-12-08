# Preamble
DCNLLS is best summarized as an all in one set of C# dotnet developer tools for Godot. Many features you would find in other engines like the Source Engine or Unreal Engine can be found here as well, primarily features for managing multiplayer & singleplayer, more complex visual logic(for UI or high level gameplay elements), and level management.

All of these systems are designed with the idea in mind of being somewhat flexible while also being very approachable. The level and logic systems for example can be setup by engineers to make it relatively easy for game designers, UI designers and level designers to do their work with next to no programming. 

# Quick Start Guide
To start, there are 3 project settings we need to set for DCNLLS to function: Loading Scene, Level Manager, and Profile Database. 

## The Level Manager
The Level Manager is a resource with the `LevelManager` script. Its job is to act as a database containing information about all the levels of the game, allowing the Lobby and `LoadMaster` to negotiate on syncing and loading levels. The `LevelManager` holds an array of `LevelInfo`s, which each store an ID(without spaces), a name(can be anything), a description(can also be anything), and a path to the scene to use. The scene must have its root node as a node of the type `LevelRoot`.

## Loading Scene
The Loading Scene is the scene that is used while the game is loading the next level. When the `Lobby` loads a level, it first removes the current level from the scene tree. Then, it sets the current scene to the specified Loading Scene. From there, the `LoadMaster` node present in the scene tree will handle the rest of the loading process for the new `LevelRoot`. 

For a Loading Scene to function, all it needs is the `LoadMaster` node to be present in the scene. There can only be 1 `LoadMaster` active at a time, and the Loading Scene must not have a `LevelRoot` in it. The `LoadMaster` will automatically be informed of the level to load by the `Lobby` and `LevelManager`, and it will automatically remove itself once it is finished. However, the scene the `LoadMaster` is in will not be removed automatically. Instead, it is up to the user to use its `LevelLoadingFinished` signal to implement the logic for removing the Loading Scene. For example, the Loading Scene could be a black color rect which covers the screen and when `LoadMaster` fires its `LevelLoadingFinished` signal it fades out and deletes itself.

## Profile Database
The Profile Database is technically the only item here which is optional, however it is still suggested to implement it. It contains a list of all the game specific configuration options the user can set. By default, profile options for the Display, Graphics, and some misc game configuration settings are included(they must be manually added to the `ProfileOptionsDatabase`'s list of settings however).

Setting it up is very simple, like the LevelDatabase, you create a resource of the `ProfileOptionDatabase` type and you set the path of the setting to it. Then you add your profile options and set its defaults.

## Putting it all together
TODO: discuss the scene structure with having a root scene, then creating a basic level for it to load into.