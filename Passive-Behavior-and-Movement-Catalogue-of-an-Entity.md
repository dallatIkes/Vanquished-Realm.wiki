# 📜 Passive Behavior and Movement Guide for Entities
- [📌 When Is Passive Mode Active?](#-when-is-passive-mode-active)
- [🛑 Stationary Behavior](#-stationary-behavior)
- [🎯 Roaming Behavior](#-roaming-behavior)
- [🛤️ Patrolling Behavior](#%EF%B8%8F-patrolling-behavior)

---

## 📌 When Is Passive Mode Active?

Entities remain in **passive mode** as long as they have not detected the player. This mode applies in several situations:

- The player enters the entity’s detection range.
- The player interacts with the entity (e.g., initiating dialogue).
- The player attacks or provokes the entity.

Unless the player triggers one of these conditions, the entity will continue following its passive behavior.

---

## 🛑 Stationary Behavior

In this mode, the entity remains fixed at its spawn location, **without moving** at all.

---

## 🎯 Roaming Behavior

Entities assigned to this behavior can move freely but **only within a limited radius** of their spawn point. Their movements are random but remain within the designated boundary.

---

## 🛤️ Patrolling Behavior

This behavior is commonly used for **NPCs or guards** that follow a predefined route. The entity follows a set path that can be configured to:

- **Loop continuously** along the route.
- **Move back and forth** between points in the path.

---

🎉 With these behaviors set up, your entities will feel more dynamic and interactive in the game world! 🚀
