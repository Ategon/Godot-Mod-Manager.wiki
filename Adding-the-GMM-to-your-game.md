1. Download the most recent release of the GMM from https://github.com/Ategon/Godot-Mod-Manager/releases
2. Add the folder into the addons folder in your project (if there is none then make one)
3. Add the Gmm.tscn scene as an autoload (Go to Project->Project Settings->Autoload->The file icon beside the path input box->Navigate to it and double click->Click the add button to the right of the node name input box)

The mod loader will now function in your game. Everything else is now optional features to give people modding your game better access to changing things

### Console
The console is a window that can be pulled up while the game is running to run various commands (ex. the set_data command sets the value of a variable as if a mod had changed it (but it only changes for that session).

The commands available can also be extended by you or the modders to give commands specific to your game or to the mods.

To enable the console just add a new input action called `console` and assign it a key (Go to Project->Project Settings->Input Map->Type `console` into the add new action box->Click Add->Click the plus beside the new console action that was created->Set the key you want to open the console)

The console will now be able to be opened in game by using that key. To see a list of all available commands type help

### Commands
[To be added]

### Data
In your game you can define variables in txt files in a certain way to be read in by the manager, and then modders can then change those variables to easily allow tweaking the behaviour of things. (Also images, scripts)

To start first make a folder called `parts` in your project. In this folder you can make other folders to make categories (and then nested folders in those, etc.). You can make a txt file anywhere and call it whatever you want. The name will become a category to then access the variables inside of it.

To create variables in a txt file read [INSERT WIKI HERE]

[To be added]