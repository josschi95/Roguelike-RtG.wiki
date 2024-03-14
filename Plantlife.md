Name, alchemical effects, preferred biome(s), and in-game sprites are randomly generated

So create a dictionary of effects with an int for uses left. Then just grab a random effect, decrease its count by 1, and then if zero, remove it from the dictionary.

return dict.ElementAt(rand.Next(0, dict.Count)).Value;

Just repeat until the dictionary is empty. Of course this has the chance of ending with one entry having more than others, so I’d get a plant with a repeat effect. 

Stronger potions (such as a potion of invisibility, polymorphism, or flight) require additional, non-herb ingredients such as: the blood of a shapeshifter, the feather of a Roc, a vampire’s tooth, etc. 

Use L-systems to draw each plant from an axiom preset at runtime, copy results to a new Texture2D, and then apply to a sprite renderer
