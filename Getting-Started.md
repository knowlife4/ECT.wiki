# Creating an Entity

## Create a new C# script

It is highly recommended to keep entities and components in separate files.
If Unity adds stuff to this file by default, I recommend deleting all of it as we will not be using MonoBehaviours.

## Import ECT

Simply add `using ECT` to the top of your file.

## Create your Entity class

Create a new public class with the same name as your C# script and inherit from `ECTEntity<>`.
Our generic is going to be the entity class.
> Ex. `public class PlayerEntity : ECTEntity<PlayerEntity>`

## Execute the Entity Systems

Entities handle executing the systems they contain.
Entities have access to all of the standard Unity functions (such as Update).
We need to call `UpdateChildren()` to update the child systems.
> Ex. `void Update () => UpdateChildren();`

## You're Done!

You have officially created an entity, it's as easy as that.

    using ECT;

    public class PlayerEntity : ECTEntity<PlayerEntity>
    {
        void Update () => UpdateChildren();
    }

***

# Creating a Component

## Create a new C# script

It is highly recommended to keep entities and components in separate files.
If Unity adds stuff to this file by default, I recommend deleting all of it as we will not be using MonoBehaviours.

## Import ECT and UnityEngine

Simply add `using ECT` and `using UnityEngine` to the top of your file.

> Ex. `using ECT; using UnityEngine;`

> Note: In the future adding `using UnityEngine` will no longer be required.

## Create your Component Class

Create a new public class with the same name as your C# script and inherit from the child class `EntityComponent` of your entity.
> Ex. `public class PlayerMovement : PlayerEntity.EntityComponent`

## Create a ComponentSystem

Within your component, create a new class called "ComponentSystem" derived from `ComponentSystem<>` with the generic being the component class.
> Note: It does not have to be called ComponentSystem, but this is recommended as it will make referencing this later a lot easier.

> Ex. `public class ComponentSystem : ComponentSystem<PlayerMovement>`

## Override the System Property

We need to link our newly created system to our component.
To do this override the protected get-only property System, and return an instantiation of your system.

> Ex. `protected override ISystem System => new ComponentSystem();`

## Create an Asset Menu

To be able to create instances of your component, you must add the "CreateAssetMenu" attribute to your component.
> Note: This requirement will be removed in the future.
> Ex. `[CreateAssetMenu(menuName = "PlayerEntity/Movement")]`

## You're Done!

You have officially created a component, it's as easy as that.

    using ECT;
    using UnityEngine;

    [CreateAssetMenu(menuName = "PlayerEntity/Movement")]
    public class PlayerMovement : PlayerEntity.EntityComponent
    {
        protected override ISystem System => new ComponentSystem();

        public class ComponentSystem : ComponentSystem<PlayerMovement> { }
    }

***