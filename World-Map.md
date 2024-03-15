The World Map is the topmost playable area within the game and displays large-scale map features including Terrain, Biomes, Settlements, Rivers, Roads, and other Points of Interest. The World Map is recreated each time a new world is generated. 

The World Map is comprised of a 200x200* square grid of World Tiles. Each World Tile contains within it a 3x3* square grid of Region Tiles, and each Region Tile contains a 100x100* square grid of Local Tiles. 
*Dimensions are subject to change.

Each tile on the World Map is assigned a Biome and a Danger Tier (DT). See [Biomes](https://docs.google.com/document/d/1VkFn8vdDc4cRIEJVEkNMLPVrCrL-MlGNR-VAf58xZzU/edit?usp=drive_link) for more information.

# Danger Tiers
Each World Map tile needs to be assigned a Danger Tier during world creation, starting from 1 and slowly increasing as it moves outward. 

Danger Tier (DT) ranges from 1 to 10, although DT 10 zones may not be found on the surface and the player may need to delve deep into the earth to find them. 

Underground, the initial DT is determined by the DT on the surface, and increases by 1 for every X levels beneath. 

Danger Tier affects the following factors
* Strength of spawned monsters
* Minions leveled 1-4x DT
* Champions leveled 5-7x DT
* Legendaries leveled 8-10x DT
* Rarity of item spawns
* XP reward for discovering Points of Interest
* Random Encounters (mostly related to monster spawns)
* Settlement Generation (chance decreases as DT increases)
