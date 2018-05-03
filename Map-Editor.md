There is a temporary map editor built solely for the purposes of this prototype. It's a very rough editor so it's not exactly clean but it is fully capable of saving and editing maps for the game. Open the Map Editor scene. All map editing is done within the Unity edit mode.

* You can paint on different tiles using the Unity Tilemap feature. There's only one for now tileset.
* All obstacles are saved as various prefabs in the Prefab/Obstacles folder. Simply drag these prefabs as a child object of the parent object. You can set the obstacle settings in the editor window.
* The Map Editor game object window has all the buttons to save, load, and select existing maps. 
* Maps aren't written to file until you click on the write map to file button. Whenever you save a level, you add a new level to a scriptable object. The map writer will write the scriptable object to a .bound file with its own directory.
* Edit the dialogue in the Map Editor Game Object Inspector window
* Be sure to fill in the Map Meta information as well or the map won't be detected by the game.
* A map consists of a struct containing a list of levels. Basically, everytime you save a level, you add to this list. The whole list as part of a map file.
* Sets containing arrays of prefabs are used so that all game objects map to ints when saving as a file to reduce file storage requirements. You can see these sets in the Resources folder. When saving, the editor refers to these sets to save map object data as ints. When loading a map, these objects are loaded in the same manner through these sets.


Remember to save your map before running in play mode to test. 


