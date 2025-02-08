# 🛠️ How to Create a Pickable Object  

Want to make an object pickable in MetroVR? 🖐️ Follow this guide to set up a grab-ready object using Godot's XR tools!  

---

## ✅ Prerequisites  
The pickup function is already integrated into the hand nodes, so no additional setup is required for that. You only need to configure your object correctly.  

---

## 📌 Step 1: Create an Inherited Scene  

Start by creating a new inherited scene from the base pickable object template.  

1. Navigate to:  
   ``addons/godot-xr-tools/objects/pickable.tscn``  
2. Select the scene to inherit from.  

📌 You should now see this screen:  
![image9](https://github.com/user-attachments/assets/7bd7d3e7-8fe9-4030-a930-bbf41a613959)  

At this point, your new scene inherits from the pickable object scene, but it still lacks a physical shape.  

---

## 🎨 Step 2: Add a Mesh and Collision Shape  

To give your object form and make it interactable:  

1. Add a new **MeshInstance3D** to define the object's appearance.  
2. Attach a shape to the **CollisionShape3D** node for proper physics interactions.  

Now, your object has both a visible mesh and proper collision settings!  

📌 Example:  
![image10](https://github.com/user-attachments/assets/058acc56-7753-4df0-8d1d-04ab4f68546e)  

---

## ✋ Step 3: Add Grab Points  

For a more natural grabbing experience, you need to define **grab points** on your object. These points determine where the hands will grasp it.  

1. Instantiate a child scene and select the correct **grab_point_hand** scene (left or right hand as needed).  
2. The grab point won’t be visible initially—toggle visibility to see it:  

📌 Example:  
![image11](https://github.com/user-attachments/assets/63e18c65-034c-49ca-ad3b-2fa2ab50d542)  

3. Adjust the grab point position to match the object’s size and shape.  
4. *(Optional)* Improve hand interaction by selecting a predefined pose from the animations folder:  

   ``addons/godot-xr-tools/hands/animations``  

📌 Example of available hand poses:  
![image12](https://github.com/user-attachments/assets/3b0b07ad-b1d0-46c4-8435-58185a4f9366)  

---

🎉 **That’s it!** Your object is now fully pickable in VR! 🕶️ Go ahead and test it in-game. 🚀  
