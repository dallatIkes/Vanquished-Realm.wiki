# 🔥🎱 How to Create a Fireball in Godot  

This guide will show you how to create a **fireball** in Godot, covering its **appearance**, **collision**, and **behavior**.  

---

## 🛠 Step 1: Create the Fireball Scene  

A fireball is simply a **RigidBody3D** with:  
✅ A **visual representation** using a `MeshInstance3D`  
✅ A **collision shape** using a `CollisionShape3D`  

### 📌 Steps to Follow:  

1️⃣ **Create a new scene** and name it whatever you like.  
   - Set the root node to **RigidBody3D**.  

   ![Step 1](https://github.com/user-attachments/assets/7dc1574e-cf6f-4d28-9878-e4d76dbe9de6)  

2️⃣ **Add a child node:** `MeshInstance3D` (this will be the visible fireball).  

   ![Step 2](https://github.com/user-attachments/assets/273eb614-c146-4872-b824-0f6405164775)  

3️⃣ **Add another child node:** `CollisionShape3D` (for physics interactions).  

   ![Step 3](https://github.com/user-attachments/assets/9e562817-e9b2-4317-990f-2c9557caeee4)  

Now, your **fireball scene** is ready! But to make it visually **credible**, we need to **change its color**.  

---

## 🎨 Step 2: Changing the Fireball’s Color  

1️⃣ **Select** the `MeshInstance3D`.  
2️⃣ **Go to the "Inspector"** panel.  
3️⃣ Under `Material`, select **StandardMaterial3D**.  

   ![Material](https://github.com/user-attachments/assets/c661a199-f936-46d2-bc2f-9edb8bf01ef2)  

4️⃣ Under `Albedo`, **enable it** and choose a warm color (e.g., orange, red, or yellow).  
5️⃣ Under `Emission`, **enable it** and pick a glowing color.  
   - This controls how the fireball **emits light**.  

   ![Emission](https://github.com/user-attachments/assets/23357c34-3bc2-4fb4-82df-aeb51d6cfbbd)  

Your **fireball now has the correct color**! 😎  

### 📝 Adjusting Fireball Size  
- If needed, tweak the **radius** and **height** in `MeshInstance3D` properties to resize the fireball.  

---

## 🧠 Step 3: Adding Fireball Logic  

To make your fireball work properly, follow these key **script principles**:  

1️⃣ **[Detect when the button is clicked.](https://github.com/dallatIkes/projetGL/wiki/Detect-when-a-button-is-clicked)**  
2️⃣ **Instantiate the fireball scene.**  
   - Initially, **disable collision** to avoid unexpected interactions.    

3️⃣ **Set mode = 0** so the fireball **follows the left hand’s position**.  
4️⃣ **[Detect when the button is released.](https://github.com/dallatIkes/projetGL/wiki/Detect-when-a-button-is-released)**  
5️⃣ **Enable physics:**  
   - The fireball takes the **hand’s velocity** and **stops following the hand**.  
   - Set **mode = 1**.  
   - **Enable collision** for interaction with the world.  

If you need the **corresponding code**, check out **bole.gd** or the **[Developer's Tips](https://github.com/dallatIkes/projetGL/wiki/Developper's-Tips)** page.  

---

## 🎯 Conclusion  

✅ **Fireball scene created** (RigidBody3D + MeshInstance3D + CollisionShape3D)  
✅ **Applied fire effect** (Albedo + Emission materials)  
✅ **Added logic to throw the fireball** when releasing a button  

Your **VR fireball mechanic** is now fully functional in **Godot**! 🚀🔥  

---
