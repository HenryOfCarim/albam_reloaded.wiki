Albam addon works directly with .arc archives, importing known game data formats to Blender, .mod file is a mesh format, some archives have a few of them inside

### Parenting meshes
<img align="right" src="https://user-images.githubusercontent.com/18252816/178117714-63d9d95d-8857-4360-969d-c4d1fb54fa6c.png">

Any mesh parented to .mod empty group will be exported, however just parented mesh without an armature modifier will work only for static meshes.
To do it right for skeletal meshes, you should select an armature, then add your mesh to the selection and press Ctrl+P and select Armature Deform with a suitable option, _With automatic weights_ for example

#### Mesh export limitation
* Mesh must be triangulated
* Mesh should have less than 32 bone influences
* Mesh should not have empty vertex groups(currently mesh visibility calculation fails on this)
* Mesh should have one material(one material slot)
* Edges on borders of UV islands should be split(without this textures will look leaked)