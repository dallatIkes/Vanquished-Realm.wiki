**Tools used** : Godot, Blender

[link to tutorial](https://www.youtube.com/playlist?list=PLda3VoSoc_TTp8Ng3C57spnNkOw3Hm_35) (videos 10 and 11 of the playlist)

# Part 1 : Create 3D models on Blender

1. Create a Mesh for the texture, named “blockName”. Note that every block must be contained in a 2m x 2m x 2m cube, which will be converted into a 1x1x1 cube later in Godot.
2. Create a Mesh for the hitbox (choose a simplified shape to ease collisions).
3. **⚠️ Very important step for a seamless transition to Godot** Name the hitbox as “blockName-colonly” (for collision only), then assign it a child of the texture (Shift + drag).
You can now turn the hitbox invisible to easily edit the texture.
4. Create the material and texture for the block (Not detailing this step, check a dedicated Blender tutorial). Good practise : when importing texture files, you can scale them down to lower their loading time in-game.
5. Repeat steps 1 to 4 for every block you want to add. Remember to use Blender's grid to keep a consistent spacing between blocks.
6. Delete the camera and light that are added automatically to a blender project.
7. Export the project into glTF 2.0 (.glb).

# Part 2 : Import the Mesh Library into Godot

1. Add a GridMap node
2. Open the .glb file in Godot as a new inherited scene. If everything went well, CollisionShape3D nodes should have been created for hitboxes.
3. Export it as a MeshLibrary.
4. Choose this new .tres file as the MeshLibrary for the GridMap node.

# Part 3 : Using a GridMap

If you are using a preexisting GridMap, here are the main shortcuts to know before using it :

Left click to place a block, right click to delete (both can be held to draw)

By default, blocks can only be placed at y=0 : use A / E to lower / raise the height at which they are placed.

(Shift +) Q / S / D to rotate block along different axes (S is the most useful as it rotates along the y axis). Shift is used to rotate anti-clockwise. Z resets the rotation of the block.

W / X / C to change the plane along which you build (useful to quickly create walls)

Shift + Right click to select an area, then :
* ctrl + F to fill it with the selected block
* ctrl + X / C to cut / copy the area
* suppr to delete all blocks in the area
* right click to cancel the selection































