# 👾 How to add a new entity

## 📖 Table of Contents  

### 🛠️ How Entities Work  
1. [Introduction](#%EF%B8%8F-how-entities-work-1)  
2. [How It Works?](#-how-it-works)  
   - [Creating the Base Entity](#1%EF%B8%8F⃣-creating-the-base-entity)  
   - [Adding Necessary Nodes](#2%EF%B8%8F⃣-adding-necessary-nodes)  
     - [3D Mesh](#%EF%B8%8F-3d-mesh)  
     - [Collision Shape](#-collision-shape)  
     - [Navigation Agent](#%EF%B8%8F-navigation-agent)  
3. [Adding the Entity to the Map](#%EF%B8%8F-adding-the-entity-to-the-map)  
   - [Organizing Your Entities](#1%EF%B8%8F⃣-organizing-your-entities)  
   - [Placing the Entity](#2%EF%B8%8F⃣-placing-the-entity)  
4. [Adding a Script to Your Entity](#-adding-a-script-to-your-entity)  
   - [Creating the Script](#1%EF%B8%8F⃣-creating-the-script)  
   - [Writing the Script](#2%EF%B8%8F⃣-writing-the-script)  

### 👾 How to Add an Entity to Your Scene  
5. [Introduction](#-how-to-add-an-entity-to-your-scene-1)
6. [Adding a NavigationRegion3D](#%EF%B8%8F-adding-a-navigationregion3d)  
   - [Check the Scene Hierarchy](#1%EF%B8%8F⃣-check-the-scene-hierarchy)  
   - [Precalculate the Navigation Area](#2%EF%B8%8F⃣-precalculate-the-navigation-area)  
7. [Adding the Entity](#%EF%B8%8F-adding-the-entity)  
8. [Configuring the Entity’s Behavior](#%EF%B8%8F-configuring-the-entitys-behavior)  
   - [Selecting the Behavior Mode](#-selecting-the-behavior-mode)  
   - [Setting Entity Characteristics](#-setting-entity-characteristics)  
9. [Configuring Passive Mode](#%EF%B8%8F-configuring-passive-mode)  
   - [Camp Behavior](#-camp-behavior)  
   - [Path-Following Behavior](#%EF%B8%8F-path-following-behavior)  
10. [Configuring Aggressive Mode](#-configuring-aggressive-mode) 

---

# 🛠️ How Entities Work  

In our project, we've simplified the process of adding a new entity by creating a **generic entity scene**! 🎉  

Now, all you need to do is **instantiate** this scene and tweak its properties directly in the **Inspector** using exported values. However, if you ever need to **modify** how entities work under the hood, this guide will walk you through the manual process.  

---

## 🤔 How It Works?  

Each entity is a **CharacterBody3D** with specific components to make it visible, interactable, and functional in the game. Here's the breakdown of how it's built:  

### 1️⃣ Creating the Base Entity  

Start by creating a new scene for your entity in your folder (e.g., `Entities/Creature/Scenes`).  

![Create Scene](https://github.com/user-attachments/assets/35d1644b-64b6-45bf-ae04-57efd6e5dcc6)  

Your entity should **inherit from CharacterBody3D**:  

![CharacterBody3D](https://github.com/user-attachments/assets/1b0ce5b3-29c7-4669-a5e8-f96d64b33d54)  

---

### 2️⃣ Adding Necessary Nodes  

Now that we have a base entity, let's add some key components:  

#### 🖼️ 3D Mesh  
To **see** the entity in-game, add a **MeshInstance3D** (you can check the "How to Add a Sprite" guide for more details).  

![MeshInstance3D](https://github.com/user-attachments/assets/f3bf0442-db10-4bea-96d7-612e633cd8c3)  

Then, pick a shape for your entity, like a **Capsule3D**:  

![Capsule3D](https://github.com/user-attachments/assets/1b4a501f-5cc8-4163-a598-5c86a9608534)  

#### 🛑 Collision Shape  
Without a **CollisionShape3D**, your entity will fall through the floor!  

![CollisionShape3D](https://github.com/user-attachments/assets/db9ba28b-6e05-4bef-ab60-03dc28ced6df)  

Assign a **Box Shape** to it:  

![Box Shape](https://github.com/user-attachments/assets/6c110804-3cc2-4b9a-806f-c97da9b78239)  

Adjust its size (e.g., `(1,2,1)` for a basic mesh):  

![Resize](https://github.com/user-attachments/assets/6508aeba-134e-4774-889c-6b12918d55a4)  

#### 🗺️ Navigation Agent  
Finally, add a **NavigationAgent3D** to allow movement in the game world.  

![NavigationAgent3D](https://github.com/user-attachments/assets/95a6b71a-ff57-43d6-9d13-8dab5fa32d5e)  

🚀 **At this point, your entity is ready! But it won’t appear in the game just yet...**  

---

## 🗺️ Adding the Entity to the Map  

To make the entity appear in the game, we need to add it to the world:  

### 1️⃣ Organizing Your Entities  
It's best practice to create an **"Entity" node** inside your map's scene to store all entities.  

![Entity Node](https://github.com/user-attachments/assets/2dc24468-68f1-4bf4-9b5a-f9c6fa374bf7)  

### 2️⃣ Placing the Entity  
Drag and drop your entity's scene from the **File Explorer** into the **Entity Node**.  

![Drag & Drop](https://github.com/user-attachments/assets/f776a661-becc-4a55-9e06-c01ff6b9d756)  

Now, you should see your entity on the map! 🥳  

![Entity In-Game](https://github.com/user-attachments/assets/40b3a7d2-eedf-4a4d-a8af-a29c4b890d55)  

You can now move it around in the **Viewport** to set its spawn location.  

---

## 🧠 Adding a Script to Your Entity  

Right now, your entity **does nothing**—let’s give it some behavior!  

### 1️⃣ Creating the Script  
Create a new script in your **Entities/Creature/Script** folder. Name it after your entity (e.g., `Tuto.gd`).  

![Create Script](https://github.com/user-attachments/assets/67085155-9169-4a7a-80a9-43ce92df8dbe)  

### 2️⃣ Writing the Script  
Copy and paste the following **base script**:  

```gdscript
class_name Tuto
extends Creature

# Called when the node enters the scene tree
func _ready() -> void:
    super._ready()

# Called every frame
func _process(delta: float) -> void:
    super._process(delta)
```

*****
# 👾 How to Add an Entity to Your Scene  

This guide walks you through the process of adding an entity to your level in a few simple steps! 🚀  

---

## 🗺️ Adding a NavigationRegion3D  

Before adding an entity, you need to make sure that your scene includes a **NavigationRegion3D** so that entities can move properly.  

### 1️⃣ Check the Scene Hierarchy  
Ensure that all elements of your map are **children** of a **NavigationRegion3D** node:  

![NavigationRegion3D](https://github.com/user-attachments/assets/23d5613e-e3f0-4aef-846e-8d693b90a77a)  

### 2️⃣ Precalculate the Navigation Area  
Select the **NavigationRegion3D** node and click on the **precalculate** button:  

![Precalculate](https://github.com/user-attachments/assets/ffa6e633-ff6c-450c-8459-7b34c0693750)  

🎉 **Great job!** Your new entity can now navigate within this area.  

---

## 🏗️ Adding the Entity  

As mentioned before, the setup has already been done in the **generic entity scene**, which you can find in the following directory:  
📂 `Entities/Creature/Scenes/`  

To add an entity to your level, simply drag and drop the entity scene into your level scene as described [here](#2%EF%B8%8F⃣-placing-the-entity).  

---

## ⚙️ Configuring the Entity’s Behavior  

Now, you need to define how your entity behaves in the game.  

### 🎭 Selecting the Behavior Mode  

Each entity has **two behavior modes**:  
- **Passive Mode** (before detecting the player) → Choose from [3 behaviors](https://github.com/dallatIkes/projetGL/wiki/Passive-Behavior-and-Movement-Catalogue-of-an-Entity).  
- **Aggressive Mode** (after detecting the player) → Choose from [5 behaviors](https://github.com/dallatIkes/projetGL/wiki/Aggressive-Behavior-and-Movement-Catalogue-of-an-Entity).  

You also need to configure how the entity detects the player.  

### 🔧 Setting Entity Characteristics  

On the left sidebar, navigate to:  
📌 **Entity → Behavior → Choose Behavior**  

![Choose Behavior](https://github.com/user-attachments/assets/7e42ad72-101f-4f97-a7ea-5ca0df31c13c)  

You will find **three dropdown menus**:  
- **P Mode** → Passive mode behavior  
- **A Mode** → Aggressive mode behavior  
- **T Mode** → Transition mode (how the entity switches to aggression)  

---

## 🏕️ Configuring Passive Mode  

### 🔵 Camp Behavior  
Go to **Camp Passive Mode** and set the detection **radius**:  

![Camp Mode](https://github.com/user-attachments/assets/423ff866-725d-4316-95c7-45f444308edb)  

### 🛤️ Path-Following Behavior  
Go to **Following Path Passive Mode** and define the **List of Positions** the entity will visit in order.  

- If the entity should move in a **loop**, set **Reverse = 0**.  
- If the entity should move **back and forth**, set **Reverse = 1**.  

![Path Mode](https://github.com/user-attachments/assets/d6d6e2e1-316f-4ff6-a416-45cd1b12720e)  

---

## 🔥 Configuring Aggressive Mode  

Set the following **distances** to fine-tune the entity's attack behavior:  
- **Melee Distance** → The range for melee attacks.  
- **Dist Distance** → The preferred range for ranged attacks.  
- **Stop Feeling Distance** → The distance at which the entity stops chasing the player.  

![Aggressive Mode](https://github.com/user-attachments/assets/8f75fbe8-2acc-4fce-a5fc-21c080e8049c)  

---

🎉 **That’s it!** Your entity is now set up and ready to interact with players! 🚀  

