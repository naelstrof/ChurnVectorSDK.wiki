This document aims to cover audio topics such as reverb zones, scene ambience and point sounds.

## Point sounds (aka Environment Audio Sources)
To start this off we first need an Audio Source component with a clip in it that we want to be playing constantly in the world as some kind of ambient sound like an engine running or a computer crunching its hard drive.

![audioexample2](https://github.com/user-attachments/assets/58369a16-332f-4cde-8d74-ce380b027c06)

**Important**: Note that the Output is set to SoundEffect(Master). This is what enables players to turn this sound down in their audio settings. You should ideally never not have this set to SoundEffects as the other audio options are for world and game audio.

Also you should always have Spacial Blend set to 3D if you want the sound to actually come from somewhere.


In CV we have our own custom script for handling audio sources which automatically enables and disables them based on the players distance to the audio point. This prevents popping from sources clipping as they reach their falloff distance and allows you to have a very large number of them without causing performance hitches in players on lower end machines.

This script is called "EnvironmentAudioSource" and works with the AudioSource component.

To make use of this, all you need to do is attach the script to the same element as the audio source and disable said source. The end result should look like this:

![soundexample1](https://github.com/user-attachments/assets/046df2a1-6e91-4dc4-a449-2e767bb0449a)

Just make sure that if you use the Logarithmic rolloff for your audio source, that the final value ends at 0 on the verticle axis or you may still encounter popping issues as the player moves out of range of the sound.