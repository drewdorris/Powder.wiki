Permission node for each Powder: **powder.powder.{name-of-powder}**

Example: **powder.powder.laughingemoji**

Check the [default config.yml](https://github.com/Ruinscraft/Powder/blob/master/src/main/resources/config.yml) for examples of each setting

_Vocabulary:_
* _PowderMatrix: matrix of particles, such as a picture or whatever you draw in the 'matrices' section_
* _Dust: particle which spawns in a random location within a given radius every given interval of time_
* _SoundEffect: a sound effect spawned with a given volume & pitch every given interval of time_
* _ParticleElement: Any element of a Powder, such as a Dust, SoundEffect, or ParticleMatrix_

# Main configuration (config.yml)
  **prefix:** The prefix in front of each message

  **storage:** Enable and utilize storage for keeping Powders on logout and login, or between servers

  **maxPowdersAtOneTime:** Maximum amount of Powders that a user can be using at one time (integer)

  **allowSamePowdersAtOneTime:** If true, a user can use the same Powder multiple times at once

  **secondsBetweenPowderUsage:** Minimum time before using another Powder

  **pageLength:** How many elements fit in a single page

  **categoriesEnabled:** If true, Powders will be organized into categories

  **categories:**

    Set the name of the category through the path
    example: Emojis:

    Inside this path:
    desc: Description shown when hovering over this category
    Use {total} or {total-hidden} to show the total Powders in the category, or the total not-hidden categories

  **powderSources:**

    A list of the files which Powders are sourced from
    Can include links or local files
    Example: 'powders.yml' or 'example.com/uploads/powders.yml'

  **View the default config.yml for examples:** https://github.com/Ruinscraft/Powder/blob/master/src/main/resources/config.yml

# Powder configuration (powders.yml)

### name:
  Display name of the Powder (no spaces)

  _default: null_

### categories:
  List of categories (specified in config.yml) which this Powder will be included in

  If unspecified and if categories are enabled, the Powder will default to the "Other" category

### hidden:
  If true, the Powder will be invisible if you don't have permission to use it

  _default: false_

### defaultStartTime:
  PowderElements with an unspecified 'startTime' parameter will default to this value

  _default: 0_

### defaultRepeatTime:
  PowderElements with an unspecified 'repeatTime' parameter will default to this value

  _default: 20_

### defaultIterations:
  PowderElements with an unspecified 'iterations' parameter will default to this value

  _default: 1_

### defaultSpacing:
  ParticleMatrices with an unspecified 'spacing' parameter will default to this value

  _default: .1_

### defaultAddedPitch:
  ParticleMatrices with an unspecified 'addedPitch' parameter will default to this value

  _default: 0_

### defaultAddedRotation:
  ParticleMatrices with an unspecified 'addedRotation' parameter will default to this value

  _default: 0_

### defaultTilt:
  ParticleMatrices with an unspecified 'addedTilt' parameter will default to this value _(experimental)_

  _default: 0_

## changes:
  The 'changes' section allows for a default Particle character to be edited for the rest of the Powder

  More information on the '[Particles & Characters configuration](https://github.com/Ruinscraft/Powder/wiki/Particles-&-characters-configuration)' page

    particleChar:
      The Particle which is being edited
      example: 'c' or 'G' or any A-Z & a-z character
      default: 'A'
    particleEnum:
      The new Particle enum of the changed Particle character
      List of Particle enums: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
      default: 'HEART'
    amount:
      The amount of Particles to spawn at once
      This parameter will need to be set to '0' if you're doing a Particle like 'REDSTONE' or 'NOTE'
      default: 1
    xOffset, yOffset, zOffset:
      These parameters adjust the x/y/z of the spawning of this Particle
      These parameters also allow various adjustments per Particle, such as RGB decimal values for 'REDSTONE' Particle
      defaults: 0
    data:
      Extra data which the Particle may require
      default: 0

## songs:
  Songs are sourced from .nbs (Note Block Studio) files, locally or via URL

    fileName:
      Name of the .nbs file, either in the "/songs" folder of the plugin, or via URL
      example: shrektheme.nbs or example.com/uploads/shrektheme.nbs
      default: 'unknownfile.nbs'
    volume:
      Volume of the song
      0-1 controls actual volume, 1+ increases the radius of how far you can hear it from
      default: 1
    multiplier:
      Slows down the song by a certain multiplier
      Most songs in NBS are made at 10 ticks/sec, so setting this to "2" might be the best
      default: 1

## sounds:
  Sounds are any sound in the game, played with a start time and at a certain interval for a certain amount of time

    soundEnum:
      The enum value for this Sound (the name of the sound you're playing)
      List of Sound enums: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
      default: 'BLOCK_NOTE_CHIME'
    volume:
      Volume of the sound
      0-1 controls actual volume, 1+ increases the radius of how far you can hear it from
      default: 1
    note:
      The noteblock note of the sound you're playing
      Values from 0-24, decimals allowed
      default: 1

## dusts:
  Dusts allow for random particles to be spawned with a start time and at a certain interval for a certain amount of time

    particleChar:
      The character which represents this Particle
      More information on the 'Particles & Characters configuration' page
      example: 'A'
      default: 'null'
    radius:
      The radius in which the Particle can be spawned in
      default: 1
    height:
      The distance up/down from the location that the Particle will be spawned from
      default: 1
    span:
      The up/down distance from the location specified by the height in which the Particle can be spawned in
      default: 1
    attachToNote:
      If true, this Dust will be spawn along with a specific note that's spawned in this Powder
      default: false
    attachedToNote:
      The Sound enum which represents the sound being played to go along wit
      default: 'BLOCK_NOTE_HARP'

## matrices:
  A matrix allows for a map of Particles to be shown around a player/location. (more soon)