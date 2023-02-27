Entity Component Tree focuses on separating data into 3 categories; Serialized, Non-Serialized, Scene Reference.

* Serialized data is data that is persistent and saved, such as the player's jump height.
* Non-Serialized data is data that is changed during runtime, such as the player's velocity.
* Scene Reference data is data that only exists within the world, such as a reference to the player's camera.


### Let's start with the basics:

# System
Systems are responsible for **non-serialized** data.

This means systems can change data, so this is usually where actual logic is stored.

> Ex. A system for rotating an entity towards the player.

# Component
Components are responsible for **serialized** data.

This means components CAN'T change data, but all of their data can be modified from the inspector.

> Ex. A component that stores the rotation speed of an entity that rotates towards the player.

# Entity
Entities are responsible for **scene reference** data.

This means that entities can technically modify data, though this isn't recommended as you lose a lot of the benefits that come with ECT.

An entity should be used to reference things within the scene, such as a camera or collider, and pass that information to its systems.

> Ex. An entity that interacts with the player.