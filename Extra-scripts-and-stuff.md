# Some additional scripts you might want to use for your mods!

### The ActorOverride Monobehaviour

Attaching this script to a custom characters root element will allow you to dictate what starting action and groups your mod is part of.
This means you can change the behavior of your custom character to always start as a cop or always start as a predator and so on.

You can make a mod that turns every cop into a harmless mouse or one that turns every office worker into a hungry dragon >:3

Note that modifying the groups with this is additive, meaning that it will not remove them from their existing groups.
Group modification is also a bit tricky since different maps have different groups and we currently don't have a way to really expose those (as we can't include the base maps here due to paid assets)

If you ever need to know what groups from those maps are, please raise an Issue asking for the ones you need and we can go get them for you but expect this not to be a feature you make much use of, its most likely only relevant for when you want a predator to target everyone else on the map or if you have a custom group on a modded map that you want to insert into a replaced character to alter the logic of how it works.