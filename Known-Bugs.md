#### This is a list of known bugs/issues for cats!

There is no current known bugs for Cats, if you have found one [click here](https://github.com/Yusarina/Cats-Blender-Plugin-Unofficial-/issues) to report it.

DO NOT REPORT BUGS ON MY DISCORD AND DO NOT REPORT BUGS OR ISSUES ON THE OFFICIAL CATS DISCORD AS WELL.


## Third Party Addons Known Bugs/ Issues:

### Material Combiner Plugin issues.
There are some issues with Material Combiner plugin, these are the common fixes.

#### After clicking "Save atlas to.." the materials are simply merged or the atlas image does not have all the textures
- Textures are packaged in a .blend file. You need to save the .blend somewhere and click File > External data > Unpack All Into Files (to any directory of your choice).
- Your version of Blender is not in English, in this case the nodes will be named differently, their names are strictly written in the script. You need to manually rename the nodes to their own names, or switch the blender version to English and regenerate the nodes by re-importing the model.
- You are using an unsupported shader (Surface property of material). You can view the file [utils/materials.py](https://github.com/Grim-es/material-combiner-addon/blob/master/utils/materials.py) to see what shaders are supported or what node names should be.

#### Pillow installation process is repeated
- Make sure the VPN is not currently active.

- **Windows** | Make sure Blender isn't installed from the Windows Store because it's not supported.

If you have any further issues with material combiner please start an issue [here](https://github.com/Grim-es/material-combiner-addon/issues), Material combiner has nothing to do with the cats plugin we only embed the UI into ours.
