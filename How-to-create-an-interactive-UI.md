# 🎮 How to Create an Interactable Screen with Viewport2Din3D  

Want to add an interactable in-game screen in **MetroVR**? 🖥️ Follow this guide to implement it using **`Viewport2Din3D`**, a special node from the **XRTools** plugin!  

---

## 📌 Step 1: Adding the `Viewport2Din3D` Node  

First, you need to add a **`Viewport2Din3D`** node to your scene. This node is perfect for creating an in-game interactable screen.  

For example, in **MetroVR**, we attached our menu to the left hand by making it a child of the hand node:  

📌 **Example:**  

![createUI1](https://github.com/user-attachments/assets/6f3da07c-035a-4ed4-b89e-750725c8b79a)

![createUI2](https://github.com/user-attachments/assets/ea46d98a-832f-492d-95f7-8d62a5473fbc)

Once added, adjust some key parameters to get the desired result. The most important settings are:  

1. **Screen Size** 📏 – Should be close to the **Viewport Size** to maintain resolution consistency.  
2. **Viewport Size** 🎨 – Defines the resolution of the screen.  
3. **Scaling** 🔍 – You can create a large screen and scale it down without losing quality.  
4. **Collision Layers** ⚡ – Disable unnecessary collision layers to prevent unwanted interactions.  
5. **2D Scene Reference** 🖼️ – This links to the actual 2D scene displayed on the screen.  

📌 **Highlighted Parameters:**  

![createUI3](https://github.com/user-attachments/assets/7b44c687-96f5-40e4-90dc-8a965013f777)


---

## 🛠️ Step 2: Designing the Menu  

To create the UI, follow these steps:  

1. **Add a `Node2D` as the root** 🎭.  
2. **Use a `Control` node** to structure the menu.  
3. *(Optional)* Add a **`ColorRect`** for a background.  
4. **Use a `MarginContainer`** for better UI spacing.  
5. **Add a `VBoxContainer` or `HBoxContainer`** to align buttons and elements neatly.  

📌 **Example:**  

![createUI4](https://github.com/user-attachments/assets/9592d07c-c5ea-4cb1-b3a0-554f6a6bfacf)

![createUI5](https://github.com/user-attachments/assets/aa22a342-d4b5-48c7-aa9e-4f2373141357)

After finalizing your menu, adjust the following settings for better performance:  

✅ **Activate "Unshaded" in Rendering** – Makes the screen glow.  
✅ **Disable "Visible" in Visibility** – Keeps the screen hidden unless opened.  
✅ **Set Process Mode to "When Paused"** – Ensures the menu works even when the game is paused.  

📌 **Final Adjustments:**  

![createUI6](https://github.com/user-attachments/assets/f5bec318-79d9-4975-b099-03d68f22ed58)


---

## ✋ Step 3: Adding a Function Pointer  

To enhance user interaction, add a **FunctionPointer** as a child of the hand node. This acts as a virtual laser pointer for menu navigation.  

### Key Settings:  
- **Show Laser Option**: Determines when the laser is visible (e.g., `Collide` shows it only when interacting with UI elements).  
- **Laser Length Option**: Controls how the laser behaves (e.g., `Collide` stops the laser when hitting something).  
- **Collision Masks**: Ensures the laser only interacts with UI elements.  

📌 **Pointer Configuration Example:**  

![createUI10](https://github.com/user-attachments/assets/8a721916-5172-4289-a908-aa9755e72fe4)


---

## 🎬 Step 4: Implementing the Menu Script  

The menu script controls the menu’s visibility and game pause state.  

### Key Features:  
- **Uses `@onready` variables** for efficient initialization.  
- **Toggles game pause** when pressing the menu button.  
- **Controls visibility of the screen and pointer**.  

📌 **Example Menu Script:**  

![createUI7](https://github.com/user-attachments/assets/6ddb9f17-8385-4c33-938b-6b0796665550)

![createUI8](https://github.com/user-attachments/assets/c90d3aad-aa2e-4435-9016-e84dfdf4808a)

---

## 🎯 Step 5: Adding Button Functionality  

Finally, add scripts for menu buttons! Here’s an example for a **Reset Button**:  

- **Reloads the scene** 🔄 when clicked (line 16).  
- **Resumes the game** ▶️ after reloading (line 15), ensuring the menu closes.  

📌 **Example Button Script:**  

![createUI9](https://github.com/user-attachments/assets/96eeff2b-a577-47bf-9ce3-eb1fd0b5c19f)


---

## 🚀 Ready to Go!  

Congratulations! 🎉 You’ve successfully created an interactable screen with **`Viewport2Din3D`**. Now, test it in-game and tweak it as needed. Happy coding! 😃  
