# Basic concepts in mapping for CV
Before you make a map its important to understand a few things about how a map is structured in Churn Vector.
To start with lets use the example scene as it already has the basic elements of a working map included in it.

> Note that there is a lot more you can do with maps including objectives, cutscenes and even custom animations on sex/needs stations. See the wiki home page to see a list of possible topics we've written about so far!

## Need stations

"Need station" is a script component that we use to denote anything that can be interacted with by either the player or an NPC.
A simple example of this being used is the "Button Station" prefab in the example map.

Needs stations have a bunch of settings we can use but for this basic guide lets just focus on two things.
Firstly the "Escape" checkbox will allow the player to leave the map by interacting with this.
Secondly by setting Valid Groups, this will allow NPC's in those groups to use this station (but not escape, there is no escape for NPCs.....)

For more advanced use please see the [Need Stations page](https://github.com/naelstrof/ChurnVectorSDK/wiki/Needs-stations-(script))

## Character loaders
There should be two of these in the example scene, both prefabs have a Character Loader script attached to them which contain the config for what kind of character we want to appear at this loader when the scene is loaded.

![Loader](https://github.com/naelstrof/ChurnVectorSDK/assets/16024714/3ffcefdd-cc86-42cc-b066-82ce23ae1754)

Check them both to see the differences between a player loader and an NPC loader (You should be able to leave the player loader as is for your map)

The important part of these loaders are the StartingAction when the loader is spawning an NPC (these dictate behaviour) and the override groups.

The "OverrideGroups" list is used to tell a character what group they belong to and thus, what things they can interact with.

The "Override Use By Groups" is a group list that will make this NPC a valid target for a predator NPC to consume who is in a group listed here.

## Layers and Static flags

Please see [HERE](https://github.com/naelstrof/ChurnVectorSDK/wiki/Object-Layers-and-Static-values) on how to configure your props and map geo, getting this wrong will result in way longer light baking times.

##  Lighting + Sky and Fog Volume

Lighting in itself is a large topic, to get your map looking like the base CV maps please see this extended page [HERE](https://github.com/naelstrof/ChurnVectorSDK/wiki/Lighting-and-Fog)

## Localisation

See [Localisation and Text](https://github.com/naelstrof/ChurnVectorSDK/wiki/Localisation)

## Uploading your mod map

The mod profile, mod category (using the default one can cause clashes in order) and level definition details here
