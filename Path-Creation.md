<div style="text-align:center"><img src="images/logo/logo-path.png" /></div>

---

The addon is capable of exporting paths for use in both Adventure titles. Below is a general guide on how to generate a path and then export that path.

## General Path Information
Paths for both games are made up of points and rotations. Unfortunately vertices/spline points do not have rotation as they're simply a point in space. Due to this, we have to create a mesh that can be turned into a path. Using information from the game, paths are generated in Blender through the use of vertex normals. 

## Making the Mesh
Using beizer curves, you can create a mesh by using the extrude option in the Geometry panel of the Curve tab on the right side of Blender. Below is an example of a mesh generated using this method. This is just one example of how to build a mesh that can be turned into a path.\
![pth_crt]\
You can convert these into meshes using the `Convert to Mesh` options in Blender. If you have the Right Click set as a context menu, you can select the `Convert To > Mesh` in the context menu. Otherwise, you can locate the `Convert to Mesh` using the search function.

**Please note:** While the rest of the guide is written with this style of mesh in mind, any type of geometry can be used to generate a path. 

## Setting up the Mesh
Once you have your mesh created, make sure there's a set of vertices running along the middle of the mesh. This example image shows what this would generally look like.\
![pth_msh]\
**Blender Tip:** Loop cuts can be created using the keyboard shortcut `Ctrl+R` while in Edit mode. This makes cutting a path into geometry very simple.

The next step is to add this set of vertices to a vertex group. With the vertices selected, go to the panel shown to the right of the below image, and press the Add button next to the box in the Vertex Groups section. This will create a generic Group. Press Assign to assign your selected vertices to this vertex group.\
![pth_vgroup]\
**Please note:** You can only have a single vertex group on the path for export. For efficiency, a method of getting the group vertices that only works when there is a single vertex group is was used. 

## Generating the Path
After your mesh is prepared, you can move over to the SA Tools toolbar and go to the `Curve Info` panel. If you don't see this panel in the list, make sure you have the Level Tools enabled. This toggle can be found in the `Scene Information` panel as shown below.\
![lvltools]

In the `Curve Info` panel, you should see the below options.\
![pth_gen]\
With your prepared mesh selected, press the `Generate Path` button. This will open the menu seen below.\
![pth_goptions]\
Each option is explained below:
- Reverse Order
  - This option will flip the order that the path is generated. This can be useful aas it allows you to set which direction the path follows.
- Delete Geometry
  - This will delete the source geometry upon path creation.
- Create Unique Collection
  - This is for organization purposes. Leaving this enabled will create a unique collection for the generated path. Disabling this option will send the generated path to a general collection.

Upon pressing OK, you should have a generated path now in the scene. It will look like this.\
![pth_genpath]

## Exporting the Path
Once you're ready to export your path, simply select the path in Blender and head back to the `Curve Info` panel.\
![pth_expbtn]\
With a path selected, the `Export Path Button` will be enabled. Additional information on the path will also be displayed. Pressing the button will bring up a File Save dialog with a drop down on the right. \
![pth_export]\
This drop down will allow you to select a preset code address to use in your export. The existing options are for loops in both SA1 and SA2. SA2 also includes grind rails and hand rails that are seen in Crazy Gaget. This list may differ from what is currently selectable as more options may be added in the future.

## Helpful Tips
Below is a list of general tips that should help simplify the process for path creation.

1. Always check the vertex order before you proceed to generating the path data. 
    - At this current time, the addon relies on the order of the vertices to generate a path that flows between points. 
    - You can enable vertex index viewing by first enabling `Developer Extras` in the `Interface` section of the Blender Preferences window. The toggle to view indices will be found in the `Overlays` menu within the viewport under `Indices`. 
2. Always check the normals orientation of your vertices before generating a path. 
    - The normals are how the rotations are generated. Making sure the normals are oriented  Normals can also be enabled in the `Overlays` panel at the `Normals` section. The first box is the one to view vertex normals.

<!--All image reference go below this line.-->
[pth_crt]:images/paths/paths_creation.png "Beizer Curves Mesh in Blender"
[pth_msh]:images/paths/paths_mesh.png "Mesh in Blender with Vertices selected"
[pth_vgroup]:images/paths/paths_vertgroup.png "Vertex Group Menu in Blender"
[pth_gen]:images/paths/paths_generate.png "Generate Path Button in Blender"
[pth_goptions]:images/paths/paths_gen2.png "Path Generation Options"
[pth_genpath]:images/paths/paths_genpath.png "Generated Path in Blender"
[pth_expbtn]:images/paths/paths_expbtn.png "Curve Info with Path selected"
[pth_export]:images/paths/paths_export.png "Code Export options for Paths"
[lvltools]:images/viewport/viewport_sceneinfo_leveltools.png "Level Tools Toggle"