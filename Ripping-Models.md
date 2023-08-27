<div style="text-align:center"><img src="images/logo/logo-import.png" /></div>

---

### This guide aims to give an in-depth walkthrough on how to import models and levels from the Sonic Adventure titles using this Blender Addon. This guide is strictly for importing files.

## SA Tools, Projects, and Files
Before we get started, you'll need to dump out the game assets by creating a Mod Project using the [SA Tools](https://github.com/X-Hax/sa_tools/). You can download the latest builds through the following links: 
 - [SA Tools x86](https://mm.reimuhakurei.net/SA%20Tools.7z)
 - [SA Tools x64](https://mm.reimuhakurei.net/SA%20Tools%20x64.7z)

Please follow the tutorial for the [SA Tools Hub](https://github.com/X-Hax/sa_tools/wiki/SA-Tools-Hub) for setting up projects. Once you have created a project, the below steps will cover importing models and levels from your project into Blender.

## Importing a Model or Stage
**In case you made it here without having the addon installed, please ([see here for installation guide](Installation-and-Setup)).**

There are two methods for importing assets into Blender. The first method is your standard **File -> Import**. 
  - To import **Model** files: "**File -> Import -> Sonic Adv. Model (.*mdl)**"
  - To import **Level** files: "**File -> Import -> Sonic Adv. Level (.*lvl)**"

![menu_file]\

The second method to import models is done directly in the Tools panel in the SA Tools tab within the Viewport. The **Import** ***MDL** and **Import** ***LVL** buttons do exactly what their names imply.\
![vp_tools]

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
In the Scene Information panel of the SA Tools tab, you'll find the Texture List Info box. This will show any loaded textures for use in your scene.\
![pan_texlist]

Expand the Texture List properties, and click on the Texture List Specials button ![icon_texspecials]. Then select the Import SA Tex File option:\
![pan_teximport]

The addon currently supports two methods of input, Texture Packs or a Texlist file. This guide strictly refers to using a Texture Pack. 

At the bottom of the Scene Panel in the SA Tools Tab, you'll find the update materials button. Simply click the button and your model will now be using the correct textures.\
![pan_updmats]

Once you have updated the materials, your model or level import will be textured! Huzzah!\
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

Once selected, go to the Tools panel within the SA Tools Viewport Panels and press the **Armature from objects** button.\
![pan_animtools]

A prompt with will open asking you for a Rotation mode and if you wish to merge the meshes. 
- Rotation Mode
	- Simply leaving this on the default (Quaternion) is fine.
- Merge Meshes
	- This option will merge the mesh data into a single mesh on conversion.

Once you have adjusted the options the way you want them, simply press **OK** and a new armature containing the mesh data will be created.

**Example output:**\
![ex_dxsonic_arm]

Woohoo! Now you're ready to properly import your animation data to the scene!

## Converting SA Animation files to JSON
Once you have the armature object, you need to make sure your animation files are in the .json format before you can import them. 

There are two methods to do this. 

### Method 1:
Within the SA Tools Hub, with an open Project, you can simply right click on .saanim files and use the Convert to JSON option. You can select multiple files at a time and convert them all at once.

### Method 2:
In the **bin** folder of your SA Tools install location, you will find a program called **AnimJSONConverter**. Simply double click the program and it'll open a file dialog for you to select any .saanim files you want to convert to .json.

## Importing Animation JSON Files
Now comes the final step, actually importing the animations. Simply select your root object (the Armature).\
![scn_obj_arm]

With the armature object selected, simply head to the Tools panel in the SA Tools tab, and use the **Import Anim** button.\
![pan_animtools]

You are able to select as many JSON files as you would like to import. Once you have selected the files you wish to import, press the Load Anim JSON File in the dialogue box and your animations will be assigned to this model & armature.

To view the animations, you can head over to the Animations Workspace in the top bar menu in Blender.\
![anm_workspace_animation]

Once here, change the Dope Sheet to the Actions Editor. Make sure the Armature for your object is still selected:\
![anm_dopesheet]

In the Actions Editor window, there will be a large **New** button with a drop down next to it. Select the drop down, and then select your imported animation!\
![anm_win_actionslist]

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

[anm_win_actionslist]:images/animation/blender-actions_window.png "The Action List Dropdown with an Action Highlighted"
[anm_workspace_animation]:images/animation/blender-animations_workspace.png "Animations Workspace Tab Highlighted"
[anm_dopesheet]:images/animation/blender-dope_sheet_to_action_editor.png "Menu in Dope Sheet with Actions Menu Highlighted"

[scn_obj]:images/scene/blender-object_scene_collection.png "Blender Scene with an Imported Object"
[scn_lvl]:images/scene/blender-level_scene_collection.png "Blender Scene with an Imported Level"
[scn_obj_arm]:images/scene/blender-object_arm.png "Blender Scene with a Object converted to use Armature"

[menu_file]:images/blender-file_menu_import.png "Blender's File Menu with Import Options Highlighted"

[vp_tools]:images/viewport/viewport_tools.png "SA Tools Viewport Tools Panel"
[pan_texlist]:images/panels/scene_texlist.png "SA Tools Viewport Scene Panel with Texlist Highlighted"
[pan_teximport]:images/panels/scene_texlistimport.png "SA Tools Viewport Scene Panel with Texlist Import Option Highlighted"
[pan_updmats]:images/panels/scene_updatemats.png "SA Tools Viewport Scene Panel Update Materials"
[pan_animtools]:images/panels/tools_animationtools.png "SA Tools Viewport Tools Panel with Animation Tools Highlighted"