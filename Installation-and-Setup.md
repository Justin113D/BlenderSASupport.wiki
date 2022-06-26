<div style="text-align:center"><img src="images/logo/logo-setup.png" /></div>

---

## Supported Versions of Blender
The Addon is only supported on versions of [Blender](https://blender.org) 2.8 and above. A recommendation is to get Blender through [*Steam*](https://store.steampowered.com/app/365670). This will ensure you're always on the latest version. 

## Installing the Addon
**1.** Download the repository from one of the following methods:
 + Download [the repository as a **.zip**](https://github.com/Justin113D/BlenderSASupport/archive/master.zip)
 + Download the [latest release Source Code .zip](https://github.com/Justin113D/BlenderSASupport/releases/). Please make sure to rename the zip archive to remove any periods in the filename. ie, `BlenderSASupport-v.1.6.6-qf.zip` should be renamed to just `BlenderSASupport.zip`

**2.** Run your version of **Blender** \
**3.** Open the **preferences** and go to the **Add-ons** section \
**4.** Press "**Install...**" in the top right \
**5.** Navigate to the download folder (or wherever you have stored the downloaded .zip file) \
**6. Select the .zip file** and press enter

Congratulations! You have successfully installed the add-on!

## Preferences
![prefs]
As of version 1.6.5, new preferences have been added to the addon. This includes some options that impact a few features of the Addon as well as an updater. 

- **Print Debug** Toggle will toggle on some debug printing to the console where applicable. This will be expanded in the future. **Please be aware that checking the box and having debug printing will slow down both imports and exports**.
- **SA Tools Path** is the path to your installation of the SA Tools. See [here](Getting-the-Sonic-Adventure-Tool-set) for information on getting the tools. If supplied, an additional panel will be available with shortcuts to the following programs.
    - SA Tools Hub
    - SAMDL
    - SALVL
    - Texture Editor
- **Use Project Folder** Toggle will use a loaded Sonic Adventure Project (*.sap) file's project folder location over the Default Path if either are set. **These can only be loaded if you supply a path for the SA Tools.**
- **Default Path** is the default path that any import or export options will start at. This can be useful if you have a specific location you like to export to.

The addon also features an automatic updater built right into it. If there is an update, the addon will notify you when checking the preferences tab or when hovering over the Addon Info panel in the Viewport panels. The updater code can be found [here](https://github.com/CGCookie/blender-addon-updater). Major thank you to CGCookie for developing this easy to integrate updater under the GPL 3.0 License.

## Sonic Adventure Toolset
This addon is best used in conjunction with the SA Tools. The Toolset is what allows for the data for both Sonic Adventure and Sonic Adventure 2 to be converted into formats readable by this addon. You can get the tools from the following links:
- [SA Tools (x86)](https://mm.reimuhakurei.net/SA%20Tools.7z)
- [SA Tools (x64)](https://mm.reimuhakurei.net/SA%20Tools%20x64.7z)

This [link](https://github.com/X-Hax/sa_tools/wiki) will take you to the SA Tools wiki which will help you get started with the tools.

## The ModLoaders for SADX and SA2PC
In case you've somehow made it here without knowing about the ModLoaders, you can follow the below links to get those as well. 
- [**Sonic Adventure DX**](https://sadxmodinstaller.unreliable.network/)
  - The above installer will work on most copies of the game. For your convenience, if you have the Steam version of SADX, this will "convert" that version to the 2004 port which the ModLoader was built for. If you have the 2004 version, this will simply install the ModLoader for you. It also comes with a few mods already packaged in.
- [**Sonic Adventure 2**](https://mm.reimuhakurei.net/sa2mods/SA2ModLoader.7z)
  - Simply drag and drop the contents of this archive into your SA2 install. This one was built for the Steam version of SA2, so no worries of needing to convert it to something else.

<!--All image reference go below this line.-->
[prefs]:images/preferences.png "SA Tools Addon Preferences"