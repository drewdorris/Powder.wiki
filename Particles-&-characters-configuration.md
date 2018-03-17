### Summary
Characters are used in the "map", "dusts", and "changes" configuration sections in a Powder. Characters signify an in-game particle. Characters are assigned to the default map character, if they are not listed in the "changes" configuration section of a Powder. Default map characters are listed below.

Changing a particle in the "changes" configuration section will change it for all of its uses in the Powder's configuration. 

A particle change looks like: **'CHARACTER;PARTICLENAME;XOFFSET;YOFFSET;ZOFFSET;DATA'**

XOFFSET, YOFFSET, ZOFFSET, and DATA will function differently depending on the particle. More information can be found here: https://minecraft.gamepedia.com/Commands/particle
XOFFSET, YOFFSET, and ZOFFSET are all divided by 255, as offsets are mostly used for RGB decimal values. Take this into account when using these values for a particle that does not need to be divided by 255, like the NOTE particle.

A real example: **'C;REDSTONE;244;244;0'** -- in the case of the REDSTONE particle, this would create a yellow REDSTONE particle, assigned to C for all of its uses in the dusts and map configuration sections of the Powder. Data can be left empty. 

### Default map characters
**1st: character, 2nd: the enum/name for the particle, 3rd: description**

    A -- HEART -- Small heart, varies in size
    B -- NOTE -- Note, random color
    C -- BARRIER -- Barrier block effect
    D -- BLOCK_CRACK -- Missing texture
    E -- CLOUD -- Smoke
    F -- CRIT -- Critical hit, like hitting a player
    G -- CRIT_MAGIC -- Blue critical hit
    H -- DAMAGE_INDICATOR -- Black hearts
    I -- DRAGON_BREATH -- Dragon breath effect, purple dust flies away
    J -- DRIP_LAVA -- Small lava particle that stays in place and falls after a few seconds
    K -- DRIP_WATER -- Small water particle that stays in place and falls after a few seconds
    L -- ENCHANTMENT_TABLE -- Flying enchantment letters; enchantment table effect
    M -- END_ROD -- Snowball-like
    N -- EXPLOSION_HUGE -- Nothing (?)
    O -- EXPLOSION_LARGE -- Nothing (?)
    P -- EXPLOSION_NORMAL -- Explosion (apparently configurable size)
    Q -- FALLING_DUST -- Black ball falls
    R -- FIREWORKS_SPARK -- Fireworks spark, moves a bit
    S -- FLAME -- Mostly motionless flame, speed configurable
    T -- FOOTSTEP -- Tiny line (?)
    U -- ITEM_CRACK -- Purple/black burst
    V -- ITEM_TAKE -- Nothing (?)
    W -- LAVA -- Large lava particle flies out
    X -- MOB_APPEARANCE -- Not recommended
    Y -- PORTAL -- Small purple particle falls
    Z -- REDSTONE -- Tiny redstone particle, configurable color, very useful
    a -- SLIME -- Slime particle flies/falls
    b -- SMOKE_LARGE -- Large black smoke rises
    c -- SMOKE_NORMAL -- Small black smoke rises
    d -- SNOW_SHOVEL -- Snow goes away
    e -- SNOWBALL -- Snowball hit
    f -- SPELL -- White smoke
    g -- SPELL_INSTANT -- White smoke sparkling
    h -- SPELL_MOB -- Colorful potion effect (configurable color?)
    i -- SPELL_MOB_AMBIENT -- Very transparent colorful potion effect (configurable color?)
    j -- SPELL_WITCH -- Purple particle moves slowly
    k -- SPIT -- Spark that goes away quickly
    l -- SUSPENDED -- Nothing (?)
    m -- SUSPENDED_DEPTH -- Tiny gray smoke
    n -- SWEEP_ATTACK -- Nothing (?)
    o -- TOTEM -- Flying green dots
    p -- TOWN_AURA -- Tiny gray smoke
    q -- VILLAGER_ANGRY -- Tiny thundercloud
    r -- VILLAGER_HAPPY -- Happy green sparkle
    s -- WATER_BUBBLE -- Tiny splash
    t -- WATER_DROP -- Tiny splash
    u -- WATER_SPLASH -- Water goes away
    v -- WATER_WAKE -- Tiny water particle
    x -- Nothing, can be assigned a particle
    y -- Nothing, can be assigned a particle
    z -- Nothing, can be assigned a particle

[**Powder for showing each possible particle that can be used (a heart is beside each particle for comparison)**](https://hastebin.com/arateyazak.go)


