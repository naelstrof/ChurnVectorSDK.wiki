## Making your character penetrable

In order for this to work we need to add some new components to our characters prefab, specifically on the model itself.

### Firstly we need a Penetrable Basic Script

This script serves to effectively draw the line that any penetrating element will follow through the character. In the component you will see a list of transforms.

![image](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/20d559e7-180c-40a8-9090-b4baf77c521f)

These transforms can either be existing parts of your characters body or new "empty" objects placed in their armature in order to customise their placement.
In the case of Gruff, the initial entry point is an empty element placed under the hips as seen here

![image](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/a02fd8ff-1b0b-4310-b076-ac5176c0e714)

Its a good idea to try and match the example given above in terms of count, more complex characters might require more or less but overall you should aim to have the majority of their body covered in length by these just in case someone is using a modded player with larger assets.

The additional settings here are fairly self explanatory but as an example, this is the Gruff and Possum settings respectively:
![image](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/a18c7190-c52c-4f52-8d85-a4817292855b)
![image](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/63f4117a-fdb2-4acc-b242-a279a8c4f756)


### Secondly we need a Penetrable Procedural Script

This script serves to actually deform the model as something moves along the transforms you defined above. The script itself is very simple and you only need to link the penetrable basic to it and the rendered like so:

![image](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/733c64e4-e7f4-412e-941a-abf4b8330f62)

Once this is all done, click Bake All and choose the folder your character model is in.

### Lastly, modify the Character Animator Controller Script

If you want your character to inflate when finished you can use the Penetrable settings section of the controller script. Note that this requires the character to have a shape key (Blend shape) that makes them inflate. If they don't have one its time to go open blender and add it.

Assuming your character has a shape key, open the Inflation dropdown and assign BigBounce to the Bounce field.
Then open the Listeners and add a new litener of type "Inflatable Blend Shape overflow" and in the Blend Shape Name, give it the name of the characters shape key that inflates them.
Finally, open Skinned Mesh Renderers and drop your characters body in. If they have a clothed and unclothed mesh, use the unclothed one.

![image](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/dbd82c92-0b05-4ff3-bbb3-852822e086d1)

