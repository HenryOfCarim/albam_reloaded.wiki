The addon adds a UI panel in the 3D view and custom attribute panels for _Object Data Properties_, _Material Properties,_, and _Texture properties_

## Albam UI panel

![UI_Albam_panel](https://user-images.githubusercontent.com/18252816/179404333-c95645a7-69dc-44eb-a2cb-013cfb5eecb7.png)

### Import .arc button

Albam works directly with .arc archives and imports all meshes from them, by pressing this button a file selection window will open and you should select .arc from _Resident Evil 5\nativePC_MT\Image\Archive_ or your mod folder

![image](https://user-images.githubusercontent.com/18252816/179404769-4eefa7b1-3796-46f0-9ba4-cd9a6c9a1957.png)

After selecting and pressing the _Import Item_ button few seconds will pass and your archive will be imported

### Select .arc for export

This is a list where will be the names of all imported .arc that you can export so before you import any archive it will stay blank. Also, the export button will stay disabled until you select a .arc from the list.

### Export selected .arc button

After you select a .arc from the list you can export your mod by pressing this button, it opens a file export dialog, please set a full archive name with the .arc extension. By pressing _Export Item_ your mod will be saved, it takes a few seconds.

![image](https://user-images.githubusercontent.com/18252816/179418030-119e9ca4-6106-4408-9ee2-8faa5d3e9b78.png)

#### Export only visible in the viewport meshes option

Albam by default saves all(parented) meshes from the scene to a .arc archive but this can be very inconvenient, so if you don't want to include certain ones just enable this option.

## Tools subpanel

Here are all tools to make a modding process easier

### Fix leaked textures
Unfortunately, MTFramework doesn't understand the concept of UV seams, edges on borders of the UV island must be split otherwise the textures will "leak" on those areas. The tool will do all the work for you with selected meshes

### Select invalid meshes
Resident Evil 5 has a limit of <32 bone influences per mesh and export will fail 
### Remove empty vertex groups

## Albam Mesh panel
## Albam Material panel
## Albam Texture panel