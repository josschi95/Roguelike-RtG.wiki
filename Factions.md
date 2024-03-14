How does character A decide whether it’s going to attack character B or not?

All creatures have a reputation with all factions. For most creatures, this is just a pointer to a common table that is shared among all members of their Genus

All creatures then also belong to one or more factions, and they check that faction’s disposition towards other creatures

Factions are generally broad categories (e.g. undead) but can also be smaller scale (worshippers of “deity”). Each character can belong to only one faction, where a smaller scale faction would overwrite their racial faction. 

When a new faction is generated, IT needs to determine its disposition towards all other factions, or set them to a generic number determined by their alignment (e.g. most factions won’t have directly interacted with others, but a new kingdom would be negative towards criminals; or a generally-good faction will check its parameters and then set the rest to neutral, while a bad faction would set the rest to a negative number)

So the major issue when generating a new faction is going to be getting it registered with every other faction

Aggression, Factions, and Reputation

`Aggression`
`{`
	`Peaceful,`
	`Neutral,`
	`Aggressive,`
`}`

A creature's Aggression will determine how likely they are to attack another creature

All creatures have a default Aggression; however, there is a 15% chance that randomly spawned creatures will have a disposition different from its default
* If the creature has the tag ConstantAggression with value = Peaceful, Neutral, Aggressive, it will never spawn with a different Aggression level

It is taken into account when comparing the creature's faction to the faction of any other spotted creature

Each creature may belong to up to two factions
* RacialFaction represents the Racial Hierarchy that a creature belongs to
* GroupFaction represents any organization that a creature may belong to, 0 if null

Any factions' disposition with itself is always 100

Racial Factions may be set during world generation

All starting values will be set to the following by default, prior to generation
		Human	Demi	Monster
Humanoid	 100	0	-100
Demihuman	 0	100	-100
Monsters	-100	-100	 100

Net Disposition is found by simply adding Racial and Group Faction Dispositions and using the sum

Alternatively, GroupFaction may override RacialFaction, else there could be inter-faction conflict with mixed races

Note that factionA's disposition towards factionB may be different than factionB's disposition towards factionA

A creature may only belong to a single Group Faction at a time. Should the player join FactionA and then join FactionB,
they will no longer be a member of FactionA and FactionA's disposition towards the player would drop significantly


   NET			Aggression
DISPOSITION	  PEACEFUL	NEUTRAL		AGGRESSIVE
<= -100		   Hostile	Hostile		Hostile
-99 to -50	   Neutral	Hostile		Hostile
-49 to 49	   Neutral	Neutral		Hostile
50 to 99	   Friendly	Friendly	Neutral
>=100		   Friendly	Friendly	Friendly

Creatures which are hostile cannot be spoken to or interacted with in civilized manners
Neutral creatures will become Hostile if attacked
Friendly creatures will become Hostile towards any creature who attacks a creature they are Friendly towards

So the way that CoQ handles it is that every single creature has reputation with every other in-game faction
* it's probably referencing a static matrix, so when a babboon is spawned, it's going to have the same rep as every other babboon
* this likely uses a flyweight pattern, and then only bothers to actually create its own "override reputation" should that change
* so in my game, the player would have the same default reputation based on their race, and then get modifications based on class, and maybe other starting options

So also of note, killing normal members of a faction in CoQ does not affect your reputation with that faction. In fact the only major things that change reputation are
* killing legendaries and performing the water ritual. I can probably extend this to also include Crimes (e.g. killing a civilian in broad daylight, no witness no crime, no rep loss)

So how does the AI actually handle this with this new approach
* creatureA of factionA spots creatureB, creatureA compares creatureB's REPUTATION with factionA and (based on aggression) will or will not be hostile. 
* So creatureB's faction has nothing to do with it, in fact they could belong to the same faction 

So I guess in this way, the player COULD belong to any number of factions because what factions they belong to doesn't have any impact on the AI decision making
* However, with other creatures, I'd have to check each faction that they belong to and take an average of them all. 
    * so if creatureA is a member of the Orc faction and a member of the BigTusk faction, then each time they spot another creature, they have to check that creature's reputation with both factions and average them
* I think 90% of these are going to be parent-child relations for Group Factions, so the BigTusk faction would just inherit from the Orc faction, and then change its reputation towards the GreenSkin faction to -100

So I could go with either a parent-child single-faction model, or I could go with multi-faction model
* parent-child would probably be simpler
* multi-faction would allow the player to be members of both the "mercenary guild" and the "scholar's guild" without pissing off one or the other

so this needs to be checked every time a creature spots another creature 
* (although creatures in safe zones like ciites should have this toggled off unless the creature they spot is hostile or something)
* I could probably achieve this by simply setting their Aggression to Peaceful so they're not even checking for hostiles...
* and since this will probably be a sort of 2D List<Faction>, running through it multiple times for each faction would probably be costly
* Maybe a Nested Dictionary would be a better approach? 
    * new Dictionary<Faction, Dictionary<Faction, Reputation>();

So this is all well and good for a disconnected world but I also need nuance for relations between settlements too. 

Also, I don't think following what CoQ does blindly is necessarily going to lead me in the right direction considering the differences in what I want to achieve
* And I think that there is what I need to decide FIRST: what do I want the faction system to achieve? 
* at the most basic level, creatures need to know if they will attack another when spotting it
* at the highest level, factions need to be able to wage war against each other, trade, and form alliances
* And I think that is where the CoQ method all breaks down because it's very simplistic (which is good, but I probably need more)


