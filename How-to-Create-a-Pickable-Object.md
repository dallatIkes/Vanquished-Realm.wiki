# How to Create a Pickable Object

To enable objects to be picked up, the pickup function must be added to the hand nodes. This step has already been completed in previous versions, so there is no need to worry about it anymore.

## Step 1: Create an Inherited Scene
To create a pickable object, start by creating a new inherited scene. Select the base scene located at:

``addons/godot-xr-tools/objects/pickable.tscn``  

![image8](https://github.com/user-attachments/assets/532fc392-2f88-4736-b39a-74123edd8475)

Once selected, you will see this screen:  
 
![image9](https://github.com/user-attachments/assets/7bd7d3e7-8fe9-4030-a930-bbf41a613959)

You now have a new scene that inherits from the pickable object scene. However, this new scene does not yet have a shape.

---

## Step 2: Add a Mesh and Collision Shape
To give your object a physical form:
1. Create a new `MeshInstance3D`.
2. Add a shape to the `CollisionShape3D` node.

This ensures the object has a visible mesh and proper collision settings.  

![image10](https://github.com/user-attachments/assets/058acc56-7753-4df0-8d1d-04ab4f68546e)

---

## Step 3: Add Grab Points
To improve the user experience, define grab points for the object. These points determine where the hands will grab the object.

1. Instantiate a child scene and choose the appropriate `grab_point_hand` scene (left or right hand, depending on the requirement).
2. The grab point will be added but will not be visible initially. Toggle visibility to make it appear:

![image11](https://github.com/user-attachments/assets/63e18c65-034c-49ca-ad3b-2fa2ab50d542)

3. Position the grab point where you want it on the object. For even better interaction, you can adjust the pose of the hand to match the object's shape or purpose. Select a pose from the following folder:  

``addons/godot-xr-tools/hands/animations``  

![image12](https://github.com/user-attachments/assets/3b0b07ad-b1d0-46c4-8435-58185a4f9366)

Your pickable object is now ready for use in the VR environment!