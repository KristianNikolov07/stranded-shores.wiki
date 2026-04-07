## Creating a plain `Item`

In the Godot editor, navigate to `Resources/Items/`

Right-click -> New Resource

Create an `Item` resource

Fill in the fields

Click Set Path in order to auto-fill `Item Path` with the resource's location, this is used so the item saves properly in save files

Save the resource

## Creating a custom `Tool`

In order to create a custom `Tool` you first need to make a scene for it's functionality. In order of the tool to work the script attached to the root node of the scene needs to contain:
* A `signal` called `hit`
* A function `func use() -> void` 

I recommend to use the already existing tools as a base. They can be found in `Scenes/Tools`.

After the scene for your `Tool` is ready, save it in `Scenes/Tools`. If you made a new script of it, make sure it's in 'Scripts/Tools'

You can then go to `Resources/Items/Tools`

Right-click -> New Resource

Create an `Tool` resource

Fill in the fields

Click Set Path in order to auto-fill `Item Path` with the resource's location, this is used so the item saves properly in save files

Save the resource