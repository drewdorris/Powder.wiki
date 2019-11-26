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
  A Particle character is a certain particle referenced with a letter, like 'A' or 'B'. You can use this section to define characters as your own edited particles, such as for colored redstone particles or colored note particles. The characters are used in Dusts/ParticleMatrices/etc to define which particle to use

  More information on the '[Particles & Characters configuration](https://github.com/Ruinscraft/Powder/wiki/Particles-&-characters-configuration)' page

    particleChar:
      The Particle which is being edited
      example: 'c' or 'G' or any A-Z & a-z character
      default: 'A'
    note:
      If you're using a 'NOTE' particle, you can just use this and ignore what's below (1.13+)
      Set a value 1-24 to get all the different note particles that come out of a noteblock
      example: 4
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
      Extra data which the Particle may require, also used as an "extra" value for 'NOTE'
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
      Slows down the song by a certain multiplier (higher = slower)
      There are 20 ticks in a second, and most songs in NBS are made at 10 ticks/sec, so setting this to "2" would make the song 10 ticks/sec. (10 * 2 = 20)
      I would like to replace this with a more intuitive 'tempo' value
      default: 1
    startTime:
      The tick which this song will start at after the Powder is created
      default: the defaultStartTime specified
    repeatTime:
      The time in ticks after the startTime in which the song will repeat
      default: the defaultRepeatTime specified
    iterations:
      The amount of times that the song will play -- if set to 1, repeatTime doesn't matter
      default: the defaultIterations specified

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
    startTime:
      The tick which this sound will play at after the Powder is created
      default: the defaultStartTime specified
    repeatTime:
      The time in ticks after the startTime in which the sound will repeat
      default: the defaultRepeatTime specified
    iterations:
      The amount of times that the sound will play -- if set to 1, repeatTime doesn't matter
      default: the defaultIterations specified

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
      The Sound enum which represents the sound being played to go along with
      List of Sound enums: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
      default: 'BLOCK_NOTE_HARP'
    startTime:
      The tick which this Dust will start at after the Powder is created
      default: the defaultStartTime specified
    repeatTime:
      The time in ticks after the startTime in which the Dust will repeat
      default: the defaultRepeatTime specified
    iterations:
      The amount of times that the Dust will play -- if set to 1, repeatTime doesn't matter
      default: the defaultIterations specified

## matrices:
  A matrix allows for a map of Particles to be shown around a player/location. This is generally the most important part of a Powder, and may take some time to understand

Each matrix can be defined with their own name with no limitations; it's just a placeholder (example: 'matrix1:')

    spacing:
      The amount of space between each particle, in blocks
      default: the defaultSpacing parameter above
    hasPitch:
      If true, this matrix will follow the eyes of the player/entity attached to it (the pitch won't be stationary)
      default: false
    addedPitch:
      Adds to the angle of pitch of the matrix (in degrees). 90 = a flat sheet over your head
      default: 0
    addedRotation:
      Rotates the matrix in a certain direction (in degrees)
      default: 0
    addedTilt:
      Tilts the matrix in a certain direction (in degrees)
      This parameter is somewhat experimental, and does not work well for over 45 degrees
      default: 0
    startTime:
      The tick which this matrix will play at after the Powder is created
      default: the defaultStartTime specified
    repeatTime:
      The time in ticks after the startTime in which the matrix will repeat
      default: the defaultRepeatTime specified
    iterations:
      The amount of times that the matrix will play -- if set to 1, repeatTime doesn't matter
      default: the defaultIterations specified
    settings:
      Various alterations/settings for matrices
      Some settings can not be set in the presence of other settings
      rgb:
        Edit the RGB values of the redstone particles in the matrix
        r:
          The increment in red
        g:
          The increment in green
        b:
          The increment in blue
          default: 0 for all
      flash:
        Make the particles in the matrix flash in a different hue before the main matrix appears
        flash:
          The time in ticks in which the flash will appear before the main matrix
          default: 0 (not enabled if 0)
        r:
          The increment in red
        g:
          The increment in green
        b:
          The increment in blue
          default: 0 for all
      gradient:
        Gradients will create the matrix from one direction to another with a certain speed and time interval
        type:
          Number between 1 and 22, signifies which type of gradient
          I can't list them all here but try out each 22 of them
          default: 0 (not enabled if 0)
        speed:
          The time between the display of each piece of the gradient
          Higher = slower
          default: 1
        length:
          The length in particles that the gradient will travel
          Higher = faster
          default: 1
      twist:
        Twists the matrix in a certain direction
        type:
          Number between 1 and 3
          Each of them twists the matrix on a certain axis
        magnitude:
          Amount of degrees the matrix will twist per each length of particles
          default: 2
        length:
          The length in particles between each twist of the matrix
          default: 1
    layers:
      Layers are the individual squares/sheets that make up the 3D matrix
      Each layer can be defined with their own name with no limitations; it's just a placeholder (example: 'layer1:')
        position:
          The amount of spacing in front of or behind the main location
          For example, if the spacing is .2 blocks and the position is specified as 8, the layer would be 1.6 blocks in front of the main location
          Every matrix needs at least one layer with a position of 0, so that the matrix knows where the player is located when it's created
          Negative = backwards
          default: 0
        layerMatrix:
          This is the map of the particles you put into the matrix; each particle is represented by a character
          For example, a heart particle is the 'A' character
          Default characters are listed here: https://github.com/Ruinscraft/Powder/wiki/Particles-&-characters-configuration
          The player/entity/position is represented by the '?' character; the location is the eyes of a player/entity
          Empty space is a '.'
          For example:
                - 'A.....A..AAAAA..A.....A'
                - 'A.....A..A...A..A.....A'
                - 'A..A..A..A...A..A..A..A'
                - 'AAA.AAA..AAAAA..AAA.AAA'
                - '.......................'
                - '...........?...........'
          This layerMatrix will say the word 'WOW' in heart particles above the player/entity/location (unless you choose to change what 'A' is in the 'changes' section)
          These can be as large as you'd like, as long as the amount of particles don't lag you out.
          Images can also be specified:
                - 'img:flag-ca.png;39;39'
                - '...................?'
          Images are formatted 'img:(file);(width);(height)'
          Images are sourced from the "images/" folder, or can be sourced from a URL ("imgur.com/blaglablalbabl.png")

If you need any help/clarification on any of this, please feel free to message me here or on Spigot!