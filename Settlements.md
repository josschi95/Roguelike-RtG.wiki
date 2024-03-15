Place Settlements
Create a Leader
Adapt to surroundings - travel, culture, religion, food, art
Expand - production, trade, territory

danger leads to militarization
power-seeking leaders lead to militarization

neighbors lead to trade
diplomacy leads to trade

empty land leads to exploration
intrigue leads to exploration

knowledge leads to research

Leader Ideals
* Power
* Diplomacy
* Knowledge
* Art? Craftsmanship
* Piety?

I know that all of these things are interconnected, but I need a more straightforward cause and effect based system
History generation should be long enough that there are ancient ruins to be discovered, else I could randomly place ancient civilizations with randomly generated knowledge, technology, history, and items
- this makes for dungeons for the player, and archaeological sites for settlements to find, and add to their own knowledge base


First generate surface sites using poisson disc sampling

Continue this process with increasing radius for each negative z level. Maybe skip the first few levels to be occupied by dungeons with surface entrances?

Beneath the surface, any point that is generated is distinctly separate from the surface, and needs to either connect to another point underground or make a connection to the surface - essentially making a giant 3D web 
* but I also need to make sure that it’s not a single, straight line. There needs to be numerous entrances and connections between sites

Connections to the surface would be considered a cave-type dungeon and would be added to the world as a POI and operate as such.

Curb growth so it cannot grow more than half of its current population- 1 offspring per 2 people 

Allow the stockpiling of food, so food production is added to that and then people eat from it

Change events to add Feast and Famine to double or half food output 

Each time we get a new settlement, create a primitive road between it and all other settlements. The use of this road will later be dependent on trade between them, giving that road a +1 chance of being built 

Each settlement has needs, on their turn they’ll check which needs are met and which need to be fulfilled, starting from the bottom and moving up. 
* Food - farms
* Food surplus - farms
* Comfort - amenities
* Expansion - claim territory
* Purpose - assigned

Settlements and Temples

When a settlement builds a temple, they select one deity to devote it to

When a settlement grows large enough to build a shrine, they may choose one unselected domain. “The village of NAME built a temple to DOMAIN and thus the lesser deity NAME came into being”

The domain selected will steer naming conventions for anything coming from the village based on word association. 

When running history, technically if all settlements are given the same amount of time then they might very well all turn into cities by the end of the simulation. So I should stagger their founding, so in year 0 there is at most, x settlements where x is the number of tribes. From here I can also have it so the new city seed is marked as emigrants from an existing city.

Settlements range in size from hamlets to cities and should contain numerous points of interest

Town Well
* any settlement which is not directly adjacent to a river or lake needs to have a well
* poisoning the well is a crime punishable by death

Town Square
* The town square varies in size and layout depending on the size of the city
* devoid of structures but merchant stalls may line the peripherals
* can serve as a waypoint for NPCs in the event of town gatherings

Dwellings
* Settlements need to have enough shelters to house the NPCs who reside there

Each settlement will have a number of houses for NPCs to sleep and store their items

Process?
* Create an initial group of settlements
* Then for X years of history, loop through a growth model
* Short periods may result in no larger settlements,
* Long periods may result in the loss of a lot of settlements
* Will need to find a good balance

As far as initial populations go, I can just focus on tracking the Labor Population,
and then once I reach the end of world gen I can extrapolate out the end result

new facility type: Hunting Lodge
* Produces food when assigned a nearby forests
* Max 1 Hunting Lodge for each settlement
* Requires claiming a WorldTile as Hunting Grounds/Territory
* must be Forest, else it doesn't produce food
* Only 1 Hunting Party per Hunting Grounds

An important note for facilities, the space they require
* a sector would refer to an entire local map, cannot overlap with main body
* a plot would refer to a quarter section of a local map, cannot overlap with main body
* a building refers to a single structure occupying a set amount of land
    * huge building: 75x75?
    * large building: 50x50?
    * medium building: 25x25?
    * small building: 5x5? leaves 3x3 interior

When actually constructing the settlement at runtime, I can fill in from the center
* placing larger buildings first. However this could result in very square cities
* I'll have to test out some different methods and see what kind of results I get

Note that I also still need walkways so a huge and medium buildings couldn't be on the same map
* Or I could take walkways into account when placing them, 
* assuming that each has at least 2 tiles of space on any side


Modeling Settlement growth
1. place a hamlet, give them a starting population and a farm
2. give them a fishery if adjacent to water
3. grant food from all food sources
    * farm output is dependent on land fertility
    * fishery output is dependent on DangerTier of water tile
    * both are dependent upon population being able to fully man them
4. modify population capacity to fit to food supply
    * modify (add or subtract) population to fit to to food supply
5. decrease population by (danger tier - defensibility)
    * Note: this could absolutely result in the destruction of many early settlements
    * So maybe once this is dialed in, I can give unique bonuses to cities that survive
    * It could be that they have a higher chance of producing a Champion
6. re-evaluate population and settlement type, upgrading/downgrading as appropriate
7. add or remove facilities based on available workforce and available options
8. if unable to add new facilities due to lack of slots (limited to world tile)
    * Claim new WorldTile as territory
    * Any Worldtile that is claimed as Territory is converted to a Grassland Biome
    * Within a Worldtile claimed as territory, if there are no buildings, and it used to be a forest
    * then the open land should be dotted with tree stumps
9. apply the effects of any random events
    * e.g. Plague (population *= 0.5-0.75), Bountiful_Harvest (food mod *2), 
    * Poor_Harvest (food mod *= 0.5), Raider_Attack, Monster_Attack, etc. 
10. repeat previous steps a set number of times, each representing 1 'year" of growth

So a fully manned farm/fishery/lodge at optimal output will produce 20 food and requires 5 workers, this means that each facility allows for 15 additional workers

Bakeries/Butchers don't modify food output but any settlement with a farm will check if they have one
* and if they don't, they'll build one so long as they have excess workers
* Are considered an "Amenity" or something. There will probably be a number of these

Resource-Producing facilities
* Farms
* Fisheries
* Lodges
* Mines
* Quarries

Wealth-Producing facilities
* Blacksmiths
* Alchemists
* Jewelers
* Narcotic Farms
* Tailors
* Carpenters
* Stone Masons,
* General Stores

Amenities
* Bakeries (Grain Farm)
* Butchers (Ranch/Lodge)
* Taverns
* Temples
* Libraries

Another note: instead of doing some sort of bidding war or assigning tribes at random,
I could just have a set up so each race will only claim settlements in a specific biome
so mountain dwarfs won't claim any surface settlements, sea dwarves claim island settlements
dark elves won't claim surface settlements, forest elves claim tropical forests, etc.
