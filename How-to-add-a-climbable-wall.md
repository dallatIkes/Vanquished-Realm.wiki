This page will teach you how to add climbing to your VR game in Godot. You will need scripts from the Open XR Tools extension in order to follow this guide.

# Part 1 - Add the climb movement to the hands
If you are making the first climbable surface of your game, it is likely that you didn't add a climb script to your hands yet. To do so, select the LeftHand and RightHand node.

![img1](https://github.com/user-attachments/assets/59ec029f-1987-446e-8ac1-7459562477f8)

Then, instantiate a child scene (Ctrl + Shift + A, or click the link icon above) and add 'movement_climb.tscn'

![img2](https://github.com/user-attachments/assets/406b3faf-3437-41fc-8701-82745c402e80)

Once you've done that, your hands should allow you to climb. Now, you only need something to climb on...

# Part 2 - Add climbable objects
We will now make a climbing stone to our world. To do so, open 'Scene', then 'New Inherited Scene'.

![img3](https://github.com/user-attachments/assets/22029241-52c2-426e-b51b-51a01d11ddce)

You will find the scene 'climbable.tscn' in 'res://addons/godot-xr-tools/objects'. Open this scene.

![img4](https://github.com/user-attachments/assets/30886ff8-d60e-4d10-870e-7cd80c44cbeb)

Once the scene is open, you can add a MeshInstance3D as a child of your 