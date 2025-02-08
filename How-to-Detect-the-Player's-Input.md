# 🎮 Detecting Player Input in Godot  

In this guide, you'll learn how to:  
✅ Detect when a button is **pressed** 🔘  
✅ Detect when a button is **released** 🔄  
✅ Use **signals** to trigger actions when a button is interacted with ⚡  

---

## 🟢 Detecting When a Button is Pressed  

To detect a button press, follow these steps:  

### 1️⃣ Open the Player's Script  
- Open your main scene (`test.tscn` in this example).  
- Navigate to the **Player Scene** and double-click it.  
- Inside, locate and open the `Player.gd` script. (⚠️ Be careful not to modify the `FunctionPickup` script because it's not versioned with git)

### 2️⃣ Implement the Button Detection Function  
Inside the script, add the following function to detect button presses:  

```gdscript
func _on_left_hand_button_pressed(name):
    print(name)  # Prints the button name when pressed
```

If you want to check for a specific button, modify it like this:  

```gdscript
func _on_left_hand_button_pressed(name):
    if name == "ax_button":  # Replace with your button's name
        # Your custom logic here
```

### 3️⃣ Find the Button Name  
To find the correct button name, check the **Input Map** in your project settings or refer to this guide:  

![image15](https://github.com/user-attachments/assets/ef6c4cf8-d066-4d62-ad3f-59a817bb1c89)

---

## 🔴 Detecting When a Button is Released  

The process is the same as detecting a press, except we listen for the **release event** instead:  

```gdscript
func _on_left_hand_button_released(name):
    print(name)  # Prints the button name when released
```

To check for a specific button:  

```gdscript
func _on_left_hand_button_released(name):
    if name == "ax_button":  # Replace with your button's name
        # Your custom logic here
```

---

## ⚡ Using Signals to Trigger Actions  

If you don’t connect a **signal**, button presses and releases won’t be detected! Follow these steps:  

### 1️⃣ Open the Player Scene  
- Go to the **Player Scene** and find the **hand node** where your button is (e.g., `LeftHand`).  

### 2️⃣ Open the "Node" Tab  
- Select the **hand node** (e.g., `LeftHand`).  
- Click on the **"Node"** tab to see all available signals.  

### 3️⃣ Connect the Signal  
- Find the **button_pressed** or **button_released** signal.  
- Double-click it and connect it to your script (`Player.gd`).  
- Name the function and confirm.  

Now your script will detect button presses and releases! 🚀  

---

## 🎯 Summary  

- **Use `_on_left_hand_button_pressed(name)`** to detect button presses.  
- **Use `_on_left_hand_button_released(name)`** to detect button releases.  
- **Make sure to connect signals** in the "Node" tab, or your functions won’t trigger.  

<img width="191" alt="mario" src="https://github.com/user-attachments/assets/e2420c14-72ca-48d7-af25-72ffe5807383" />

Now you're ready to handle button inputs in your VR project! 🔥  
