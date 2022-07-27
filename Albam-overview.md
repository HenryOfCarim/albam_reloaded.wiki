The addon adds a UI panel in the 3D view and custom attribute panels for `Object Data Properties`, `Material Properties`, and `Texture properties`

## Albam UI panel

![UI_Albam_panel](https://user-images.githubusercontent.com/18252816/179404333-c95645a7-69dc-44eb-a2cb-013cfb5eecb7.png)

### Import .arc button

Albam works directly with .arc archives and imports all meshes from them, by pressing this button a file selection window will open and you should select .arc from

` Resident Evil 5\nativePC_MT\Image\Archive` or your mod folder

![image](https://user-images.githubusercontent.com/18252816/179404769-4eefa7b1-3796-46f0-9ba4-cd9a6c9a1957.png)

After selecting and pressing the `Import Item` button few seconds will pass and your archive will be imported

### Select .arc for export

This is a list where will be the names of all imported .arc that you can export so before you import any archive it will stay blank. Also, the export button will stay disabled until you select a .arc from the list.

### Export selected .arc button

After you select a .arc from the list you can export your mod by pressing this button, it opens a file export dialog, please set a full archive name with the .arc extension. By pressing `Export Item` your mod will be saved, it takes a few seconds.

![image](https://user-images.githubusercontent.com/18252816/179418030-119e9ca4-6106-4408-9ee2-8faa5d3e9b78.png)

#### Export only visible in the viewport meshes option

Albam by default saves all(parented) meshes from the scene to a .arc archive but this can be very inconvenient, so if you don't want to include certain ones just enable this option.

## Tools subpanel

Here are all tools to make a modding process easier

### Fix leaked textures
Unfortunately, MTFramework doesn't understand the concept of UV seams, edges on borders of the UV island must be split otherwise the textures will "leak" on those areas. The tool will do all the work for you with selected meshes

### Select invalid meshes
Resident Evil 5 has a limit of <32 bone influences per mesh and export will fail if even one of the exported meshes exceeds it, this button will select those meshes, it works only with visible in a viewport meshes.

### Remove empty vertex groups
Currently, mesh visibility calculation doesn't work with empty vertex groups that blender can create for example when you parent your mesh to an armature with automatic weights. This button removes them for all meshes in a scene.

## Albam MTFramework mesh option panel
Albam represents game data from imported meshes as a bunch of custom attributes, unfortunately, their purpose is largely unknown

![image](https://user-images.githubusercontent.com/18252816/179556070-b8797db3-3c91-4740-b8c4-87658f1be8b9.png)

### unk_render_group_index
Responsible for scripted mesh visibility, meshes with a specific index may be hidden or unhide during specific situations(cut-scenes, finishing moves, etc)

## Albam Material panel
Albam imports game data from materials as a bunch of custom attributes, unfortunately, their purpose is largely unknown.
![image](https://user-images.githubusercontent.com/18252816/179557761-b1fad286-5724-4bb0-a079-3f7785aebcac.png)
### alpha transparency
To enable alpha channel transparency for a material, set `unk_01_no_alpha` to 0, and `unk_01_alpha_transparency` to 1
### unk_detail_factor
This value is responsible for a detail map multiplier for a material with the detail map

## Albam Texture panel
Albam imports game data from textures as a bunch of custom attributes

![image](https://user-images.githubusercontent.com/18252816/179558085-828b5551-1cd7-4d43-a239-0a01e103d1a2.png)

`unk_f_red`, `unk_f_blue`, `unk_f_blue` values are responsible for brightness\ color correction for a diffuse texture. The higher the value is, the brighter the texture. If values are different in channels it starts to work as a color correction.
