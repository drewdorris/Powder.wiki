Permission node for each Powder: **powder.powder.{name-of-powder}**

Example: **powder.powder.fire**

Check the [default config.yml](https://github.com/Ruinscraft/Powder/blob/master/src/main/resources/config.yml) for examples of each setting

## Individual Powder configuration (mostly copied from default config.yml)

### name:
  Display name of the Powder (no spaces) (required)

### pitch:
  If true, the Powder will follow the height of a player's eye direction (default false)

### hidden:
  If true, the Powder will be hidden from the list of Powders if you don't have permission to use it (default false)

### repeating:
  If true, the Powder will repeat every given amount of ticks ("delay" value is required) (default false)

### delay:
  Sets the amount of ticks between each repeat, (does nothing is repeating is false)

### sounds:
  Example: **'BLOCK_NOTE_PLING;4.0;1.50;20'**

  This will send the BLOCK_NOTE_PLING sound effect at volume 4.0 and pitch 1.50 after 20 ticks.

    BLOCK_NOTE_PLING:
      The sound effect to play
      List of sounds: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
    4.0:
      Volume of the sound effect played
      1.0 is the loudest a sound effect can be, but a value higher than 1 increases the area the sound effect is heard
    1.50:
      Pitch of the sound effect played
      Ranges from 0.5-2.0
    20:
      How many ticks to wait after the command is sent before sending the sound effect

### dusts:

  Example: **'A;2;1;30'**

  This will randomly spawn the [particle assigned to 'A'](https://github.com/Ruinscraft/Powder/wiki/Particles-&-characters-configuration) in a random location within the radius of 2 blocks and height of 1 block, 30 particles a minute.

    A:
      The character with an assigned particle to send
    2:
      Sets the radius of where the particle can be spawned from the player
    1:
      Sets the height & depth of where the particle can be spawned
    30:
      How many particles to spawn per minute (max 1200)

### spacing:
  How far apart each particle in the particle map should be

  A value of .5 will spawn particles in the map .5 blocks apart from each other

### map:

  A layer is a list of particles like:

    '.....BBBBB.....'

    '......BAB......'

    '.......B.......'

  Each section separated by {value} is treated as a layer

  Each section separated by [value] is treated as a set of layers

  All layers in a set of layers should be the same size

  {value} -- How much spacing in front of/behind the user the following layer should be

  [value] -- How many ticks the following set of layers should be sent after the command is sent

  The map must contain a '{0}' layer to determine the location of the player in relation to the size of the map

  The map with '{0}' must contain a '?' to signify the player location

  The location of all layers is then determined by how far up & over the player is in the '{0}' layer

  '.' signifies air

  Characters ('A', 'b' etc) signify a specific particle, [listed here](https://github.com/Ruinscraft/Powder/wiki/Particles-&-characters-configuration)

  Characters may only be A-Z uppercase and lowercase

### changes:
  Example: **'A;REDSTONE;244;151;26;1'**

  This will alter the 'A' character for the entire Powder into a 'REDSTONE' particle, with x/y/z offsets, and an extra data value of 1.
[More info here](https://github.com/Ruinscraft/Powder/wiki/Particles-&-characters-configuration)

    A:
      The character being altered
    REDSTONE:
      The particle that the character is now being assigned to
    244;151;26:
      The x, y, and z offsets for the particle
      These offsets will do different things for different particles; more info found here:
      https://minecraft.gamepedia.com/Commands/particle
      These offsets may alter the color of the particle, alter the position, etc
    1:
      An extra data value which behaves differently for various particles -- more info in the link above ("speed" param)