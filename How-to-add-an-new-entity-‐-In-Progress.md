# How to add an new entity - In Progress

- [How to add an new entity - In Progress](#how-to-add-an-new-entity---in-progress)
  - [Add a NavigationRegion3D](#add-a-navigationregion3d)
  - [Add the entity](#add-the-entity)
    - [Create the node](#create-the-node)
    - [Add node to your entity](#add-node-to-your-entity)
    - [Add the entity into your map](#add-the-entity-into-your-map)
    - [Add a script to your entity](#add-a-script-to-your-entity)
    - [Add characteristic to your entity](#add-characteristic-to-your-entity)
      - [How to choose your behavior](#how-to-choose-your-behavior)
      - [How to select characteristics](#how-to-select-characteristics)
        - [For the camp behavior in passive mode](#for-the-camp-behavior-in-passive-mode)
        - [For the following path behavior in passive mode](#for-the-following-path-behavior-in-passive-mode)
        - [For the aggressive mode](#for-the-aggressive-mode)



## Add a NavigationRegion3D

First of all, you need to have a NavigationRegion3D in your main Node.  
To do this, check if all of the element of your map are a son of a Node NavigationRegion3D.

![image1](https://github.com/user-attachments/assets/23d5613e-e3f0-4aef-846e-8d693b90a77a)


After that, you have to precalculate this area. To do this, you have to click on the NavigationRegion3D, the, click on button here :

![image2](https://github.com/user-attachments/assets/ffa6e633-ff6c-450c-8459-7b34c0693750)

Well done, you have now a NavigationRegion3D for your new entity !!!


## Add the entity

### Create the node

Now, we will see how to create your entity. The first step is to create a new scene in your folder. For this example, I have created a new entity called "Tuto" in my folder **Entities->Creature->Scenes** but it doesn't matter.

![image3](https://github.com/user-attachments/assets/35d1644b-64b6-45bf-ae04-57efd6e5dcc6)

Your new node need to inherit from the node CharacterBody3D.

![image4](https://github.com/user-attachments/assets/1b0ce5b3-29c7-4669-a5e8-f96d64b33d54)

### Add node to your entity

You have now your new entity but it doesn't have anything. You need to add to her some node, child of your CharacterBody3D.  

The first node to implement is a MeshInstance3D to see your entity (see the documentation "how to add a sprite" for a better visual). 

![image5](https://github.com/user-attachments/assets/f3bf0442-db10-4bea-96d7-612e633cd8c3)

Choose a shape for your entity, Capsule3D for example.

![image6](https://github.com/user-attachments/assets/1b4a501f-5cc8-4163-a598-5c86a9608534)

The next thing to implement is a CollisionShape3D, else your entity doesn't have collision and goes through the floor.

![image7](https://github.com/user-attachments/assets/db9ba28b-6e05-4bef-ab60-03dc28ced6df)

Then,add a square shape to your collision shape :

![image8](https://github.com/user-attachments/assets/6c110804-3cc2-4b9a-806f-c97da9b78239)

You need to modify the size of your collision box ((1,2,1) for a basic mesh) :

![image9](https://github.com/user-attachments/assets/6508aeba-134e-4774-889c-6b12918d55a4)

The last node that you need to add is a node NavigationAgent3D.

![image9-5](https://github.com/user-attachments/assets/95a6b71a-ff57-43d6-9d13-8dab5fa32d5e)

Well done, you have now your entity ...

### Add the entity into your map

... but if you launch your game, you will not see your entity. You need to add it into your map. To do this, I recommend you to create a Node3D, son of your map's node, and called "Entity" to tidy all of your entity here.

![image10](https://github.com/user-attachments/assets/2dc24468-68f1-4bf4-9b5a-f9c6fa374bf7)

Next, drag and drop your entity's scene from your file explorer into your node "Entity".

![image11](https://github.com/user-attachments/assets/f776a661-becc-4a55-9e06-c01ff6b9d756)

Now, you should see your entity on your map.

![image12](https://github.com/user-attachments/assets/40b3a7d2-eedf-4a4d-a8af-a29c4b890d55)

You can place now your entity directly in the viewport at its spawnpoint.

### Add a script to your entity

You have now a entity on your map but it doesn't do anything. You have to implement a script to do this.

The first step is to create a new script in your folder. I recommend you to called your script by the same name of your entity. For this example, I have created a new script called **Tuto** in my folder **Entities->Creature->Script**.

![image13](https://github.com/user-attachments/assets/67085155-9169-4a7a-80a9-43ce92df8dbe)

Then, copy and paste this script into your new file : 

```gdscript
class_name Tuto

extends Creature

# Called when the node enters the scene tree for the first time.
func _ready() -> void:
	super._ready()

# Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta: float) -> void:
	super._process(delta)
	
```

Then, you have to drag and drop your script from your file selector to your "CharacterBody3D" node.

*****

### Add characteristic to your entity

Now, you have to choose the behavior of your entity.

#### How to choose your behavior

All of the entity have 2 modes, the passive mode and the aggressive mode. 

The passive mode is when the entity hasn't detected the player and you can choose between [3 behavior](https://github.com/dallatIkes/projetGL/wiki/Passive-Behavior-and-Movement-Catalogue-of-an-Entity).

The aggressive mode is when the entity has detected the player and you can choose between [5 behaviors](https://github.com/dallatIkes/projetGL/wiki/Aggressive-Behavior-and-Movement-Catalogue-of-an-Entity).

You must also choose how your entity can detect player.

#### How to select characteristics

On the left side bar, you have a tab called **Entity->Behavior->Choose Behavior**. 

![image14](https://github.com/user-attachments/assets/7e42ad72-101f-4f97-a7ea-5ca0df31c13c)

Here, you have 3 drop down menu : 
- **P Mode** for the passive mode
- **A Mode** for the aggressive mode
- **T Mode** for the way to pass to aggressive mode

Next, you have several possibilities :

##### For the camp behavior in passive mode

Open the tab **Camp passive mode** and complete the field for the radius.

![image15](https://github.com/user-attachments/assets/423ff866-725d-4316-95c7-45f444308edb)

##### For the following path behavior in passive mode

Open the tab **Following path passive mode** and complete **List of Position** with all the position the entity have to visit in order.

Then, if you want your entity to make a loop into this position, set **Reverse** to 0 else, if you want your entity to travel through position back and forth, set **Reverse** to 1.

![image16](https://github.com/user-attachments/assets/d6d6e2e1-316f-4ff6-a416-45cd1b12720e)

##### For the aggressive mode

Here, you have 3 distance to set :
- **Cac Distance** for the distance from which the entity will go on the player
- **Dist Distance** for the distance at which the entity want to be to shoot player
- **Stop Feeling Distance** for the distance at which the entity will stop targeting player

![image17](https://github.com/user-attachments/assets/8f75fbe8-2acc-4fce-a5fc-21c080e8049c)
