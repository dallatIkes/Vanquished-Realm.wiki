# 🧗‍♂️ Adding Climbing to Your VR Game in Godot  

This guide will teach you how to implement **climbing mechanics** in **Godot VR** using the **OpenXR Tools** extension.  

## 📌 Requirements  
✅ **Godot Engine** 🎮  
✅ **OpenXR Tools Extension** 🔧  

---

# ✋ Part 1: Adding Climb Movement to the Hands  

Before you can climb, you need to **add a climbing script to your hands**.  

### 🛠️ Steps  

1️⃣ **Select the `LeftHand` and `RightHand` nodes** in your scene.  

   ![Select Hands](doc/vr_climb_1.png)  

2️⃣ **Instantiate a Child Scene**  
   - Press **Ctrl + Shift + A**  
   - OR Click the **link icon** above in the UI.  

3️⃣ **Add `movement_climb.tscn`**  
   - Locate the file and add it as a child scene.  

   ![Add Climb Script](doc/vr_climb_2.png)  

✅ **Once done, your hands should now support climbing!** Now, let’s add **climbable surfaces**.  

---

# 🪨 Part 2: Adding Climbable Objects  

Now, we will add **climbing stones** to your world.  

### 🛠️ Steps  

1️⃣ **Open "Scene" → "New Inherited Scene"**  

   ![New Scene](doc/vr_climb_3.png)  

2️⃣ **Locate `climbable.tscn`**  
   - Path: `res://addons/godot-xr-tools/objects/climbable.tscn`  
   - Open this scene.  

   ![Open Climbable Scene](doc/vr_climb_4.png)  

3️⃣ **Once opened, add a `MeshInstance3D` as a child**  
   - This will allow you to customize the shape of your climbable surface.  

---

## 🎯 Conclusion  

That’s it! 🎉 You have now **added climbing mechanics** to your **Godot VR game**! 🚀  

✅ **Hands can now grab and climb surfaces.**  
✅ **Climbable objects are integrated.**  

Now, **test your game in VR** and start climbing! 🧗‍♂️  

---
