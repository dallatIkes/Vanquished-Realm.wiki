# About  

Welcome to the **Developer’s Tips & Tricks** page! 🎮💡 This is your go-to place for **quick and useful guides** on common tasks in our project. Need to **detect a button press**, **add an asset**, or **navigate the debug menu**? We've got you covered!  

## Content  
- [How to Detect the Player's Input](https://github.com/dallatIkes/projetGL/wiki/How-to-Detect-the-Player's-Input)  
- [How to Create an Asset in Blender](#how-to-create-an-asset-in-blender)  
- [How to Add an Asset](#how-to-add-an-asset)  
- [How to Add a Plugin in Godot](#how-to-add-a-plugin-in-godot)  
- [How to Use the Debug Menu](#how-to-use-the-debug-menu)  


# How to Use the Debug Menu

To simplify debugging, we have implemented a **debug menu** that displays selected values while the game is running.

## Contents
- [How It Works](#-how-it-works)
- [How To Use](#how-to-use) 

## 🤔 How It Works

Before proceeding, check out the [How to Create an Interactive UI](https://github.com/dallatIkes/projetGL/wiki/How-to-create-an-interactive-UI) wiki page.

### Retrieving the Debug Menu Instance
We obtain the instantiated scene of the viewport using the following function from the `res://addons/godot-xr-tools/objects/viewport_2d_in_3d.gd` script:  

```gdscript
## Get the 2D scene instance
func get_scene_instance() -> Node:
    return scene_node
```

Then, we declare a variable in the script where we want to use the debug menu (e.g., the player's script):

```gdscript
@onready var debugMenu = $LeftHand/debug_menu
# Retrieve the instantiated debug menu UI scene
@onready var debugMenu_scene = debugMenu.get_scene_instance() 
```

📌 **Note:** The scene tree is structured as follows. The first container is only for the title (to make it fancier ✨):

![image](https://github.com/user-attachments/assets/cc589faf-f4d3-4a73-8371-712c585b250e)

---

### Debug Menu Script
The script for the debug menu is straightforward:

```gdscript
extends Node2D

var content = ['firstThing', 'secondThing', 'thirdThing']
@onready var label = $Control/ColorRect/DebugMarginContainer/DebugVBoxContainer/content

@export var process_while_paused: bool = true

func _ready():
    set_process(true)  
    set_process_unhandled_input(true)
    set_process_input(true)
    set_process_internal(true)

func update_content(newContent):
    content = newContent
    refresh_display()  

func refresh_display():
    label.text = "hello there!\n"
    for item in content:
        label.text += str(item) + "\n"

func get_content():
    return content
    
func _process(delta: float) -> void:
    refresh_display()
```

---

## How To Use

To display values in the debug menu, simply call the `update_content` method, as shown in this example:

```gdscript
# Test values, remember to remove these later!
var counter = 0
var btn_pressed
var incr = 0

func _process(delta: float) -> void:
    counter += 1
    # print(debugMenu_scene.get_content())
    debugMenu_scene.update_content(['some test values', counter, btn_pressed, incr])
```

💡 **Tip:** You can assign any button to toggle the debug menu’s visibility. Here's an example:

```gdscript
func _on_left_hand_button_pressed(name):
    if name == "ax_button":
        debugMenu.visible = !debugMenu.visible
```

This allows you to show or hide the debug menu dynamically during gameplay.  
