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

