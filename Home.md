## Welcome to the Godot-Mod-Manager wiki!
The Godot Mod Manager (or GMM for short) is a mod manager built to easily allow players to add mods to games. This was originally made as a modding framework for games I make but its generalized to allow other games to use it as well

## Main Features
- Scene and Script overwriting to allow mods to change things such as what is in a scene. Scripts also support extending existing functions by making an overwrite and then calling the parent function through a provided function by the GMM
- Mod dependency handling
- Mod profiles for players to easily swap between different groups of mods in game (ex. if you have a group of mods for speedrunning, a group of mods for adding a bunch of new content to the game, etc.)
- (Optional) Ability to separate variables into txt files to allow mods to easily change them without needing to overwrite a script
- (Optional) Built in console for modders and developers to easily create commands that can be run in game (such as a command to teleport to a specific room, a command to spawn an enemy, etc.
- Hot reloading to change things while the game is running and see it update by running a reload command in the console


## Important notes
- The GMM does not handle distribution of mods, things such as thunderstore or steam workshop can be used for that
- GMM only supports godot 4 with games written in gdscript
- Things in GMM aren't sandboxed as gdscript itself is not sandboxed. Do not use it with any use cases that require sandboxing such as auto downloading things from the internet

## Tutorial Pages
- [Adding the GMM to your game](https://github.com/Ategon/Godot-Mod-Manager/wiki/Adding-the-GMM-to-your-game)
- Making mods for the GMM (Not made yet)
- Contributing to the GMM (Not made yet)