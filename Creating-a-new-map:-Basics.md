# Basic concepts in mapping for CV
Before you make a map its important to understand a few things about how a map is structured in Churn Vector.
To start with lets use the example scene as it already has the basic elements of a working map included in it.

### Need stations

"Need station" is a script component that we use to denote anything that can be interacted with by either the player or an NPC.
A simple example of this being used is the "Button Station" prefab in the example map.

Needs stations have a bunch of settings we can use but for this basic guide lets just focus on two things.
Firstly the "Escape" checkbox will allow the player to leave the map by interacting with this.
Secondly by setting Valid Groups, this will allow NPC's in those groups to use this station (but not escape, there is no escape for NPCs.....)

For more advanced use please see the [Need Stations page](https://github.com/naelstrof/ChurnVectorSDK/wiki/Needs-stations-(script))

### Character loaders
There should be two of these in the example scene, both prefabs have a Character Loader script attached to them which contain the config for what kind of character we want to appear at this loader when the scene is loaded.

![Loader](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/3ffcefdd-cc86-42cc-b066-82ce23ae1754)

Check them both to see the differences between a player loader and an NPC loader (You should be able to leave the player loader as is for your map)

The important part of these loaders are the StartingAction when the loader is spawning an NPC (these dictate behaviour) and the override groups.

The "OverrideGroups" list is used to tell a character what group they belong to and thus, what things they can interact with.

The "Override Use By Groups" is a group list that will make this NPC a valid target for a predator NPC to consume who is in a group listed here.

### Sky and Fog Volume
The example scene includes one of these, its settings should be ok by default but this is what controls the HDRP fog we use.

###  Lighting
Churn vector uses baked indirect lighting. By default the example scene may not correctly set up the lighting data so by opening the lighting panel (Window > Panels > Lighting) you can create a new Lighting Settings Asset to describe the lighting of your scene.

The following image shows the settings we use for the office map:

![LightingSettings](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/32acf9bd-6ab4-4f0e-b14b-04574255a687)

With this in place you can use Tools > Churn Vector > Update Lighting to bake a new lightmap for your scene. If you find this is taking too long consider lowering some of these values such as the lightmap resolution or samples.
Baking high quality lighting can take a long time so its best to ensure everything is working with basic settings before increasing them to the above image.

Lighting in itself is a large topic, to get your map looking like the base CV maps please see this extended page [HERE](https://github.com/naelstrof/ChurnVectorSDK/wiki/Lighting-and-Fog)

# Localisation

How to do locals here

# Uploading your mod map

The mod profile, mod category (using the default one can cause clashes in order) and level definition details here
