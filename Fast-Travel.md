# Travel
From the World Map view, the player is able to Fast Travel by moving between Tiles. Moving in this manner has the same in-game time cost as moving on the Local Map. See [Movement](https://docs.google.com/document/d/1A9j6PkGIe2jbBFtm4cih47K57NfCiNYgX8BkByZTFRc/edit?usp=drive_link) for more information.

Time passes while fast traveling on the Region Map based on the ultimate size of the tiles and the player’s transportation methods and abilities (on foot, horseback, ship, etc.)
Skills, Effects, and Goals may affect travel time. For instance, if the player selects to forage for herbs while traveling, their travel time will be doubled. Some enchantments may decrease this effect. 

World Travel (aka Fast Travel) is movement across World Tiles on the World Map. Travel in this manner is much faster real-time (1 input/move action equates to traveling 1 World Map Tile) but slower in game-time (each Round from the World Map equates to 1 in-game hour). If a player is in a rush in-game, it is quicker to travel on the Local Map since the time it takes to travel across the 3 Region Tiles within a World Tile is quicker than the 1 hour it takes to Fast Travel across it. However, while traveling via the World Map, the player bypasses hazards and obstacles on the Local Map level, with the exception of “Random” Encounters and Hostiles. 

Fast Travel and switching to the World Map is not possible while hostiles are present (in any of the Region Tiles), and if the player enters a World Tile which has hostile units in it, an Encounter occurs. See Encounters. 

World Travel is also affected by Terrain, such as Swamps, Hills, Mountains, Peaks, and bodies of water (Rivers, Lakes, Ocean). All of these Terrain types increase the travel time when moving into them. Additionally, Mountain Terrain cannot be Fast Traveled into (although the player can zoom out to the map to see their location) meaning that traveling via convoy across mountains is impossible (see Convoys below). Rivers, Lakes, and Oceans  

## Terrain
### Flatlands (Default)
Roads and open land (plains, shrublands, tundra). 1 hour Fast Travel time (Default), modified by Survival Skill.

### Desert
Hot dry terrain. 1.5 hour Fast Travel, modified by Survival Skill. Increased rate of Dehydration*

### Forests
Dense gathering of trees. 1.5 hour Fast Travel, modified by Survival Skill.

### Hills
Uneven and inclined terrain. 1.5 hour Fast Travel, modified by Survival Skill.

### Mountains
Jagged and steeply inclined terrain. Cannot Fast Travel. Blocks Convoys.

### Swamps
Wetland terrain. 2 hour Fast Travel. Blocks Convoys, modified by Survival Skill.

### River
Semi-aquatic terrain. 2 hour Fast Travel. Blocks terrestrial convoys if a bridge is not present, modified by Swimming Skill.

### Lake
Aquatic terrain. 3 hour Fast Travel Blocks terrestrial Convoys, modified by Swimming Skill.

### Ocean
Aquatic terrain. 4 hour Fast Travel. Blocks terrestrial Convoys, modified by Swimming Skill.

*Rate of Dehydration may instead be dependent on the Air Temperature instead. Also, Dehydration currently is not a thing that’s in the GDD.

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
