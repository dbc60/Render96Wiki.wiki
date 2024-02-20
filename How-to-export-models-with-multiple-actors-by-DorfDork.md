Tools Needed:

* Super Mario 64 Rom (Expanded)
* SM64 Decomp
* [Blender 2.8 or higher](https://www.blender.org/download/releases/2-82/)
* [Fast64 Blender Plugin](https://bitbucket.org/kurethedead/fast64/src/master/)
* [Notepad++](https://notepad-plus-plus.org/downloads/)

### THIS TUTORIAL WORKS FOR BOTH DIFFERENT MODELS AND/OR DIFFERENT TEXTURES.

### For this example we are doing a texture swap Super Show 64 Bob-ombs

- [Section 1: SETTING UP YOUR MODEL TO BE EXPORTED](#Section-1)
- [Section 2: EDITING THE MODEL.INC.C FILE](#Section-2)
- [Section 3: EDITING THE GEO_HEADER.H FILE](#Section-3)
- [Section 4: EDITING THE GEO.INC.C FILE](#Section-4)

Section 1
---
# SETTING UP YOUR MODEL TO BE EXPORTED

# Have a model already textured and ready to be ported to the game

![](https://i.imgur.com/Mo135ZB.png)

# MAKE SURE YOUR TEXTURES HAVE VERY CLEAR AND EASY TO READ NAMES. At least something you can remember which part has which texture.

![](https://i.imgur.com/lX9mAm3.png)

We are going to be replacing the bob_metal_base texture for the bob-omb buddy actor.

After everything is done export your model.

Section 2
---

### EDITING THE MODEL.INC.C FILE

Go to the Actors folder that corresponds to the model you exported (In this case it would be bobomb).

Open the model.inc.c file with notepad++

![](https://i.imgur.com/0NNz3ub.png)

At the very top you will see the list of textures the model uses. Since the exported model didn't have the texture for the buddy actor, we have to add it in manually.

![](https://i.imgur.com/55Mi5rX.png)

The texture should be placed in the same folder you're in.

![](https://i.imgur.com/FJFzqTr.png)

Scroll down until you see the Gfx code blocks that renders textures.
Clone a texture's Gfx code block and update it with the texture you implemented before.

![](https://i.imgur.com/ns8U2IQ.png)

Scroll down to the very bottom. Again close and edit the code blocks that show the material that you will be replacing for the secondary actor.
Make sure to remember these code block names as we need them for the next section.

Section 3

EDITING THE GEO_HEADER.H FILE

![](https://i.imgur.com/ukLz6me.png)

You want to insert the names of the code blocks into the file with "extern" in the front.
This is so the geo.inc.c file is able to use the texture you implemented. 

Section 4

EDITING THE GEO.INC.C FILE

![](https://i.imgur.com/r0VAdpP.png)

You can see that inside this file it has all the calls that set the model up to be used in game.

![](https://i.imgur.com/h4cgVlm.png)

We want to clone the code block in this file and repurpose it like how the picture entails.
You can see that we used the code blocks that were referenced in the geo_header.h file to update the textures used by the bob-omb buddy.

If everything goes well compile your game and check the model out!
![](https://i.imgur.com/Qj0jCCS.png)