# Passive Behavior and Movement Catalogue of an Entity

- [Passive Behavior and Movement Catalogue of an Entity](#passive-behavior-and-movement-catalogue-of-an-entity)
  - [When Are They Used?](#when-are-they-used)
  - [Immobile Behavior](#immobile-behavior)
  - [Camper Behavior](#camper-behavior)
  - [Path Follower Behavior](#path-follower-behavior)


## When Are They Used?

Passive mode is active when the entity has not detected the player. There are multiple cases depending on the entity:

- When the player gets too close to the entity.
- When the player interacts with the entity (e.g., dialogue).
- When the player attacks the entity.

As long as the player does not perform an action associated with the entity, the entity remains in passive mode.

## Immobile Behavior

In this case, the entity does not move from its spawn point.

## Camper Behavior

Entities can move but only within a certain radius of their spawn point. They perform random but coherent movements that keep them within that defined area.

## Path Follower Behavior

This behavior is more of a routine, usually seen in NPCs or guards. The entity follows a predefined route, either forming a loop or continuously moving back and forth.