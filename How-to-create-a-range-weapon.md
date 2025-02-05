## # Here you'll learn how to create a fireball 🔥🎱
_** The appaerance**_
A fireball is basically a **RigidBody3d** where we added an **appearence** and a **collision shape**.

Follow the next steps : 
1. Create a new scene, and name it as you want 
<img width="920" alt="Capture d’écran 2025-02-05 à 09 01 45" src="https://github.com/user-attachments/assets/7dc1574e-cf6f-4d28-9878-e4d76dbe9de6" />


2.Add 1 child which is a _**MeshInstance3d**_  👦

<img width="227" alt="Capture d’écran 2025-02-05 à 09 04 58" src="https://github.com/user-attachments/assets/273eb614-c146-4872-b824-0f6405164775" />


3. Add an other child which is a _**CollisionShape3D**_  👦
<img width="227" alt="Capture d’écran 2025-02-05 à 09 06 52" src="https://github.com/user-attachments/assets/9e562817-e9b2-4317-990f-2c9557caeee4" />


Then you have your fireball. The scene fireball. To make it credible as a fireball we must change the color. 
### How to change the color ?  🎨

Click on the MeshInstance3D, then go in the inspector. Then click on materials and select the StandardMaterial3D. 


<img width="1704" alt="Capture d’écran 2025-02-05 à 09 10 44" src="https://github.com/user-attachments/assets/c661a199-f936-46d2-bc2f-9edb8bf01ef2" />


After go to albedo, enabled it, and choose an warm color. 
Then go to Emmission, that part change the reflected color. 

<img width="363" alt="Capture d’écran 2025-02-05 à 09 13 15" src="https://github.com/user-attachments/assets/23357c34-3bc2-4fb4-82df-aeb51d6cfbbd" />



Now the fireball exists with the right color 😎 . 
Of course sometimes you'll need to change the size, that's why you should go on the MeshInstance3D, and modify you're radius and height.


If you want to attach a script to the ball which recreates the operation of a fireball, you should follow those principles : 

1. [Detect when the right button is clicked.](https://github.com/dallatIkes/projetGL/wiki/Detect-when-a-button-is-clicked) 
or (https://github.com/dallatIkes/projetGL/wiki/Developper's-Tips)
2. Then instantiate the scene of your fireball. It's better if the fireball colission is disabled. 
3. At the begining the fireball mode is set to 0. With this the fireball follows the left hand's position. 
4. [Detect when the button is released](https://github.com/dallatIkes/projetGL/wiki/Detect-when-a-button-is-released). 
5. The fireball now take the hands velocity and no longer follows the left hand. The mode is set to 1. Don't forget to enabled the collision.


Please follow the links when it is possible, or search the corresponding code in the bole.gd
