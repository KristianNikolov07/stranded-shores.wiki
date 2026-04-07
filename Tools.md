## Creating the Tool Scene
A Tool requires a scene that defines its in-world behavior before the resource can be created.

Your scene's root node must have a script containing:

* A signal named hit
* A func use() -> void function

> It's recommended to use an existing tool as a base. You can find them in Scenes/Tools/.

Once done, save the scene in `Scenes/Tools/` and if you wrote a new script for it, save it in `Scripts/Tools/`

## Creating the Tool Resource

Navigate to `Resources/Items/Tools/`

Right-click -> `New Resource` -> select `Tool`

Fill in the fields, making sure to assign `Tool Scene` to the scene you just created

Click `Set Path` to auto-fill `Item Path`

Save the resource