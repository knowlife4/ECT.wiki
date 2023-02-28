# Using Components

## Creating a Component Instance

To create a component instance, you are going to use the built-in Unity Asset Menu
To access this, simply right click in the Project View and hover over the "Create" option.

> Note: Your component will only show up here if you gave it a `CreateAssetMenu` attribute, though in the future this requirement will be removed.

![image](https://user-images.githubusercontent.com/35436522/221725522-3de4a38b-41dd-4777-827a-73d127376674.png)

Now find your component in this menu, click it, and give the instance a name.

***

# Using Entities

## Assigning Your Entity

Assigning an entity to a GameObject is identical to assigning a MonoBehaviour to a GameObject, simply drop the entity script directly into the inspector.
> Note: This will only work if your entity class has the same name as the C# file.

## Adding Components

To add a component slot to an entity, press the "+" button on the component's subsection in the entity inspector.

![image](https://user-images.githubusercontent.com/35436522/221722380-c29663e8-f364-497e-8598-93147f80544b.png)

Drag and drop a component instance into this slot and you will see its available fields.

![image](https://user-images.githubusercontent.com/35436522/221724211-bee4b12d-cf2d-4f9e-b93f-76e8de97c7b5.png)

## You're Done!
That's about it, you have setup your entity and it should now execute the component systems you assigned.