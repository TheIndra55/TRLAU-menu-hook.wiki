When first time using you are greeted by a big amount of options, this page will attempt to explain some of them.

## Menu

* *Unit*: Displays the current unit
* *No deathfade*: This will disable the fading out while lara dies, it will also stop the game from reloading on death.
* *No cinematic bars*: Stops the black bars from displaying during cinematics.
* *Fill 'er Up*: Restores lara's health to full health.
* *Should instance?*: Disables any instance from being created, **warning** enables this during loading will not create the player instance and crash the game.
* *Load unit script*: Disables the loading of the unit script, this will disable all level events and logic.
* *Enable debug keypad*: Enables the controller cheats to be used.

An example of a controller cheat is when entering the Natla boss level, the level script will display a message \
![image](https://user-images.githubusercontent.com/15322107/156902829-7c0e3d3d-6605-4b12-a9bd-68a680eca4f7.png) \
After enabling the debug keypad you can now use these cheats.

* *Enable debug draw*: Enables the orginal level debug draw.
* *Wireframe*: Renders the game with wireframe.
* *Draw instances*: Draws the name of all instances in the world at the position of the instance.

The instance drawing can be changed under 'Draw settings', by default its filtered on *somewhat* important instances only but this can be disabled by unticking 'Filter'. 

* *Draw markup*: Shows markup, markup are things such as ledges, water and ladders.
* *Draw enemy path*: Draws a line representing the enemy pathfinding.
* *Draw collision mesh*: Shows the level collision mesh.
* *Draw portals*: Shows the portals between units.
* *Draw signals*: Shows the signals, signals are mesh faces which trigger things when the player collides with them.

Load unit can be used to switch to another unit, see [this page](https://github.com/TheIndra55/cdcResearch/blob/master/units.asc) for a list of all units in Anniversary or use the 'List units' option ingame.

Push screen is used to show a screen like a pause menu screen or other screens such as the reward screen.

* *Clear*: Clears the log.
* *List units*: Lists all units in the game.
* *List instances*: Lists all instances in the game (old option before instance viewer was added, instance viewer suggested).
* *Real gold lara*: Activates the gold effect in Midas' palace, crashes in any other level.
* *Give item*: Gives an item by the given item id.

Birth instance will spawn an instance as your current position with the given name. The load outfit option can be used to switch to the outfit with the given name.

## Instance viewer

The instance viewer is a list of all instances ingame, by clicking on an instance you can view information about the instance and interact with it

* *Intro*: This is unique intro id, intros tell the game where an instance must spawn in a level. Intros are also used in level scripting.
* *Family*: Used for categorizing objects.
* *Address*: Address in memory for this instance, only useful for modders.
* *Goto*: Teleport to the instance to you.
* *Bring*: Teleport the instance to you.

The msg, data and post button are used to post a messages to the instance, currently not all messages are known and these differ per object. Use with caution, providing the wrong data may crash the game.

* *Toggle drawgroup*: Some models consist of draw groups, the game may toggle these when something changes. This option allows you to toggle the draw groups. An example of a draw group is that some lara models (like lara_aod) have a blood on hands draw group, another example is the grenades on lara in Legend.
* *Set model*: Sets another model of the object as current model, this will in most cases crash the game.
* *Play anim*: Plays an animation on the instance, playing an animation beyond numAnims will crash the game.
* *Attach camera*: Attach the camera to this instance instead of the player.
* *Model 0, 1, [...]*: Displays information about all the models of this object.

## Event debug

The event debug viewer lists all variables the current level uses, these variables are read by the level events. Below you can see a variable using the 'Set' button.