# Common Issues
### Here you will find a list of common issues with The Unofficial version of Cats.

#### Why is X feature not on my version of blender?
If a feature listed [here](https://github.com/Yusarina/Cats-Blender-Plugin-Unofficial-/wiki/Features) is not on your version of blender this is because you are using either an older version of blender or a non LTS version.  the features list is for the latest LTS blender version that cats support, which is currently blender 3.6.x, some features may not be on older versions of blender or even newer versions of blender as our priority is the latest LTS version. Not a non LTS version of blender like blender 4.0/4.1.

If you have a feature/ option which is in your version of cats but not in newer versions of cats that means we dropped support for that feature at somepoint. You can find all legacy features [here](https://github.com/Yusarina/Cats-Blender-Plugin-Unofficial-/wiki/Legacy-Features)


#### I have an issue on Blender 4.0/ 4.1
Though I have gone to my best effort to make cats work with 4.0, some things may not work so don't use blender 4.0. Iv'e basically plastered it everywhere that 4.0 has issues and updates will be slow as I am waiting for MMD tools to update. Feel free to report issues but there most likely won't be fix unto the next Blender LTS is out which will be 4.2. I MASSIVELY advise you use blender 3.6 for now.

#### I using blender 2.8 to 3.5, the plugin no worky

We don't support those versions, maybe read the requirements [here](https://github.com/Yusarina/Cats-Blender-Plugin-Unofficial-/wiki/Requirements).

#### My Materials go black/ white when using the fix materials function?

This is because you haven't assigned an texture to the material, when you use the fix materials function cats will automatically assign a white color to your materials if haven't assigned one. if your having other issues other then this then please do the following:

* Make sure you are using the recommended version of Blender.
* Make sure you cat's is up to date.

If you have done the above you can also try:

*  Ensure you have textures assigned to all you materials, even if it's just a simple white texture.
*  You can downgrade to version 2.15.26 of the VRM Addon https://github.com/saturday06/VRM-Addon-for-Blender/releases/download/2_15_26/VRM_Addon_for_Blender-2_15_26.zip

#### My blender has crashed, why why why?

* Ensure you are using the recommended version of blender which you can see on the main page or in the readme. 
* Ensure cats is up to date!
* If your still having issues please open an issue [here!](https://github.com/Yusarina/Cats-Blender-Plugin-Unofficial-/issues)

#### I Using blender from the windows store and I am having issues installing your plugin!

* This is a simple fix, DO NOT USE THE WINDOWS STORE VERSION! it's not supported and causes issues with alot of plugins, please either use the steam version or the version off the official blender website as no support will be given to windows store users.

#### The Update checker keeps saying there is a new version!

* You are most likely using an old version of the plugin, please ensure you are using the latest release for your version of blender.
    * For blender 3.6 your plugin should be reporting version 3.6.x.x (the x.x is the cats version number like 3.6.4.1) and for blender 4.0 your plugin should be reporting version 4.0.x.x (the x.x is the cats version number like 4.2.2.1).
    * If your plugin is reporting older versions like 0.50.0 or 3.6.4 (Without the last number like 3.6.4.1), this means you have an outdated plugin and the updater has not been updated to account for the new version numbers on older versions of the plugin.
* Lastly, sometimes if you are on a VPN the version checker will sometimes freak out, however it seems only certain vpn's providers cause this and it's not something I can fix.

If you are using an older version of the plugin like 0.50.0, 0.40.0 or new version letters before 3.6.4.1 and 4.2.2.1 (Like 3.6.4 and 4.2.2 without the last number) and etc which does not reflect the newer version numbering, DO NOT REPORT THE UPDATER ISSUE. Update you plugin as this will most likely resolve your issue, any issues created for the above will be instantly closed unless it's an fully legit issue with the updater.

#### The Update checker keeps trying to update me to a version of the plugin which is for a different version of blender, why?

We have updated the updater to tell the difference between different version of blender for the plugin, you are most likely have a old version of the plugin, please manually update the plugin for your version of blender. 
