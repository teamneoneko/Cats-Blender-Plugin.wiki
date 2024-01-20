# Common Issues
### Here you will find a list of common issues with The Unofficial version of Cats.

#### My Materials go black when using the fix function?

This is because you haven't assigned an texture to the material, when you use the fix function cats will automatically assign a black texture to your materials if haven't assigned one. This is my workaround for a bug which was removing the material nodes. I am working on a full fix for the issue, but for now all you have to do is assign a new texture to the material. However please make sure you have done the following.

* Make sure you are using the recommended version of Blender.
* Make sure you cat's is up to date.

If you have done the above you can also try:

*  Ensure you have textures assigned to all you materials, even if it's just a simple white texture.
*  You can downgrade to version 2.15.26 of the VRM Addon https://github.com/saturday06/VRM-Addon-for-Blender/releases/download/2_15_26/VRM_Addon_for_Blender-2_15_26.zip
* Lastly you can try to set material combiner's override to the Lit Color Texture for every material.

#### My blender has crashed, why why why?

* Ensure you are using the recommended version of blender which you can see on the main page or in the readme. 
* Ensure cats is up to date!
* If your still having issues please open an issue [here!](https://github.com/Yusarina/Cats-Blender-Plugin-Unofficial-/issues)

#### I Using blender from the windows store and I am having issues installing your plugin!

* This is a simple fix, DO NOT USE THE WINDOWS STORE VERSION! it's not supported and causes issues with alot of plugins, please either use the steam version or the version off the official blender website.