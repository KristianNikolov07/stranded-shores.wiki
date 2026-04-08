## Prerequisites

* [Godot](https://godotengine.org) 4.x installed
* Basic knowledge of GDScript and the Godot editor
* [Git](https://git-scm.com/install/) installed

## Setting Up Your Mod Environment
Clone the Stranded Shores modding repository:
```
git clone https://github.com/KristianNikolov07/stranded-shores
```

After that open Godot, click on Import and select the `project.godot` file inside the repository folder.

![Import](https://github.com/KristianNikolov07/stranded-shores/blob/main/.github/images/BuildInstructions/Import.png)  
![ProjectFile](https://github.com/KristianNikolov07/stranded-shores/blob/main/.github/images/BuildInstructions/ProjectFile.png)

## The project structure
Before modding you need to be familiar with the project's structure

```
stranded-shores/
├── addons/         # Godot addons
├── Assets/         # Textures, sounds, fonts, and other media
├── Resources/      # Item, Recipe, and other game resources (.tres files)
├── Scenes/         # Godot scenes (.tscn files)
└── Scripts/        # GDScript files (.gd)
```

When adding or changing content, place files in the appropriate folder, for example:

New item resources go into `Resources/Items/`
New recipe resources go into `Resources/Recipes/`
New textures go into `Assets/Textures`
New scenes go into `Scenes/`

## Exporting the mod

When done click on `Project -> Export`
   
   ![ExportButton](https://github.com/KristianNikolov07/stranded-shores/blob/main/.github/images/BuildInstructions/ExportButton.png)  

Select the preset named `mod`

   ![ModPreset](https://github.com/KristianNikolov07/stranded-shores/blob/main/.github/images/ModInstructions/Exporting/ModPreset.png)

Go to the `Resources` tab and make sure the all the files you've modified are selected

   ![ResourcesSection](https://github.com/KristianNikolov07/stranded-shores/blob/main/.github/images/ModInstructions/Exporting/ResourcesSection.png)

Fill in the mod options
    
   ![ModOptions](https://github.com/KristianNikolov07/stranded-shores/blob/main/.github/images/ModInstructions/Exporting/mod_options.png)

Click on `Export PCK/ZIP` and make sure to save the file with the `.pck` extention.
