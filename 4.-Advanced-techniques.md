## Hair layering
If you tried to add your own hair meshes there is a high chance that they didn't look right. There are some pesky issues with transparency and some hair cards(meshes) might have an awful black outline.

![image](https://user-images.githubusercontent.com/18252816/224217314-684e9213-4feb-4183-bba9-87fbefd1cd6a.png)

 Rendering alpha transparency is a tricky thing and to do it right the game engine needs to know the ordering of those semi-transparent cards. Transparency for currently invisible cards because of overlapping should be ignored but when the ordering is wrong you see the black outlines because the ordering says this card is located behind all other cards.

So, how to fix this sorting issue in Blender? The concept of layers in a bulb will help us. To work as intended, a hair mesh should be separated into parts (layers) and they must be separated in such a way that each subsequent layer overlaps the previous one, but the cards of a particular layer do not overlap each other. This might sound not so clear because hair mesh is usually very complex with many overlapping cards so in this case, the only way of tries and errors might help.
![onion_layers](https://user-images.githubusercontent.com/18252816/224226949-5e9de8c4-fb56-4551-9707-da0dcc009cc3.png)

Let's look at a simplified case, the hair mesh was separated into three layers

![order](https://user-images.githubusercontent.com/18252816/224221008-790ea310-2b99-432a-be6e-43e0d6a500d5.png)
