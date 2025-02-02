# Aggressive Behavior and Movement Catalogue of an Entity

- [Aggressive Behavior and Movement Catalogue of an Entity](#aggressive-behavior-and-movement-catalogue-of-an-entity)
  - [When Are They Used?](#when-are-they-used)
  - [Fleeing Behavior](#fleeing-behavior)


## When Are They Used?

The aggressive mode is activated when the entity detects the player. There are multiple cases depending on the entity:

- When the player gets too close to the entity.
- When the player interacts with the entity (e.g., dialogue).
- When the player attacks the entity.

Once the player performs an action associated with the entity, the entity switches to aggressive mode.

## Fleeing Behavior

This is the least aggressive behavior within the aggressive mode. It applies to entities that are not truly aggressive. When in aggressive mode, the entity moves in the opposite direction of the player to avoid being killed.

## Immobile Behavior

Like the fleeing behavior, this is not inherently aggressive. It suits non-player characters (NPCs) or guards that stop moving and look at the player during interactions.
Melee (Close Combat) Behavior

This is likely the most commonly used aggressive behavior. Once in aggressive mode, the entity moves directly toward the player, avoiding obstacles, to engage in melee combat.

## Ranged Behavior

This applies to entities that attack from a distance. Once aggressive, the entity moves toward the player but maintains a certain distance to attack. If the player gets too close, the entity will attempt to move away while maintaining a lower movement speed than its normal pace.

## Mixed Ranged and Melee Behavior

A combination of the previous two behaviors. Initially, the entity follows the ranged behavior. However, instead of retreating when the player gets too close, it switches to melee behavior and moves toward the player to attack.