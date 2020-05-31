


# How to Import Models
Here's a guide on how to use this Addon with the files from the Sonic Adventure titles!

Before we get started, you'll need to dump out the game assets by creating a Mod Project using the [SA Tools](https://github.com/sonicretro/sa_tools/). You can download the latest build [here](https://mm.reimuhakurei.net/SA%20Tools.7z)

## SA Tools Project Setup Quickguide
Just open up the Project Manager tool in the SA Tools download. If you're a first time user, it will prompt you to setup paths to your game installs. Once you have set up the paths, all you will need to do then is setup a **New Project**. Select the game you want to rip the assets from, give you're project a name (something like "Rips" will do), and press the create. It'll extract all of the assets to a Projects folder. 

You can read more on this, and learn more on where specific files and assets will be, on the [Asset Info page](Asset-Info). 

If all has gone well so far, you should now be able to locate the new project folder in the **Project folder** created in the **directory of the game**. These projects contain all of the data from the game that have been "mapped" at this current time. 

If you need something more indepth, [here is a link to the SA Tools Project Setup Guide](https://github.com/sonicretro/sa_tools/wiki/Starting-a-new-Mod-Project).

Additionally, if you're looking for extracting files from Sonic Adventure/Sonic Adventure 2 on Dreamcast, please refer to [this guide](https://github.com/sonicretro/sa_tools/wiki/Data-Ripping).

## Importing a Model or Stage
The process to import a model or a stage is really straight forward. All it takes is making sure the addon is installed ([see here for installation guide](Installation-and-Setup)), and then importing through Blender.

Simply navigate to one of the following options:
  - To import **Model** files: "**File -> Import -> Sonic Adv. Model (.*mdl)**"
  - To import **Level** files: "**File -> Import -> Sonic Adv. Level (.*lvl)**"

Below is a screenshot of the File Dialogue box.\
![Blender File Menu](https://i.gyazo.com/03af029df0751a11bbfd00bd5a55de34.png)\
Once your asset is imported, you should be able to start taking a look around it in the main scene in Blender. Please note, some levels may take a second to import as they may have a lot of data to be processed. You may also need to increase your view distance if you would like to see the level without it clipping.

**Example Character Import**\
![SADX Sonic in Blender](https://i.gyazo.com/1ac4d633044c77e2af58fab2197ec0aa.png)\
**Example Level Import**\
![City Escape from SA2PC](https://i.gyazo.com/a9bfc3e321cf376d3dbab7ca1fa939bd.png)
Level imports also come with two types of sub Collections when imported. A Visual and a Collision collection.\
![Collection imports](https://i.gyazo.com/bc3a377ba7811c2ece0a92962c5f8ab3.png) \
The **Visual** contains all level models that are rendered when the level is played. The **Collision** contains level models are have their attributes set to solid, but are invisible. In SA1/DX, your main level will be mostly comprised of Visual objects as it used used the level models for both visual and collidable surfaces.

## Loading Textures
Now that you have your model or stage imported, you probably want the model to have its textures. Thankfully this addon also supports auto-assigning textures.

First, you will need to export your textures to a Texture Pack. This can be done using Texture Editor in the SA Tools. In the Texture Editor tool, simply load the texture file you need to use, and use the **File>Export All** option to export an index.txt file. You can [follow this guide for more indepth information](https://github.com/sonicretro/sa_tools/wiki/Exporting-Assets#textures)

Once your textures are saved to a folder with index.txt, it should look a little something like this:\
![Texture Pack Example](https://i.gyazo.com/9d1e4c08450bd2ea0874487f35868226.png)\
In Blender, navigate to the Scene Properties Tab ![Blender Scene Properties Icon](https://i.gyazo.com/e33e3a4051b02f00fdeec41451b06692.png) and scroll down to the SA File Info panel:\
![SA File Info Panel](https://i.gyazo.com/0357fa8ff396fa3d5b9c528d687f21a7.png)

Expand the Texture List properties, and click on the Texture List Specials button ![Texture Specials button](https://i.gyazo.com/e029c3346f21de3a8936630a67e95973.png). Then select the Import SA Tex File option:\
![Highlighted: Import SA tex file](https://i.gyazo.com/85e48eab77ed61cfd69e620fae6f1030.png)

The addon, as of this writing, only supports importing Texture Packs.

Navigate to your exported Texture Pack folder and open the index.txt file. This will automatically import the textures into the scene. Now all you have to do is go to the Active Tools & Workspace Settings Tab ![Active Tools & Workspace tab](https://i.gyazo.com/f43a9cde398b870c8c6800c63e3c6030.png) and press the Update Materials button. \
![SA Tools Panel through Active Tools Panel](https://i.gyazo.com/045512c516e134519c7cbf1ef25bfe03.png)

An alternative way to do this same thing is to open the Tools Sidebar options (N key), go to the SA Tools, and press the Update Materials button in there.\
![SA Tools Panel through Tools Sidebar](https://i.gyazo.com/1b00d2f520aab9422bf81281c9992844.png)

Once you have updated the materials, your model or level import will be textured! Huzzah!
![Import with Textures](https://i.gyazo.com/2a630ec5730f3ea23862ea35e075078d.png)

## Importing Animations for Models
For model files, this tool also supports loaded in animation files that have been converted from ***.saanim** to ***.json**. 

***The following information is extremely important***\
To import an animation, you will need an object that is setup as an **armature**. Not all models will import with an armature. Thankfully though, this addon can convert non-armature objects to armatures easily. The following are examples of an armature and non-armature object. 

**Example of an Armature Object:**\
![SA2PC Sonic](https://i.gyazo.com/414e601edf03a2107694cc390c880473.png)\
**Example of a Non-Armature Object:**\
![SADX Sonic](https://i.gyazo.com/1ade3083468b66d6c58c945a205a606a.png)\
If you have imported a mesh with an armature, you can skip to [Animation Conversion](Ripping-Models#converting-saanim-to-json) or to [Animation Import](Ripping-Models#importing-animation-json-files). If you do not, please complete the next step before continuing.

## Converting Non-Armature to Armature
To convert a non-armature, simple select the ***root node*** of your object. It will be the very first object in the imported collection.\
![Selected root node in the Scene Collection](https://i.gyazo.com/9fd464ef903d1b7b9486564500ab9568.png)

Once selected, go to the Active Tool & Workspace tab ![Active Tools & Workspace tab](https://i.gyazo.com/f43a9cde398b870c8c6800c63e3c6030.png) and press the **Armature from Objects** button.\
![Armature from Objects button highlighted](https://i.gyazo.com/90d6b8338d6b5e28710000e8bfd1de9a.png)

A prompt with will open asking you for a Rotation mode and if you wish to merge the meshes. 
- Rotation Mode
	- Simply leaving this on the default (Quaternion) is fine.
- Merge Meshes
	- This option will merge the mesh data into a single mesh on conversion.

Once you have adjusted the options the way you want them, simply press **OK** and a new armature containing the mesh data will be created.

**Example output:**\
![SADX Sonic with Armature](https://i.gyazo.com/36d65ec3a5298484ecafb6d57666807d.png)

Woohoo! Now you're ready to properly import your animation data to the scene!

## Converting *.saanim to *.json
Once you got the armature, you need to make sure your animation files are in json before you can import them. 

The simple method is you can simply drag your *.saanim file into the AnimJSONConverter program *(**AnimJSONConverter.exe** in the root of the SA Tools)*. This will convert the file into a *.json for use with this addon.

The fastest way to completely convert all *.saanim files will be to run a **batch** program on the entire folder that has the *.saanim files you wish to convert in it.

The below batch script will convert all *.saanim files within a folder recursively. This means if you have other folders with animations, it will find those and convert them as well! Simply copy the below script, paste it into notepad, and press Save As. Be sure to set the filetype to all, and save as **[whateveryouwant].bat**
```
@ECHO OFF
FOR /R %%a in (*.saanim) do "[YOUR\PATH\TO]\AnimJSONConverter.exe" "%%a"
```
**Note: Make sure that the "[YOUR\PATH\TO]" does not mainintain the brackets, ie "C:\SA Tools\"**

Now all you have to do is put that batch file wherever you want to start converting files and run it.

**Example:** Say you want to convert all of the Sonic Adventure 2 character animations. Simply drop a copy of your saved batch script into **[YourProject]/resource/gd_PC/** and run the script. It'll locate all of the animations that have been ripped and convert them to json files for you.

## Importing Animation *.json Files
Now comes the final step, actually importing the animations. Simply select your root object (the Armature), and go to the Load Anim JSON File button in the Scene Properties tab ![Blender Scene Properties Icon](https://i.gyazo.com/e33e3a4051b02f00fdeec41451b06692.png).
\
![Armature selected](https://i.gyazo.com/17ecd071f5371df0e879926575ff90de.png)![Load JSON highlighted](https://i.gyazo.com/90efec3c261075fa4d49df16d51967c8.png)

You are able to select as many JSON files as you would like to import. Once you have selected the files you wish to import, press the Load Anim JSON File in the dialogue box and your animations will be assigned to this model & armature.

To view the animations, you can head over to the Animations Workspace in the top bar menu in Blender.\
![Animations Workspace](https://i.gyazo.com/709b24fa14bc976d8d34d954c61d3604.png)

Once here, change the Dope Sheet to the Actions Editor. Make sure the Armature for your object is still selected:\
![Dope Sheet > Action Editor](https://i.gyazo.com/dea455d017ff96476ea7237646c2f4ce.png)

In the Actions Editor window, there will be a large **New** button with a drop down next to it. Select the drop down, and then select your imported animation!\
![Actions in the Action Window](https://i.gyazo.com/8b2d2a46c2e25fc4af972234560f3482.png)

Walla! The model should now be in the correct pose for the start of the animation! Simply press play and the animation will begin.\
![Sonic DX Idle Animation](https://i.gyazo.com/a51f46ce0a8c7ee9195e37743b9e940c.gif)
