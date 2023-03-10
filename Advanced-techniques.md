# Hair layering
If you tried to add your own hair meshes there is a high chance that they didn't look right. There are some pesky issues with transparency and some hair cards(meshes) might have an awful black outline.

![image](https://user-images.githubusercontent.com/18252816/224217314-684e9213-4feb-4183-bba9-87fbefd1cd6a.png)

 Rendering alpha transparency is a tricky thing and to do it right the game engine needs to know the ordering of those semi-transparent cards. Transparency for currently invisible cards because of overlapping should be ignored but when the ordering is wrong you see the black outlines because the ordering says this card is located behind all other cards.

So, how to fix this sorting issue in Blender? The concept of layers in a bulb will help us.