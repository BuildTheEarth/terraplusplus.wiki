For the sake of simplicity, when creating a new Build the Earth world, use the **`World Type: Build the Earth`** in the `More World Options...` screen as shown below.

![](https://raw.githubusercontent.com/DavixDevelop/TerraLidar/master/images/world_type.png "World Type: Build the Earth")

But if you want to manually configure the world options, using the world type `Planet Earth`, first use the value `7318261.522857145` for the scale values (as shown in step 1), then switch the projection to `BuildTheEarth Conformal Dymaxion` (as shown in step 2), then add a new transform (step 3), and change the newly added transform to `Vertical Flip` (step 4).

![](https://raw.githubusercontent.com/DavixDevelop/TerraLidar/master/images/world_options.png "Terra++ World Options")

If you are experiencing problems delete `terra121.cfg` and `terraplusplus.cfg` from the  `.minecraft/config` folder, delete the `terraplusplus` folder in `.minecraft`, and start over.

## Loading existing world

Terra++ automatically loads old terra++ worlds, but if you are experiencing problems like crashes do the following. 

- Download [NBTExplorer](https://github.com/jaquadro/NBTExplorer/releases/tag/v2.8.0-win) and open it
- Expand your save by clicking on the `+` icon before 
- Expand `level.dat` 
- Expand `Data` and scroll down to `generatorOptions`
- Double click on `generatorOptions` and paste the following into the text box:

```json
{
    "projection": {
        "scale": {
            "delegate": {
                "flip_vertical": {
                    "delegate": {
                        "bte_conformal_dymaxion": {}
                    }
                }
            },
            "x": 7318261.522857145,
            "y": 7318261.522857145
        }
    },
    "useDefaultHeights": true,
    "useDefaultTrees": true,
    "version": 2
}
```
- After that, click on `OK`
- Click on the save icon

Keep in mind, by doing this, you will delete the previous options, like using custom terrain. To set it up again, follow the [`Custom terrain dataset guide`](https://github.com/BuildTheEarth/terraplusplus/wiki/Custom-terrain-dataset-guide#e-using-your-generated-dataset), starting at step `E. Using your generated dataset`. Like mentioned before, it is recommended to delete `terra121.cfg` and `terraplusplus.cfg` from the `.minecraft/config` folder. **If your `heights` folder (`.minecraft\terraplusplus\config\heights`) contains the old `*.json5` file, delete it and the `.json` file, and recreate the config file using the guide. This is very important.**