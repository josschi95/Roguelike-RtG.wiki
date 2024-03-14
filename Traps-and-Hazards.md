# Traps
Traps are hidden hazards which can be found in dungeons and trigger when a creature enters their space. If it is the player, they have a chance to Dodge the trap’s effect. Triggering a trap reveals it to the player if the player is the one who triggered it, or if the triggering creature was in line of sight to the player. 

Traps have the following properties
* Type: determines effect upon triggering
* Duration: determines how many times the trap can be triggered (1 to permanent)
* Difficulty: determines chance to spot the trap and disarm it (10-35)
* Armed: True/False
* Revealed: True/False

The chance to dodge a trap’s effect is equal to 1d20 + 1/10th Agi + Luck modifier (maybe + Perception/Acrobatics)

### Finding Traps
A trap can be Revealed in a number of ways. If the player triggers the trap or another creature within line of sight of the player triggers the trap, it becomes Revealed and can be seen on the map. The player may also actively search for traps and other hidden secrets by using their Perception skill as an action. If their Perception skill score is greater than or equal to the Difficulty of the trap, it is revealed. The player also has a Passive Perception equal to ½ their Perception which has a chance to automatically reveal hidden traps and secrets.

### Arming/Disarming
Once a trap is revealed, the player is able to use their Disarm Traps/Security/Disable Object skill to attempt to Arm/Disarm the trap (this may require possession of a Tool such as Thieve’s Tools, a Security Probe, or Sabotage Tools). On a success, the trap is Armed/Disarmed (depending on its previous state). A Disarmed trap will not trigger when moving into its space. On failure, the trap remains in its current state. On an extremely low roll (Natural 1?) the trap may be triggered. 


### Types of Traps
* Swinging Axe Trap (slash dmg)
* ArrowTraps (piercing dmg)
* Falling Rocks Traps (bludgeoning dmg)
* Pit Trap (takes creature to next lower floor of dungeon)
* Rune Traps
    * Light Trap (blinds)
    * Elemental Trap (various elemental dmg)
    * Teleport Trap (teleports to random point on level)
    * Monster Spawner Trap
    * Petrification Trap (Very Rare)
* Spore-producing Mushrooms
* Gas Traps
* Liquid-releasing Traps
    * Could be water (damages paper in inventory)
    * Could be acid
* Boulder Trap 
    * Spawns a boulder which occupies a larger area and moves multiple spaces each turn

### Ambush Monsters
Some monsters, such as mimics, may be spawned as a trap. These creatures Wait on each of their turns until there is a valid target for them (usually occupying an adjacent space), they are triggered (such as attempting to open a mimic disguised as a chest) or they are attacked.

# Hazards
## Floor Hazards
Floor Hazards only affect creatures located on the ground and who physically step foot into the space. Levitating, Jumping over the tile, or being Incorporeal bypasses these Hazards.

### Acid (Floor)
* Damages on enter/start of turn
* Degrades durability of boots, or causes extra damage to creature if not wearing boots
* Can be overcome with Levitation/Jumping

### Difficult Terrain (Floor)
* Slows movement
* Overcome with Free Movement, Levitation, or Jumping

### Flames (Floor?)
* Damages on enter/start of turn
    * Nope. A character can have multiple “Turns” during a single round. The only method that I can think of that would work, aside from giving Flames a “Turn” would be to have it tied to the Sentinel so basically all Flames trigger at the same time at the start of a new round
* Can be overcome with Flame Wake or Levitation/Jumping

### Ice (Floor)
* Chance to cause Unbalanced or Prone
* Overcome with Free Movement, Frost Wake, or Levitation/Jumping
* Melted by fire

### Lava (Floor)
* Death
* Overcome with Levitation/Jumping

### Oil (Floor)
* Chance to cause Unbalanced or Prone
* Can be lit on fire to change to a Flames hazard
    * Then spreads to all adjacent Oil hazards
* Overcome with Free Movement, Flame Wake (technically), or Levitation/Jumping

### Shafts (Floor)
* Creature falls to next lowest level of the dungeon
    * Cannot spawn on the bottom level of a dungeon

### Slime, Thick (Floor)
* Slows movement (applies short term debuff that remains after exiting tile)
* Overcome with Free Movement, Slime Stride, or Levitation/Jumping

### Slime, Viscous (Floor)
* Chances to cause Unbalanced effect
* Overcome with Free Movement, Slime Stride, or Levitation/Jumping

### Water (Floor)
* A character who cannot swim begins Drowning when entering water.
    * Creatures with Water Breathing cannot Drown
* A character who enters (but does not occupy) a water tile (such as through a jump, while levitating, or due to being Incorporeal) is unaffected by Water
* Objects with the “Material: Paper” Property in the player’s inventory or held by them are destroyed when entering Water, or have a chance to be destroyed.
* Objects with the “Material: Metal” Property held by the player, equipped, or in their inventory have a chance to Rust when entering water.
* Can be overcome by constructing a bridge (maybe), turning the water to Ice (such as through the use of magic), Jumping, or Levitating.
* Shock attacks which pass through a Water tile deal damage to all creatures in Water tiles which are connected to that tile. 

### Webs (Floor)
* Immobilized until destroyed
    * Each attempt to move while Immobilized by Webs has a chance to destroy them.
    * Chance is dependent upon Str 
* Destroyed by Acid/Fire
* Overcome by Web Walker, Flame Wake, or Levitation/Jumping

## Space Hazards
Space Hazards are those which affect any creature which attempts to move into the space of the Hazard. Incorporeal creatures are still unaffected.

### Gas Cloud (Space)
* Gas Clouds slowly diffuse and dissipate over time, flowing to tiles where there is a lower density of gasses.
* The density of a Gas Cloud in a space may determine the magnitude of its effect, or the difficulty to overcome its effect.
* Gasses are classified as either a Contact Gas or an Inhalant Gas
    * Inhalant Gasses can be overcome through some sort of Respirator
        * Also has no effect on creatures which do not breathe (Undead, Constructs, Oozes)
    * Contact Gasses affect anything they are in contact with
    * May just switch this to IsInhalant True/False
* Gas Density ranges from 1 to 100 (0 = no gas)
* Gas is considered a Timed Entity with default Speed
* Each turn, a Gas Cloud entity will evaluate its state and determine whether it remains stagnant, diffuses, or dissipates. 
    * If its density is less than or equal to 10, there is a 50% chance that it dissipates, else it stagnates
    * If its density is greater than 10, it has an X% chance of diffusing into non-wall neighbors, where X is equal to its density, else it stagnates.
* A gas which Dissipates is destroyed
* A gas which Stagnates has its density reduced by 1
* A gas which Diffuses will check all non-wall neighbors and diffuse to all or a random number of neighbors, giving up a random amount between 1 and 30 Density to be spread between those neighbors. In this way, it “spawns” a new gas entity in that tile
    * If a gas entity of the same type already exists in that tile, they join and combine their density.
* Strong winds can repel gasses, pushing the object 1 tile further away from the source. 
* Example Gas Types
    * Confusion (mind effect, confuses)
    * Sleep (mind effect, sleeps)
    * Pacification (mind effect, pacifies)
    * Enraging (mind effect, enrages)
    * Sparkling (no invisible)
    * Poison (poisons)
    * Caustic (acid damage, corrodes equipment)
    * Stun (chance to stun)
    * Fog (lowers visibility)
    * Noxious (sickening)
    * Frost (slows, weak frost damage)
    * Flame (burns)
    * Flammable (no effect until lit)
    * Hot Ash (lowers visibility and burns)
    * Plague (disease)

### Hostile Creatures (Space)
* Block movement into their space
* Overcome with jumping (dist + creature size - 2) or killing

### Walls (Space)
* Block movement into their space
* Overcome with burrowing, destruction, Stone Stride, and maybe Incorporealness
