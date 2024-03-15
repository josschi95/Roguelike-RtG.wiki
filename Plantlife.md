Name, alchemical effects, preferred biome(s), and in-game sprites are randomly generated

Procedural pixel sprite generation
https://github.com/Shogan/PixelSpriteGenerator-Unity?tab=readme-ov-file

So create a dictionary of effects with an int for uses left. Then just grab a random effect, decrease its count by 1, and then if zero, remove it from the dictionary.

return dict.ElementAt(rand.Next(0, dict.Count)).Value;

Just repeat until the dictionary is empty. Of course this has the chance of ending with one entry having more than others, so I’d get a plant with a repeat effect. 

Stronger potions (such as a potion of invisibility, polymorphism, or flight) require additional, non-herb ingredients such as: the blood of a shapeshifter, the feather of a Roc, a vampire’s tooth, etc. 

Use L-systems to draw each plant from an axiom preset at runtime, copy results to a new Texture2D, and then apply to a sprite renderer

Plantlife in-game can be divided into 3 distinct categories: Sentient, Semi-Sentient, and Non-Sentient. For Sentient plant Life, see Creatures under the Plant category. For Semi-Sentient plant life, see Environmental Hazards. This section covers only non-sentient plant life. 

Plant life is the focus of the Alchemy skill and is used for crafting all manner of potions. Each type of plant can be found in one or more predetermined Biomes and will spawn and refresh randomly after being picked or destroyed. 

It is yet undecided whether plants and their uses will be procedurally generated during world creation, but it is the current plan. This also means that recipes for potions will be procedurally generated (to an extent). The current plan is to have an underlying grammar system whereby each plant is assigned one or more ‘alchemical properties’ such as Resist Fire, and a Potion of Fire Resistance requires 2 servings of the roots of an herb with the Resist Fire property, on top of its other non-herbal ingredients. Then, so long as 2 plants with that property are added during creation, the correct potion will be made.

Possible determining factors for plant habitat include
* Temperature*
* Precipitation*
* Sunlight/Canopy Coverage*
* Elevation*
* Proximity to features such as Roads and Rivers

Note that all of these features are “Biome-dependent” and so only the biome needs to  be considered.

Spawn rates for a plant within a biome it can found may also be dependent upon a “rarity” rating.

# Procedural Herbology
* Use a Markov generator with a bunch of latin names for plants to generrate names
* Create some sort of classification system to drop each procedurally generated plant into. Icons can all use a shared parent icon
    * e.g fungus, flower, roots, vines, lichen, berries, etc. 
*  Each generated herb needs to be given 1-3 "HerbalProperties" which are essentially tags later used for alchemy
    * e.g. ResistFire, ApplyFire, IncreaseFire
    * Alternatively, Tags could be something like "Fire/Frost/Lightning" and "Resist/Apply/Increase"
    * These tags will be used as pseudo-code for Alchemy
    * so creating something like a Potion of Resist Fire requires two parts of plants with the ResistFire HerbalProperty
    * This also creates a minor dilemma, being that those herbs with multiple overlapping properties would create multi-effect (and possibly useless) potions
    * I could counteract this with a Passive that allows the selection of the desired outcome
* Herbs can also be given a rarity based on how many HerbalProperties it has, where those with more properties are less common
    * Alternatively, I could assign each HerbalProperty a Rarity (e.g. RegainSP vs. Invisibility) which determines spawn rates
* Lastly, each Herb needs to be assigned to a biome, so that they can be spawned on the local map
    * Additional conditions could be: road/river/lake/tree adjacent, subterranean, aquatic(river, lake, shallow/mid/deep ocean), etc. 

