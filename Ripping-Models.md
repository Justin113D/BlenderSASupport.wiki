# How to Import Models
This guide aims to give an in-depth walkthrough on how to import models and levels from the Sonic Adventure titles using this Blender Addon. **This guide is strictly for importing files.**

## SA Tools, Projects, and Files
Before we get started, you'll need to dump out the game assets by creating a Mod Project using the [SA Tools](https://github.com/X-Hax/sa_tools/). You can download the latest build [here](https://mm.reimuhakurei.net/SA%20Tools.7z)

Please follow the tutorial for the [SA Tools Hub](https://github.com/X-Hax/sa_tools/wiki/SA-Tools-Hub) for setting up projects. Once you have created a project following this guide, you can follow the below steps to import models and levels all you wish. 

## Importing a Model or Stage
The process to import a model or a stage is really straight forward. All it takes is making sure the addon is installed ([see here for installation guide](Installation-and-Setup)), and then importing through Blender.

Simply navigate to one of the following options:
  - To import **Model** files: "**File -> Import -> Sonic Adv. Model (.*mdl)**"
  - To import **Level** files: "**File -> Import -> Sonic Adv. Level (.*lvl)**"

Below is a screenshot of the File Dialogue box.\
![menu_file]\
Once your asset is imported, you should be able to start taking a look around it in the main scene in Blender. Please note, some levels may take a second to import as they may have a lot of data to be processed. You may also need to increase your view distance if you would like to see the level without it clipping.

**Example Character Import**\
![ex_dxsonic]\
**Example Level Import**\
![ex_cityescape]
Level imports also come with two types of sub Collections when imported. A Visual and a Collision collection.\
![scn_lvl] \
The **Visual** contains all level models that are rendered when the level is played. The **Collision** contains level models are have their attributes set to solid, but are invisible. In SA1/DX, your main level will be mostly comprised of Visual objects as it used used the level models for both visual and collidable surfaces.

## Loading Textures
Now that you have your model or stage imported, you probably want the model to have its textures. Thankfully this addon also supports auto-assigning textures.

First, you will need to export your textures to a Texture Pack. This can be done using Texture Editor in the SA Tools. In the Texture Editor tool, simply load the texture file you need to use, and use the **File>Export All** option to export an index.txt file. You can [follow this guide for more indepth information](https://github.com/X-Hax/sa_tools/wiki/Exporting-Assets#textures)

Once your textures are saved to a folder with index.txt, it should look a little something like this:\
![ex_texpack]\
In Blender, navigate to the Scene Properties Tab ![icon_sceneproperties] and scroll down to the SA File Info panel:\
![pan_safileinfo]

Expand the Texture List properties, and click on the Texture List Specials button ![icon_texspecials]. Then select the Import SA Tex File option:\
![pan_safileinfo_tex]

The addon currently supports two methods of input, Texture Packs or a Texlist file. This guide strictly refers to using a Texture Pack. 

Navigate to your exported Texture Pack folder and open the index.txt file. This will automatically import the textures into the scene. Now all you have to do is go to the Active Tools & Workspace Settings Tab ![icon_activetool] and press the Update Materials button. \
![pan_satools]

An alternative way to do this same thing is to open the Tools Sidebar options (N key), go to the SA Tools, and press the Update Materials button in there.\
![pan_satools_workspace]

Once you have updated the materials, your model or level import will be textured! Huzzah!
![ex_dxsonic_tex]

## Importing Animations for Models
For model files, this tool also supports loaded in animation files that have been converted from ***.saanim** to ***.json**. 

***The following information is extremely important***\
To import an animation, you will need an object that is setup as an **armature**. Not all models will import with an armature. Thankfully though, this addon can convert non-armature objects to armatures easily. The following are examples of an armature and non-armature object. 

**Example of an Armature Object:**\
![ex_sa2sonic]\
**Example of a Non-Armature Object:**\
![ex_dxsonic]\
If you have imported a mesh with an armature, you can skip to [Animation Conversion](Ripping-Models#converting-saanim-to-json) or to [Animation Import](Ripping-Models#importing-animation-json-files). If you do not, please complete the next step before continuing.

## Converting Non-Armature to Armature
To convert a non-armature, simple select the ***root node*** of your object. It will be the very first object in the imported collection.\
![scn_obj]

Once selected, go to the Active Tool & Workspace tab ![icon_activetool] and press the **Armature from Objects** button.\
![pan_satools_arm]

A prompt with will open asking you for a Rotation mode and if you wish to merge the meshes. 
- Rotation Mode
	- Simply leaving this on the default (Quaternion) is fine.
- Merge Meshes
	- This option will merge the mesh data into a single mesh on conversion.

Once you have adjusted the options the way you want them, simply press **OK** and a new armature containing the mesh data will be created.

**Example output:**\
![ex_dxsonic_arm]

Woohoo! Now you're ready to properly import your animation data to the scene!

## Converting *.saanim to *.json
Once you have the armature object, you need to make sure your animation files are in the .json format before you can import them. 

There are two methods to do this. 

### Method 1:
Within the SA Tools Hub, with an open Project, you can simply right click on .saanim files and use the Convert to JSON option. You can select multiple files and 

### Method 2:
The other method is a bit more involved. You can simply drag your *.saanim file into the AnimJSONConverter program *(**AnimJSONConverter.exe** in the bin folder of the SA Tools)*. This will convert the file into a *.json for use with this addon.

This method can also be done via batch script.

The below batch script will convert all *.saanim files within a folder recursively. This means if you have subfolders with animations, it will find those and convert them as well! Simply copy the below script, paste it into notepad, and press Save As. Be sure to set the filetype to all, and save as **[whateveryouwant].bat**
```
@ECHO OFF
FOR /R %%a in (*.saanim) do "[YOUR\PATH\TO]\AnimJSONConverter.exe" "%%a"
```
**Note: Make sure that the "[YOUR\PATH\TO]" does not mainintain the brackets, ie "C:\SA Tools\"**

Now all you have to do is put that batch file wherever you want to start converting files and run it.

**Example:** Say you want to convert all of the Sonic Adventure 2 character animations. Simply drop a copy of your saved batch script into **[YourProject]/resource/gd_PC/** and run the script. It'll locate all of the animations that have been ripped and convert them to json files for you.

## Importing Animation *.json Files
Now comes the final step, actually importing the animations. Simply select your root object (the Armature), and go to the Load Anim JSON File button in the Scene Properties tab ![icon_sceneproperties].
\
![scn_obj_arm]
![pan_safileinfo_json]

You are able to select as many JSON files as you would like to import. Once you have selected the files you wish to import, press the Load Anim JSON File in the dialogue box and your animations will be assigned to this model & armature.

To view the animations, you can head over to the Animations Workspace in the top bar menu in Blender.\
![anm_workspace_animation]

Once here, change the Dope Sheet to the Actions Editor. Make sure the Armature for your object is still selected:\
![anm_dopesheet]

In the Actions Editor window, there will be a large **New** button with a drop down next to it. Select the drop down, and then select your imported animation!\
![anm_win_actionlist]

Walla! The model should now be in the correct pose for the start of the animation! Simply press play and the animation will begin.\
![ex_dxsonic_animated]


<!--All image reference go below this line.-->
[icon_activetool]:images/icons/blender-icon_activetool.png "Active Tool Icon"
[icon_sceneproperties]:images/icons/blender-icon_scene.png "Scene Properties Icon"
[icon_texspecials]:images/icons/blender-icon_texspecials.png "Texture Specials Icon"

[pan_safileinfo]:images/panels/blender-sa_panel.png "SA File Info Panel"
[pan_safileinfo_tex]:images/panels/blender-sa_panel_texfile.png "SA File Info Panel with Tex File Highlighted"
[pan_safileinfo_json]:images/panels/blender-sa_panel_json.png "SA File Info Panel with Load JSON File Highlighted"
[pan_satools]:images/panels/blender-activetool_sapanel.png "SA Tools Panel"
[pan_satools_workspace]:images/panels/blender-sidebar_sapanel.png "SA Tools Panel in Workspace Window"
[pan_satools_arm]:images/panels/blender-activetool_sapanel_armature.png "SA Tools Panel with Armature from objects Highlighted"

[ex_dxsonic]:images/examples/blender-sonic.png "SADX Sonic Imported to Blender"
[ex_dxsonic_tex]:images/examples/blender-sonic_tex.png "SADX Sonic Imported to Blender with Textures"
[ex_dxsonic_arm]:images/examples/blender-sonic_arm.png "SADX Sonic with hierarchy converted to an Armature"
[ex_sa2sonic]:images/examples/blender-sa2_sonic.png "SA2 PC Sonic Imported to Blender"
[ex_cityescape]:images/examples/blender-city_escape.png "City Escape Imported to Blender"
[ex_texpack]:images/examples/explorer-texpack.png "Example of a Texture Pack"
[ex_dxsonic_animated]:images/examples/blender-animated_sonic.gif "SADX Sonic with an Imported Animation"

[anm_win_actionslist]:images/animation/blender-action_window.png "The Action List Dropdown with an Action Highlighted"
[anm_workspace_animation]:images/animation/blender-animations_workspace.png "Animations Workspace Tab Highlighted"
[anm_dopesheet]:images/animation/blender-dope_sheet_to_action_editor.png "Menu in Dope Sheet with Actions Menu Highlighted"

[scn_obj]:images/scene/blender-object_scene_collection.png "Blender Scene with an Imported Object"
[scn_lvl]:images/scene/blender-level_scene_collection.png "Blender Scene with an Imported Level"
[scn_obj_arm]:images/scene/blender-object_arm.png "Blender Scene with a Object converted to use Armature"

[menu_file]:images/blender-file_menu_import.png "Blender's File Menu with Import Options Highlighted"