This is a list of known bugs/issues for ONLY the 3.6 version of cats, some might be fixed, some might not be. 

## Material Combiner issues:

- First if you check the combine same materials button in the settings of the Fix Model button, it doesn't seem to do anything. (Might be fixed).
- Second if you fix the model then try and use material combiner then it doesn't seem to combine the same materials. (Might be fixed).
- Materials go black when hitting the fix button. (Attempted fix however broke material combiner, this issue may not be fixed but I am still looking into it).

### Material Combiner Plugin issues.
There are some issues with Material Combiner plugin, these are the common fixes.

#### After clicking "Save atlas to.." the materials are simply merged or the atlas image does not have all the textures
- Textures are packaged in a .blend file. You need to save the .blend somewhere and click File > External data > Unpack All Into Files (to any directory of your choice).
- Your version of Blender is not in English, in this case the nodes will be named differently, their names are strictly written in the script. You need to manually rename the nodes to their own names, or switch the blender version to English and regenerate the nodes by re-importing the model.
- You are using an unsupported shader (Surface property of material). You can view the file [utils/materials.py](https://github.com/Grim-es/material-combiner-addon/blob/master/utils/materials.py) to see what shaders are supported or what node names should be.

#### Pillow installation process is repeated
- Make sure the VPN is not currently active.

- **Windows** | Make sure Blender isn't installed from the Windows Store because it's not supported.


## Importing 

- When importing an pmx file for the first time, sometimes you will get an error, you can ignore this error and try again and it should just work. (I looking into a fix).

I currently adding known issues for 4.0 as this is not a LTS yet.

## Material Combiner Issues