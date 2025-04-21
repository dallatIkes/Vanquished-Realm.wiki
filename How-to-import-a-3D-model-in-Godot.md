## Here you'll find how to import a 3D model in GODOT. 
Make sure to **have your model** in an already existing file. 

Follow those steps : 
### 1. Place the folder that contains your model in your project folder. Especially in the folder 3D model, that you must create if it not exists.
Call the folder 3D_Models 
Put your model in the right folder.

<img width="180" alt="Capture d’écran 2025-04-04 à 15 23 12" src="https://github.com/user-attachments/assets/396d39ad-6a95-4819-b5c8-faa7db642803" />

<img width="182" alt="Capture d’écran 2025-04-04 à 15 26 20" src="https://github.com/user-attachments/assets/4ead6e37-a3d2-4bb7-8f99-4d11ce97f028" />



### 2. You just drag and drop the model in the scene. 

https://github.com/user-attachments/assets/f3ae8596-97b8-4791-a971-e4efa689b0a0

### 3. You can drag and drop the model as a son of a node.

Note: If the node is a mob, don't forget to put a Mesh3DInstance as a child of the node in order for the damage effect to work (and use the Mesh in Entities/Effects which is invisible).

