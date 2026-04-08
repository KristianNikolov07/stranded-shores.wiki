## Creating a custom `Structure` scene

Create a scene from the custom node `Structure`

Fill in the fields

Add a `Sprite2D` and a `CollisionShape2D`

When done, save the scene in `Scenes/Structures` and if you made customs scripts for it, put them in `Scripts/Structures`

> It's recommended to use an existing `Structure` as a base. You can find them in `Scenes/Structures`.

## Creating an `Item` for the `Structure`

Navigate to `Resources/Items/StructureItems/`

Right-click -> `New Resource` -> select `StructureItem`

Fill in the fields, making sure to assign `Structure Scene` to the scene you just created

Click `Set Path` to auto-fill `Item Path`

Save the resource

## Adding the structure to the world generator

Open the `Scenes/Worlds/Main`

Select the `WorldGen` node for the scene tree

In the inspector add a new `SpawnChance` object to the `Structures` array

Fill in the `Scene` and the `Chance`(0 to 100) in has to spawn