# This document is a work in progress and may not be correct nor finished!

This article contains information on how to add a cock to your imported character that is capable of voring targets like the player does.
Importing your own character is a pre-requisite to this and should be done first.

This guide assumes you already have a penis+balls model that is fully rigged, if this is not the case then you will want to start with some youtube guides on how to model and rig in blender.

Churn Vector uses 3 distinct shaders to work, if your character is a fully joined model (as in, the genitals is part of the same mesh as the body) or your characters genitals are one piece then you will need to duplicate the material they are assigned in blender so that while keeping the same texture and properties, the body, penis shaft and balls are independent materials.

## Prepping your tools

Before we can do any fun stuff the right tools are needed for this job.

* [Blender version 3.6 LTS](https://www.blender.org/download/releases/3-6/)
* [Vertex Color Master](https://github.com/andyp123/blender_vertex_color_master)

Check VCM's installation section to see how to get this working in blender and make sure you only use Blender 3.6, VCM does not support 4.0

## Preparing your characters cock for churn vector

In order to keep images SFW I will be providing images by using this plunger as a stand in for the real thing.

![Plunger1](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/bf30e9c0-525b-4ca1-9fb0-001250b0bf40)

To get our mighty tool working in Churn Vector the first thing we need to do is ensure the skeleton is correct.

Note the bone structure in this example, the shaft has a single bone for the entire thing which is then weight painted to the entire shaft. If you have a pre existing plunger that has multiple bones for the shaft you can easily convert to this by just entering blenders edit mode with the armature selected, clicking two bones and hitting Alt+M to merge two bones, do this for all of them until its just one bone and then reposition it to be correct.
Doing it this way should join all of the weights as well to leave you with one bone thats weighted to the entire shaft.

Alternatively just delete all of the extra bones and then go into weight paint mode and manually paint the whole shaft on that bone.

You will also notice that the spherical portion of our tool has only two bones, both of which are in a verticle chain. This is not necessary however what is, is that we need a bone which sits in the center for the inflator to know where the center is to inflate when full.


Now we give it some shape keys that represent a few states.
These shapes are just an example and are by no means static, the tip open shapes are defined in a list you control opn the character, as are the flacid states. You can use the existing characters in the SDK to see how their shapes are set up later, for now lets get a basic setup working.

To get a basic asset working, create the following shapes and alter the mesh to match the description:
1. TipOpen- A shape key that opens the tip a small amount
2. TipOpenMore - A shape key that opens the tip a large amount
3. Cum0 to Cum4 - Shapes that increase the size of a portion of the shaft, with each moving further along it until cum4 being the top open
4. Flacid - a shape where the penis is smaller and thinner
5. Flacid2 - a shape where the penis is sheathed or fully retracted

### Vertex colors

Now we need to give the tool some vertex colors that will be used by Churn Vector for the deformation during and after vore.
To start with make the following Vertex Groups - Deform.Red and BulgeDeform.Green

![VertexGroups](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/b46ae948-7c59-40a9-8c84-c5ac5a86fe5d)

Deform.Red represents what parts of the characters balls will be spherised when full and what of the shaft to control (just set the entire shaft red)
BulgeDeform.Green represents what parts of the shaft are deformed by the vore shader (as in, it expands as a character goes in)

> Fun fact, if you name your deform `BulgeDeform.R` blender will automatically assume you only want to weight paint the right side of your model

Now enter weight paint mode on your tool and give it some color as described above. Here is an example of what this might look like.

![bulgedeform](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/be686e39-1d1a-4192-bad3-b9a6e1901a37)

With these painted now we can enter Vertex Paint mode and use the plugin we installed eariler, Vertex Color Master.
You can find this in the right menu of lender by pressing N and finding the VCM tab.

Firstly paint the entire object full blue by clicking on the color section (which should be white by default), switching it to RGB and putting only blue at 100% and the rest at zero.
Now click Fill With Color.

Next look at the section in that same menu called "Data Transfer". 
In this section use SRC to select Deform.R and change the DST section to Attribute and the letter R. Click "Weights to DST"
Now do the same for the BulgeDeform but this time select G for the channel instead of R

If you did this correctly you should see something that looks roughly like this

![Plunger3](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/9520e565-c1f7-42b7-9188-8dd5872e56ba)

If not (or if you need to alter these later), good news, just hit Fill with color again and you will paint the entire object Blue again, ready to get those weights.

If you find that even with the weights similar to the above, that you are having issues, you can grab any of the models from the SDK and take the .fbx that contains their weener and open that in blender. The vertex colors should be viewable so you can get an idea of what a real one looks like.

## Getting your tool into Unity
TODO

Make sure to tick read/write in the import settings for your donk or the editor will freak out due to not being able to access vertices

## Making it all work
TODO

## FAQ

**My characters sheath is deformed or pulled away with the balls when they are full**

This happens if you painted around the sheath on the red channel of the vertex colors. While that seems like a good idea at first, because we use a shader for the balls to deform, anything on the balls that is painted red will also deform.
You can fix this by making sure only the balls and shaft are painted red.

**My characters penis starts errect and then goes soft instead of the other way around**

In the section where you defined the blend shapes to use for the "boner" you likely have the curve going from 0 to 1, change this to go from 1 to 0

**The penetrator jiggle deform component just shows a thin line instead of conforming to the shafts size**
Next to the mesh renderer selection there is a dropdown which lets you choose which part is the shaft, this can sometimes default to the orbs instead

**I get a NaN error citing the dick pivot**
I've seen this happen because a models flacid state at 0 had all of the vertices in the exact same place, try and change your curves so that you start at 0.95 instead of 1 to offset this