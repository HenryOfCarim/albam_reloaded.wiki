Albam addon works directly with .arc archives, importing known game data formats to Blender, .mod file is a mesh format, some archives have a few of them inside

## Parenting meshes
<img align="right" src="https://user-images.githubusercontent.com/18252816/178117714-63d9d95d-8857-4360-969d-c4d1fb54fa6c.png">

Any mesh parented to .mod empty group will be exported, however just parented mesh without an armature modifier will work only for static meshes.
To do it right for skeletal meshes, you should select an armature, then add your mesh to the selection and press Ctrl+P and select Armature Deform with a suitable option, _With automatic weights_ for example

>**Note**: this option just does two operations at a time: parenting to an object and applying the armature modifier

### Mesh export limitation
* Mesh must be with applied transforms(zero location, zero rotation, 1.0 scale)
* Mesh must be triangulated(Resident Evil 5 has a limit ~99k triangles per .mod)
* Mesh should have less than 32 bone influences
* Mesh should not have empty vertex groups(currently mesh visibility calculation fails on this)
* Mesh should have one material(one material slot)
* Edges on borders of UV islands should be split(without this textures will look leaked)

### Double heads in cut-scenes
<img align="right" src="https://user-images.githubusercontent.com/18252816/179399458-1d480de0-b2c0-4eb8-8403-3f0286c34e7d.png">


There are some meshes with scripted visibility such as heads(that are replaced during cutscenes), Rebecca and Barry's weapons for finish moves, etc. They all have a custom render group index, by default it = 0. To make your mesh repeat the behavior of these meshes, just set the same number in
Blender 
>Object Data properties>
>>[Albam]MTFramework mesh options>
>>>unk_render_group_index

 as an original mesh with custom groups have.

Also currently if you import a cut-scene head and don't set `unk_render_group_index` to 0 for each mesh, it will look horrific after export.

## Dealing with materials

The current implementation of materials is far from great because Blender PBR materials don't work well with traditional shader technic also many material parameters are still unknown. In nutshell, you can duplicate, remove or rename materials, and also create new ones if you replicate the node scheme(it's used for detecting a texture type before export) but you can't change it. Some material parameters such as alpha transparency are solved, some are not and you should copy or edit the material with specific options like material with a detail\pattern map. Also, you're free in your possibility to change textures in material sockets.

## Dealing with textures

<img align="right" src="https://user-images.githubusercontent.com/18252816/179868041-675f88e9-0bbe-48f6-8242-70b0b9cef14d.png" width="30%">

Textures are the most confusing part for the novice from my experience because Blender "textures" that you see on the textures tab actually are containers. Those containers include a texture name and path to an image on your PC. Blender materials don't work with containers, they just get a texture name and path from a container for an image texture node and forget about it. So technically this container leaves unused but Blender hates unused resources and removes them after saving a file to .blend. So if you add new textures to your mod 
> **Always set the Fake User option for your texture container**
![texture_panel](https://user-images.githubusercontent.com/18252816/180281728-1a929f04-5e5d-4991-b630-dd3d717704e2.png)


1. The name of the texture container is not important, it's not used outside Blender

2. Texture name with .dds extension will be used in Blender texture list and in a .arc archive, `pl1400 ` prefix is a .mod name, used to avoid name conflicts with other textures

3. Path to the .dds texture, should be valid. Be careful with .mod prefixes here, Blender understands numbers such as 1400 as UDIM tiling

### About MTFramework textures
The engine works with .tex - the custom texture format that consists of DDS texture data and a custom header with engine-related information. Albam converts it to DDS files and custom data that you can see on the Albam texture panel.
When you replace or add new textures you should remember a few things:
* your textures should be saved in DDS format with enabled mipmaps(excluding only interface elements)
* use BC3(DXT5) DDS compression for diffuse maps with alpha channel transparency and for normal maps, BC1(DXT1) for the rest
* normal maps use a compression trick when the red channel is copied to an alpha channel and the red channel fills with a white color
![normal_maps](https://user-images.githubusercontent.com/18252816/180372164-aae28f31-abae-4dfc-9850-83a1e5adc174.png)
>**Note**: By default, the game uses DirectX-based normal maps however there is an option in material properties that allow inverting a green channel. Make sure the value of unk_normalmap_green_channel is equal to 1.0 not -1.0

![image](https://user-images.githubusercontent.com/18252816/206141082-e426553f-1247-44b9-9424-7e3e124d510e.png)

