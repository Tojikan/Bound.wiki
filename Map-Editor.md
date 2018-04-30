There is a temporary map editor built solely for the purposes of this prototype. Open the Map Editor scene. All map editing is done within the Unity edit mode.

* You can paint on different tiles using the Unity Tilemap feature. There's only one tileset.
* All obstacles are saved as various prefabs. Simply drag these prefabs as a child object of the parent object.
* The Map Editor game object window has all the buttons to save, load, and select existing maps.

Maps aren't written to file until you click on the write map to file button. Whenever you save a level, you add a new level to a scriptable object. The map writer will write the scriptable object to a .bound file with its own directory.


