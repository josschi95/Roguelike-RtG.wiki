Fast Travel is movement across World Tiles from the World Map view. Travel in this manner is much faster real-time (1 input/move action equates to traveling 1 World Map Tile) but slower in game-time (each Round from the World Map equates to 1 in-game hour). If a player is in a rush in-game, it is quicker to travel on the Local Map since the time it takes to travel across the 3 Region Tiles within a World Tile is quicker than the 1 hour it takes to Fast Travel across it. However, while traveling via the World Map, the player bypasses hazards and obstacles on the Local Map level, with the exception of Encounters and Hostiles.

Fast Travel is not possible while hostiles are present (in any of the Region Tiles), and if the player enters a World Tile which has hostile units in it, an Encounter occurs. See Encounters. 

Like Local Travel, Fast Travel time is affected by the player's skills, effects, abilities, transportation methods. Additionally, the player may change their Travel Pace (see below) to move faster or slower depending on their goal. Regional effects such as those from Lairs may also affect or prevent Fast Travel.

World Travel is also affected by Terrain, such as Swamps, Hills, Mountains, Peaks, and bodies of water (Rivers, Lakes, Ocean). All of these Terrain types increase the travel time when moving into them. Additionally, Mountain Terrain cannot be Fast Traveled into meaning that traveling via convoy across mountains is impossible (see Convoys below). Rivers, Lakes, and Oceans likewise prevent land-based convoy movement, with the exception of bridges over rivers. The player's Survival skill determines the impact of terrain-based travel time. 

> Note that how terrain affects travel should be based on how the player moves through it. The player should be able to walk alongside the shoreline of a river without being considered to be swimming through it. The same goes for traveling along the perimeter of a mountain.

> Rather than the calculation being based on the biomes present in the tile to be moved into, I could use A* to determine the route that the player would take. So if they're in a Terrestrial Convoy and trying to cross a river, the pathing would fail if there wasn't a bridge. Likewise, the player in a Terrestrial convoy would be able to move into a World Tile with a River to the North if at least one of the Region Tiles on the Southern edge did not have the River running through it. 

> I could also break movement down into base 20 minutes per Region Tile rather than 60 minutes per World Tile. 

> Travel time should be based on travel mode as well, on foot vs by vehicle. 

## Terrain 
* Flatlands
    * Default Travel Time
    * Plains, Shrublands, Tundra
* Desert
    * 1.5x Travel Time on foot
    * Increased rate of Dehydration
* Forests
    * 1.5x Travel Time on foot
* Hills
    * 1.5x Travel Time
* Mountains
    * Cannot Fast Travel
    * Blocks Convoys.
* Swamps
    * 2x Travel Time
    * Blocks Terrestrial Convoys
* River
    * 2x Travel Time
    * Blocks Terrestrial Convoys if a bridge is not present
    * Modified by Swimming Skill.
* Lake
    * 3x Travel Time on foot
    * Blocks Terrestrial Convoys
    * Modified by Swimming Skill
* Ocean
    * 4x Travel Time on foot
    * Blocks terrestrial Convoys
    * Modified by Swimming Skill

## Convoys
Convoys consist of one or more persons traveling via Land or Naval vehicles (Voyage in the case of Naval travel). Convoys generally are accompanied by a group of travelers, such as Traveling Merchants or  Commercial Naval Vessels.

### Land Convoys
Land Convoys are able to traverse most Terrestrial Terrains. These vehicles are generally propelled via pulling creatures. As such, their Speed is determined by Speed of the creatures pulling them, and are inoperable without these creatures. Over Flatlands Terrain, the difference is roughly 2x as fast as standard travel speed; however, their speed is halved when traveling through Forests and Hills, and they are unable to travel into Mountains or Aquatic Terrains, except in the case of Rivers when there is a bridge present. 

Land Vehicles include:
* Carriages
    * 6 Medium creatures or 2 Large creatures
* Carts
    * 2 Medium creatures or 1 Large creature
* Chariots
    * 2-6 Medium creatures or 1-2 Large creatures
* Wagons
    * 4 medium creatures or 1 Large creature

### Naval Convoys
Naval Convoys are able to traverse Aquatic Terrains such as Swamps, Rivers, Lakes, and Oceans. Not all Naval Vessels are able to traverse all of these Terrains, for instance, Galleys, Sailing Ships, and Warships cannot traverse Swamps, Lakes, or Rivers. The Speed of a Naval Vessel is determined by the body of water and the vehicle’s propulsion method. 

Naval Vessels include:
* Galley
    * 60 crew + 400 passengers
* Longship
    * 40 + 150 passengers
* Raft
    * 1-2 crew + 5 passengers
* Rowboat
    * 1-2 crew + 3 passengers
* Sailing Ship
    * 20 crew + 100 passengers
* Skiff
    * 2-5 crew + 10 passengers
* Warship
    * 50 crew + 200 passengers


## Travel Pace
During Fast Travel, the player is able to switch between a [Fast], [Normal], and [Slow] Travel Pace. 
The player’s Travel Pace can be changed at any time during Fast Travel.

Traveling at a Fast pace halves Travel Time, gives a -5 Penalty to the player’s Survival/Perception roll when determining if they are ambushed, and increases the rate of Hunger/Dehydration (rate should be modified so that when the time difference is taken into account, it is still higher), and prevents passive HP/MP/SP regen. 

### Fast Pace
While traveling at a Fast Pace, the following effects are applied
* Travel Time is decreased by 25-50% (unsure yet)
* The player suffers a -5 penalty to Survival/Perception when rolling for Ambushes
* The player suffers a -5 penalty to Survival/Stealth when rolling for Hostile Awareness
* The player suffers an increased rate of Hunger and Dehydration (rate should be set so that it is still greater than normal when the time difference is accounted for)
* Prevents passive HP/MP/SP regen
* If traveling via convoy, the creature(s) pulling the vehicles suffer the effects instead

### Normal Pace
There are no additional bonuses or penalties

### Slow Pace
While traveling at a Slow Pace, the following effects are applied
* Travel Time is increased by 25-75%
* The player gains a +5 bonus to Survival/Perception when rolling for Ambushes
* The player gains a +5 bonus to Survival/Stealth when rolling for Hostile Awareness
* The player is able to passively forage for food and water, which automatically increases their satiation/hydration. Chance of finding food and water is dependent on Biome (no water in deserts/oceans, higher food scarcity in tundras, savannas, etc.)
* If traveling via creature-propelled convoy (rowboat, raft), the creatures propelling the vehicle suffer the effects instead
    * Else the Travel Pace cannot be set

# Getting Lost
While Fast Traveling, it is possible for the player to Get Lost. When this occurs, the player is forced to enter the Local Map and they cannot return to the World Map until they regain their bearings. You have a chance to regain your bearings each time that you enter a new zone. The chance of Getting Lost and Regaining Your Bearings is dependent on your Survival Skill and the Terrain in which you are traveling. 

It is also possible for the player to Get Lost by magical means, such as in an enchanted forest, or as the result of a creature’s Regional Effect. This cannot be avoided by non-magical means, such as the Wayfarer ability in the Ranger Class. 