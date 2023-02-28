# Overridable Methods

Systems have 2 overridable methods, `OnInitialize()` and `OnUpdate()`

`OnInitialize()` executes when the system is created.
> Note: Think of this as the alternative to Unity's `Start()` or `Awake()` methods.

`OnUpdate()` executes when the parent updates it's children.
> Note: Think of this as the alternative to Unity's `Update` method.

# References

All systems have access to references for their Root, Parent, and Component.

These are used to pass data into the system for processing.
> Ex. `Component.speed`

> Note: You should only ever use references within a validation unless you are referencing the component.

# Validations

Validations are a very important part of system design as this is how you get outside data into your system.
You should never reference anything outside of the system or system's component without first validating it.

To implement validations, override the protected property called Validations like so:

    protected override ECTValidation[] Validations => new[]
    {

    };


## Bool Validation

A bool validation is by far the simplest form of validation.

A bool validation simply checks if a bool is true, and if it is, it's validated.

This can be useful for disabling certain systems during certain conditions.

> Ex. `new(bool)`

## Validating a Reference

It is important to validate scene references before using them to guarantee that they exist and avoid NullReferenceExceptions.

When validating a reference, we usually pass the data to a local variable to confirm that this data is safe in the future.
> Ex. `ECTValidation.Validate(input, out output)`

## Querying for a System

A System Query is important for getting data from another system on the entity.

System Querys are used to check if an entity contains a component, and if it does, retrieve it.

> Ex. `QuerySystem(out system)`

> Note: This only works if an entity contains only a single instance of the system you are querying for.

## That's it!

These are all of the built in validation types you'll be using.

Here's how they all look in an example:

    public class ComponentSystem : ComponentSystem<MovementVelocity>
    {
        MovementRaycast.ComponentSystem raycastSystem;
        CharacterController controller;

        protected override ECTValidation[] Validations => new[]
        {
            new(Component.use),
            ECTValidation.Validate(Root.Controller, out controller),
            QuerySystem(out raycastSystem),
        };
    }

If any of these validations fail, the system doesn't execute.

# Final Thoughts

Using all of these features, you should be able to confidently reach the functionality you are looking for.

Let's take a look at an example utilizing all of these features:

    public class ComponentSystem : ComponentSystem<CameraZoom>
    {
        PlayerCamera.ComponentSystem cameraSystem;

        float desiredDistance = 10;

        protected override ECTValidation[] Validations => new[]
        {
            QuerySystem(out cameraSystem), //Validation
        };

        protected override void OnUpdate() //Override Method
        {
            cameraSystem.CamMovement.z = Mathf.Lerp(cameraSystem.CamMovement.z, desiredDistance, Time.deltaTime * Component.pushSpeed); //Reference
        }
    }
