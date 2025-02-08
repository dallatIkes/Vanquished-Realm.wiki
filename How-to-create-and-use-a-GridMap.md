# 🛠️ Creating a Grid-Based 3D Level in Godot & Blender  

## 🚀 Tools Used  
- **Godot** 🎮  
- **Blender** 🏗️  

📺 **[Watch the Full Tutorial](https://www.youtube.com/playlist?list=PLda3VoSoc_TTp8Ng3C57spnNkOw3Hm_35) (Videos 10 & 11)**  

---

## 📌 Content  
🔹 [Creating 3D Models in Blender](#part1)  
🔹 [Importing the Mesh Library into Godot](#part2)  
🔹 [Using a GridMap](#part3)  

---

# 🎨 Part 1: Creating 3D Models in Blender <a name="part1"></a>  

1️⃣ **Create a Mesh for the texture** 🏗️, naming it **"blockName"**.  
   - Each block **must fit within a 2m x 2m x 2m cube**, which will later scale to **1x1x1** in Godot.  

   ![Step 1](doc/createBlock1.png)  

2️⃣ **Create a Mesh for the Hitbox** 🔲  
   - Use a simplified shape to optimize collision detection.  

3️⃣ **⚠️ Important: Naming Convention for Hitboxes!**  
   - Name the hitbox as **"blockName-colonly"** (for collision only).  
   - Assign it as a **child of the texture** (`Shift + Drag`).  

   ![Step 2](doc/createBlock2.png)  

4️⃣ **Make the Hitbox Invisible** 👀 (to edit the texture easily).  

5️⃣ **Apply Materials & Textures** 🎨  
   - (Check a dedicated Blender tutorial for details.)  
   - ✅ **Optimize:** Scale down textures to reduce in-game loading times.  

6️⃣ **Repeat Steps 1-5** 🔁 for every block.  
   - Use **Blender’s grid** to maintain consistent spacing.  

   ![Step 3](doc/createBlock3.png)  

7️⃣ **Delete Unnecessary Elements** 🗑️  
   - Remove **camera & lights** that are added by default in Blender.  

8️⃣ **Export the Model** 📤  
   - Use **glTF 2.0 (.glb)** format.  

   ![Export](doc/createBlock4.png)  

---

# 📦 Part 2: Importing the Mesh Library into Godot <a name="part2"></a>  

1️⃣ **Add a `GridMap` node** 📏  

   ![GridMap](doc/importGridMap1.png)  

2️⃣ **Open the `.glb` file in Godot**  
   - **Create a new inherited scene.**  
   - ✅ If everything went well, `CollisionShape3D` nodes should be **automatically created** for hitboxes.  

   ![Collision](doc/importGridMap2.png)  

3️⃣ **Export it as a `MeshLibrary`** 📁  

   ![Export MeshLibrary](doc/importGridMap3.png)  

4️⃣ **Assign the `.tres` file as the `MeshLibrary`** for the `GridMap` node.  

   ![Assign MeshLibrary](doc/importGridMap4.png)  

---

# 🗺️ Part 3: Using a GridMap <a name="part3"></a>  

🔹 **Basic Controls:**  
- 🖱 **Left Click** → Place a block.  
- 🖱 **Right Click** → Delete a block (hold to erase quickly).  

🔹 **Adjusting Block Height:**  
- 🔼 **E** → Raise placement height.  
- 🔽 **A** → Lower placement height.  

🔹 **Rotating Blocks:**  
- 🔄 **Q / S / D** → Rotate along different axes.  
- 🔄 **Shift + Q/S/D** → Rotate counterclockwise.  
- 🔄 **Z** → Reset rotation.  

🔹 **Changing Build Planes:**  
- 📏 **W / X / C** → Switch build plane (quickly create walls).  

🔹 **Selection & Editing Shortcuts:**  
- ✏️ **Shift + Right Click** → Select an area.  
- 🎨 **Ctrl + F** → Fill selection with the selected block.  
- ✂️ **Ctrl + X / C** → Cut / Copy selection.  
- ❌ **Delete Key** → Remove all blocks in the selected area.  
- ❌ **Right Click** → Cancel selection.  

---

## 🎯 Conclusion  

Congratulations! 🎉 You now have a **fully functional GridMap system** using **Blender** and **Godot**! 🎮 Now go ahead and build your game world! 🏗️  

