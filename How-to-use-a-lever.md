## Step 1 : 

Instantiate the lever and the object you want to activate with it in your scene. Make sure that your receiving object has a script attached to it, it will be necessary to connect the signal.

## Step 2 : 

With the lever selected, open the "Node" tab on the right to see all the signals related to it.
![lever_1](https://github.com/user-attachments/assets/23a1ecb5-7764-472c-9978-2f04683c24ab)

## Step 3 : 

Double click on the signal you're interested in (either *down_position*, *neutral_position* or *up_position*) to connect it to another node. This will open a new tab where you can choose the node that will listen to the signal. You can also choose an appropriate name for the function it will trigger.

![Lever_2](https://github.com/user-attachments/assets/759467d9-c889-4eae-ac3d-a223dc4c3d0e)

You can now edit the object's script to code whatever you may need in this function.
![Lever_3](https://github.com/user-attachments/assets/2af812ee-16e6-42f7-a6a9-68e18b56932b)
