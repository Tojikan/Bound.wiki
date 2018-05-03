Explanation of how the game works:

This game is designed so that all assets and such are fully replaceable for future development needs (with the exception of the character model, which is just a placeholder). It's also designed with the idea of a map editor in mind, so all maps in this game are loaded from a .json file.

To do this, there are several scriptable objects that act as data sets which store arrays of prefabs of tiles, obstacles, music, SFX etc. Maps are saved using the index of the prefab in the array and are loaded from the same set as well. Future obstacles once they are complete, theoretically, just need to be dragged to existing data sets or you could just create a new data set via the Asset window. 

The game obstacles operate on a Observer pattern. A single event counts every millisecond and sends out this count to any delegate. All obstacles are subscribed to this event. The count is converted to a separate count via modulo and when a special trigger value is reached, the obstacle will trigger. All obstacles derive from a parent obstacle class that holds most of this functionality. The game timer also gets the count from this event.

DoubleSpeed works by simply having two events running at the same time.

The tiles are handled by the Unity 2D Tilemapping system. Scriptable Tiles are used in order to bitmask and autotile according to surrounding tiles. There are two layers, but we keep them on one layer in order for the autotiling to work (will be fixed in the future).

Most of the game is run by singleton Manager instances. It's kind of a relic from before I knew better so it's a bit of a mess now and will require an overhaul later. But basically there's game manager, transition manager, and dialogue manager. To handle timing and transitions, the game logic runs through all three managers and the execution jumps between all three as needed. Most of the timing is handled via Animation events.

Maps are Json files that holds all of the struct information, set information, etc. that are read by the game. The meta file has the game info and is crucial for the game to know where the maps are located. 

There is an robust touch system to control the character and a custom script to interface with the Unity UI system utilizing mostly the UI raycast, so touches aren't recognized on both systems. All the game menus are handled via the Unity UI system.

There is a simple dialog messaging system to bring up dialog windows. Each popup message requires you to call this system and also subscribe different functions to events.

Player controls are handled via a Command Pattern. Basically, as you change control schemes, different functions are set into a delegate container. Player movement is handled separately by assigning target positions and moveTowards. Collisions are handled via a custom collision system using circle casts.

There are three different mobile control schemes - Tap, Drag, and Joystick. For PC builds, mouse controls as well.