# 🎮 Connecting a Lever to an Object in Godot  

This guide will teach you how to **connect a lever** to an object in **Godot** using **signals**. This will allow you to activate various mechanics (e.g., opening doors, turning on lights) when the lever is pulled.  

---

## ✅ Step 1: Instantiate the Lever & Target Object  

1️⃣ **Add the lever** and the **object you want to activate** into your scene.  
2️⃣ **Ensure that the receiving object has a script** attached to it.  
   - This is **necessary** to connect the signal!  

---

## ✅ Step 2: Open the Lever's Signal List  

1️⃣ **Select the lever in the Scene tree.**  
2️⃣ Open the **"Node" tab** on the right to see all available signals.  

   ![lever_1](https://github.com/user-attachments/assets/23a1ecb5-7764-472c-9978-2f04683c24ab)  

---

## ✅ Step 3: Connect the Signal to an Object  

1️⃣ **Double-click on the signal** you need to connect:  
   - `down_position` 📉 (lever pulled down)  
   - `neutral_position` ➖ (lever in middle)  
   - `up_position` 📈 (lever pushed up)  

2️⃣ A new window will open, allowing you to **choose the receiving node**.  
3️⃣ Select the object that should **react to the lever**.  
4️⃣ **Give a custom name** to the function that will handle the signal.  

   ![test_scene](https://github.com/user-attachments/assets/13927799-1b4a-4fe3-8bdb-5b1da9c9d098)  

---

## ✅ Step 4: Edit the Script  

1️⃣ Open the receiving **object’s script**.  
2️⃣ Add the function that will be triggered when the signal is received.  

   ![Lever_3](https://github.com/user-attachments/assets/2af812ee-16e6-42f7-a6a9-68e18b56932b)  

🔹 **Tip:** The `Lever` argument contains the **lever node itself**, so you can access its properties inside the function if needed.  

---

## 🎯 Conclusion  

✅ **Lever added** to scene  
✅ **Signal connected** to the receiving object  
✅ **Custom function created** to define what happens when the lever is used  

You now have a **fully functional interactive lever** in your **Godot VR project**! 🚀  

---
