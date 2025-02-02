**Tools used** : Godot, Blender

[link to tutorial](https://www.youtube.com/playlist?list=PLda3VoSoc_TTp8Ng3C57spnNkOw3Hm_35) (videos 10 and 11 of the playlist)

## Content
[Create 3D models on Blender](#part1)

[Import the Mesh Library into Godot](#part2)

[Using a GridMap](#part3)

# Part 1 : Create 3D models on Blender <a name="part1"></a>

1. Create a Mesh for the texture, named “blockName”. Note that every block must be contained in a 2m x 2m x 2m cube, which will be converted into a 1x1x1 cube later in Godot.
<img width="680" alt="Capture d’écran 2025-02-02 230308" src="https://github.com/user-attachments/assets/ae5b0434-1524-473b-ac98-b730d43fe259" />

2. Create a Mesh for the hitbox (choose a simplified shape to ease collisions).

3. ⚠️ **Very important step for a seamless transition to Godot**

Name the hitbox as “blockName-colonly” (for collision only)

<img width="686" alt="Capture d’écran 2025-02-02 230342" src="https://github.com/user-attachments/assets/809c7221-4749-46e8-a75b-8c1f09b4204c" />

then assign it as a child of the texture (Shift + drag).

<img width="662" alt="Capture d’écran 2025-02-02 230424" src="https://github.com/user-attachments/assets/df72b9c5-2f11-409c-bded-0e0d46f88468" />

You can now turn the hitbox invisible to easily edit the texture.

4. Create the material and texture for the block (Not detailing this step, check a dedicated Blender tutorial). Good practise : when importing texture files, you can scale them down to lower their loading time in-game.

5. Repeat steps 1 to 4 for every block you want to add. Remember to use Blender's grid to keep a consistent spacing between blocks.
<img width="668" alt="Capture d’écran 2025-02-02 230556" src="https://github.com/user-attachments/assets/0de37b8c-6018-4fdd-9a3d-6da5c4d030b2" />

6. Delete the camera and light that are added automatically to a blender project.

7. Export the project into glTF 2.0 (.glb).
<img width="665" alt="Capture d’écran 2025-02-02 230612" src="https://github.com/user-attachments/assets/92991b8b-8490-4268-b154-eb9c51f866de" />

# Part 2 : Import the Mesh Library into Godot <a name="part2"></a>

1. Add a GridMap node
<img width="667" alt="Capture d’écran 2025-02-02 232738" src="https://github.com/user-attachments/assets/a7e7dda2-f0fd-4f7a-ac96-0001504f9c83" />

2. Open the .glb file in Godot as a new inherited scene. If everything went well, CollisionShape3D nodes should have been created for hitboxes.
<img width="677" alt="Capture d’écran 2025-02-02 232755" src="https://github.com/user-attachments/assets/4be633a4-e87d-443e-b543-8609a5a5dd96" />

3. Export it as a MeshLibrary.
<img width="677" alt="Capture d’écran 2025-02-02 232807" src="https://github.com/user-attachments/assets/02269dfb-0570-466f-9fe0-c5202d4c7163" />

4. Choose this new .tres file as the MeshLibrary for the GridMap node.
<img width="676" alt="Capture d’écran 2025-02-02 232820" src="https://github.com/user-attachments/assets/aa7d5057-dc7e-4d29-858e-fa72d04f2311" />

# Part 3 : Using a GridMap <a name="part3"></a>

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































