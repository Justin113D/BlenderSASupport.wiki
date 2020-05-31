


# Game Asset Information
This page is a quick guide you can reference for file information and where to locate files in SADX/SA2 Project setups.

If you're looking for a guide on importing assets or setting up an Adventure Mod Project, go [here](Ripping-Models).

## Model, Stage, Textures, and Animation File Info
**Models are stored in** ***mdl** **files.**
- ***.sa1mdl** - Ninja Basic Format Models. 
	- Mostly used in SA1 & SADX.
- ***.sa2mdl** - Ninja Chunk Format. 
	- Mostly used in SA2 & SA2B, features vertex weights.
	- SADX uses this for Chao and Cream.
- ***.sa2bmdl** - Ginja Chunk Format. 
	- Only seen in SA2B.

***

**Stages are stored in** ***lvl** **files.**
- ***.sa1lvl**
	- Used in SA1 & SADX.
- ***.sa2lvl**
	- Used in SA2.
	- Stores collision in Ninja Basic format, separated by collections on import.
- ***.sa2blvl**
	- Used in SA2B/PC.
	- Stores collision in Ninja Basic format, separated by collections on import.
	- Can display **real-time shadows**

*** 

**Textures are stored in a variety of archive types**
- ***.PVM**
	- Used in SA1, SADX, and SA2. In SA1 and SA2, they will be compressed in PRS files. *(eg. SONIC.PVM)*
- ***.GVM**
	- Used in SA2B/PC. These are compressed in PRS files. *(eg. sonic-tex.prs)*
- ***.PAK**
	- Used only in SA2PC. These store textures in DDS format. *(eg. adx-logo.pak)*

***

**Animations are stored in** ***.saanim** **files**
- This format is shared between both games. 

## Asset Locations
So you have your project and some general knowledge of how the formats work. Now you wanna get to importing these assets for your own purposes. In general, looking inside of the **Projects/[Project Name]** Directory will get you to what you need. Below should help you narrow down where to find specific items. All folder locations are relative to your root project folder.
### Sonic Adventure
- **Character Models**
	- Found inside of **CHRMODELS/**
	- All main playable characters are stored in the ***_OBJECTS** folders.
	- All Character animations will be located inside of their respective ***_ACTIONS** folder.
- **Misc Objects and Level Objects**
	- These will be located inside of the **Objects/** folder.
		- Misc and Common Objects will be in their respective folders.
	- Most Level Objects will be located inside **Objects/Levels/[Stage Name]**
	- Most animations stored in an **Anims/** or **Animations/** within the same folder as the file.
- **Action Stages**
	- Found inside of **Levels/**
	- All stages use their common names making them easy to look for.
	- Chaos 0's stage can be found in **BOSSCHAOS0MODELS/___LANDTABLEBOSSCHAOS0/**
- **Adventure Fields**
	- These are a little more spread out, below is a guide to finding them.
		- Station Square Fields: **ADV00MODELS/___LANDTABLESS/**
		- Egg Carrier Interior Fields: **ADV01CMODELS/___LANDTABLEEC/**
		- Egg Carrier Exterior Fields: **ADV01MODELS/___LANDTABLEEC/**
		- Mystic Ruins Fields: **ADV02MODELS/___LANDTABLEMR/**
		- The Past Fields: **ADV03MODELS/___LANDTABLEPAST/**
- **Chao**
	- Chao models and parts will be located in: **Chao/** 
		- All models found in their respective folders.
	- Chao Gardens & Chao Race will be found in: **Levels/**
		- Mystic Ruin's Garden is an exception, it can be found in: 
			-  **CHAOSTGGARDEN02MR_DAYTIME/** *Daytime Variant*
			- **CHAOSTGGARDEN02MR_EVENING/** *Evening/Sunset Variant*
			- **CHAOSTGGARDEN02MR_NIGHT/** *Nighttime Variant*

- **Textures**
	- These will be found in your ***game installation*** within the **system/** folder.

**The below links are to more comprehensive lists for assets.**
- [Character Models List (Incomplete)](http://info.sonicretro.org/SCHG:Sonic_Adventure_DX:_PC/CHRMODELS.DLL)
- [Texture Archive List](http://info.sonicretro.org/SCHG:Sonic_Adventure/Textures)
***
### Sonic Adventure 2
- **Character Models**
	- All character models will be found in: **resource/gd_PC/**
		- Their animations will be stored in the **[character]mtn** folders.
- **Misc Objects and Level Objects**
	- Enemy models will be found in **Objects/Enemies**
	- Stage objects can be located within the Objects folder of their respective Levels, eg. **Levels/Objects**
- **Stages**
	- All levels will be located in their respective folder inside **Levels/**
- **Chao**
	- Main Chao models will be found in **Data_DLL/AL_RootObject/**
	- Chao Objects & Items are under common names in: **Data_DLL/**	
	- Chao Animations are in **Data_DLL/al_motion_table/**

**The below links are to more comprehensive lists for assets.**
- [Character Models List](http://info.sonicretro.org/SCHG:Sonic_Adventure_2/Model_Files)
- [Texture Archive List](http://info.sonicretro.org/SCHG:Sonic_Adventure_2/Textures)