# 🛠️ Creating a Grid-Based Level in Godot Using GridMap  

This guide will teach you how to create a **grid-based level** in **Godot** using **Blender** for modeling and the **GridMap** node for easy level building.  

## 🔧 Tools Used  
✅ **Godot** 🎮  
✅ **Blender** 🏗️  

🎥 **Video Tutorial:** [Watch here](https://www.youtube.com/playlist?list=PLda3VoSoc_TTp8Ng3C57spnNkOw3Hm_35) (**Videos 10 & 11**)  

---

# 📌 Table of Contents  

- [Create 3D Models in Blender](#part1)  
- [Import the Mesh Library into Godot](#part2)  
- [Using a GridMap](#part3)  

---

# 🎨 Part 1: Creating 3D Models in Blender <a name="part1"></a>  

### 🛠️ Steps  

1️⃣ **Create a Mesh for the texture**, named `blockName`.  
   - Every block should fit within a **2m x 2m x 2m** cube in Blender.  
   - Later in **Godot**, this will be converted into a **1x1x1** cube.  

   ![img1](https://github.com/user-attachments/assets/ae5b0434-1524-473b-ac98-b730d43fe259)  

2️⃣ **Create a Mesh for the hitbox**  
   - Keep it **simple** to optimize collisions.  

3️⃣ ⚠️ **Critical Step: Naming the Hitbox**  
   - Name the hitbox **`blockName-colonly`** (for collision detection).  
   - Then, **make it a child** of the main texture (Shift + drag).  

   ![img2](https://github.com/user-attachments/assets/809c7221-4749-46e8-a75b-8c1f09b4204c)  
   ![img3](https://github.com/user-attachments/assets/df72b9c5-2f11-409c-bded-0e0d46f88468)  

4️⃣ **Hide the hitbox** to make texture editing easier.  

5️⃣ **Create materials and textures** for the blocks. 🎨  
   - ✅ **Tip:** Scale down texture files to reduce loading times.  

6️⃣ **Use Blender’s grid** to ensure consistent block spacing.  

   ![img4](https://github.com/user-attachments/assets/0de37b8c-6018-4fdd-9a3d-6da5c4d030b2)  

7️⃣ **Remove the camera and light** added automatically in Blender.  

8️⃣ **Export the project as `glTF 2.0 (.glb)`.**  

   ![img5](https://github.com/user-attachments/assets/92991b8b-8490-4268-b154-eb9c51f866de)  

---

# 🎮 Part 2: Importing the Mesh Library into Godot <a name="part2"></a>  

### 🛠️ Steps  

1️⃣ **Add a `GridMap` node** to your scene.  

   ![img6](https://github.com/user-attachments/assets/a7e7dda2-f0fd-4f7a-ac96-0001504f9c83)  

2️⃣ **Open the `.glb` file** in Godot as a **New Inherited Scene**.  
   - If done correctly, **CollisionShape3D nodes** will be created automatically for hitboxes.  

   ![img7](https://github.com/user-attachments/assets/4be633a4-e87d-443e-b543-8609a5a5dd96)  

3️⃣ **Export it as a `MeshLibrary` file (`.tres`).**  

   ![img8](https://github.com/user-attachments/assets/02269dfb-0570-466f-9fe0-c5202d4c7163)  

4️⃣ **Assign the `.tres` file as the `MeshLibrary` for the `GridMap` node.**  

   ![img9](https://github.com/user-attachments/assets/aa7d5057-dc7e-4d29-858e-fa72d04f2311)  

---

# 🎯 Part 3: Using a GridMap <a name="part3"></a>  

If you are working with a **pre-existing `GridMap`**, here are some useful shortcuts:  

### 🎮 Controls  

🖱️ **Left Click** → Place a block  
🖱️ **Right Click** → Delete a block (hold to remove multiple)  

⬆ **A / E** → Raise / Lower placement height  
🔄 **(Shift +) Q / S / D** → Rotate block  
🔄 **Z** → Reset block rotation  

🛠️ **W / X / C** → Change build plane (useful for walls)  

📌 **Selection Shortcuts**  
- **Shift + Right Click** → Select an area  
- **Ctrl + F** → Fill the selected area  
- **Ctrl + X / C** → Cut / Copy selection  
- 🗑️ **Delete** → Remove all blocks in the selected area  
- **Right Click** → Cancel selection  

---

## 🎯 Conclusion  

Congratulations! 🎉 You now have a **fully functional grid-based level system** in **Godot** using **GridMap**. 🚀  

✅ **Blender Models** → Designed and Imported  
✅ **Mesh Library** → Created in Godot  
✅ **GridMap** → Configured and Ready  

Now, start **designing your levels efficiently!** 🏗️🎮  

---
