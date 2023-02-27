Entity Component Tree focuses on separating data into 3 categories; Serialized, Non-Serialized, Scene Reference.

* Serialized data is data that is persistent and saved, such as the player's jump height.
* Non-Serialized data is data that is changed during runtime, such as the player's velocity.
* Scene Reference data is data that only exists within the world, such as a reference to the player's camera.


# The Basics

## System
Systems are responsible for **non-serialized** data.

This means systems can change data, so this is usually where actual logic is stored.

> Ex. A system for rotating an entity towards the player.

## Component
Components are responsible for **serialized** data.

This means components CAN'T change data, but all of their data can be modified from the inspector.

> Ex. A component that stores the rotation speed of an entity that rotates towards the player.

## Entity
Entities are responsible for **scene reference** data as well as determining when to actually execute its systems.

This means that entities can technically modify data, though this isn't recommended as you lose a lot of the benefits that come with ECT.

An entity should be used to reference things within the scene, such as a camera or collider, and pass that information to its systems.

> Ex. An entity that interacts with the player.


***
Now our data is all separated, but this leaves a glaring issue, how are we supposed to put these pieces together?

Thankfully ECT handles this for you using only a few easy-to-understand connections.

# The Joints

## Component-System
This is less of a unique concept and more of an important feature.
Each component necessitates the user to define a system, which is subsequently instantiated upon the component's loading.
Moreover, each component embeds a nested, inheritable "Component-System" that automatically comprises all of the requisite references.
> Ex. "RotateTowardsComponent" component has a nested system named "RotateTowardsSystem" that inherits the components child class "ComponentSystem".


## Branch
Branches handle the storing of components and the creation of their subsequent systems.
This is used to give either an entity or component its own list of child components.
Entities have this implemented automatically, and to give a component this ability, just derive from its child class "ComponentGroup".
> Ex. "PlayerMovement" component may derive from "ComponentGroup" and have child component "PlayerMovementJump".

## References
References allow systems to gain access to the data stored in their corresponding component and entity.
> Ex. "PlayerMovementSystem" has access to their parent "PlayerMovement" to use the serialized data "MovementSpeed".

## Actions
Actions allow functions to subscribe to it, in which they are all executed when the action is executed.
> Ex. "PlayerAnimationSystem" subscribes to the "OnLand" action in the "PlayerMovementSystem" to play an animation when the player hits the ground.

## Validations
Arguably the most important of the features to be familiar with, validations allow you to pull data from somewhere else and verify that it is valid.
When writing a system, you should only ever reference the "Component" directly.
Since systems are created by components, we can always guarantee that the corresponding component exists.
This however does not apply to, say, the player's camera.
If for some reason the player camera is destroyed, we don't want to be attempting to use it.
When creating a system, you can give it a list of validations to pull data from when executing, and if any of these validations don't pass, we simply do not execute the system.
> Ex. "PlayerAnimationSystem" needs to subscribe to the "OnLand" action of "PlayerMovementSystem", but what if the player doesn't have this component?
> To prevent this the user is forced to pull in "PlayerMovementSystem" via a validation to prevent NullReferenceExceptions.