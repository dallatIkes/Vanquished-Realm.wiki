# About

This page is dedicated to general tips and tricks for working with the development tools used in our project.

## Content
- [How to Detect When a Button is Pressed](#how-to-detect-when-a-button-is-pressed)
- [How to Create an Asset in Blender](#how-to-create-an-asset-in-blender)
- [How to Add an Asset](#how-to-add-an-asset)
- [How to Add a plugin in Godot](#how-to-add-a-plugin-in-godot)

# How to detect when a button is pressed

To detect when a button is pressed, follow these steps:

1. **Locate the Hand Script**  
   - Open the main scene (named `test` in this example).  
   - Navigate to the **Player Scene** by double-clicking it.  
   - Once opened, you should see a page like this:  

     <img width="262" alt="image13" src="https://github.com/user-attachments/assets/5e80287b-513a-449e-b590-7c6e78ee1363" />

2. **Open the `FunctionPickup` Script**  
   - Within the Player Scene, find and open the `FunctionPickup` script.  

3. **Implement the Button Detection Function**  
   - Inside the `FunctionPickup` script, create or modify a function to detect button presses.  
   - Use the following example for guidance:  

     <img width="692" alt="image14" src="https://github.com/user-attachments/assets/b4582967-fd06-4bef-aa66-3bab304e1bdb" />

     - Focus on the code highlighted in the yellow rectangle.  
     - Replace the button name with the one you want to detect.

4. **Find the Button Name**  
   - To identify the correct button name, refer to this image for a mapping of available buttons:
  
     ![image15](https://github.com/user-attachments/assets/ef6c4cf8-d066-4d62-ad3f-59a817bb1c89)


## Additional Tips:
- Ensure the button name matches the one defined in the **Input Map** in your project settings.  
- Test your implementation by pressing the button in the VR environment to verify detection.

# How to create an asset in blender

# How to add an asset 

# How to add a plugin in Godot