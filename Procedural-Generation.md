World Generation re-work
For the world gen canvas, I like the URR style of having a check box for each step in the generation process, rather than text above a loading bar which can appear and disappear in an instant. I could still have the smaller loading bar which shows progress within each step
When placing tectonic points, I need to make sure that there’s some minimum distance between them, maybe half their radius
I also want mountains to be more range-like and less blobby

Rivers
Just use a perlin map as the movement cost for A* to make the river start and end at the desired points
Rivers should occasionally have mini island, same for lakes
Rivers can also have lines of stone which generate that gurgling sound 
Need to mark nodes where there is a river as flowing water 
Place some kind of stone at the headwaters of rivers so it’s not spawning from nowhere


Terrain generation
Use Poisson disk sampling for vegetation placement on the local map.
At the end, check for a settlement’s distance to water and if it’s less than 5? And still within its territory, then move it to the waterfront and make it a port town
with the poisson disk sampling I think territory will be removed as an initial factor and only applied at the very end



=> graph rewriting
Metazelda algorithm 
I think I could get a lot of use out of this for procedural quests and campaigns
Shaggy Dev on YouTube for reference
So the first step would be to define the Elements of a quest 
A set of tasks assigned to the player with the motivation of one or more rewards 
Types of rewards
Knowledge
Luxuries
Reputation
Serenity (peace of mind, revenge, justice)
Protection (power)
Conquest
Wealth
Ability (power)
Equipment

# Procedural Campaigns
Each time a new world is created, a new campaign will be generated to give the player a central goal to work towards.

Possible options to include would be to not have a campaign generated, and to start a new campaign in the same world once the existing one is completed

Each campaign will be accompanied with a BBEG who is the figurehead and main antagonist for the campaign
* The BBEG will have a set series of goals and stages, and will advance to the next stage in his plan at set intervals, independent of the player’s actions
* Should the BBEG achieve their goal, it should have wide-reaching impacts on the game world

Because worlds do not reset upon death, the player is able to continue the same campaign should they die midway through.

The ultimate threat of the BBEG, and the length of the campaign will be dependent upon the world size. A Small map will result in a shorter campaign and with a weaker BBEG as compared to a Huge map which will have the strongest BBEGs and the longest campaigns.

When a campaign is generated, it will be given a set number of chapters, with each chapter consisting of multiple quests which start with low intensity until rising to a climactic point at the end of the chapter, and then cooling off at the start of the next, for a series of peaks and valleys in the campaign. 

Each chapter should focus around a central element required to defeat the BBEG, this may include acquiring a powerful ally, defeating the BBEGs lieutenants, finding macguffins, and uncovering the secrets of the BBEG


# Procedural History
https://www.reddit.com/r/howdidtheycodeit/comments/bxurfl/how_does_dwarf_fortress_generate_history_and_make/
https://www.reddit.com/r/d100/comments/sxh3mb/lets_build_d100_political_historical_events/
https://www.dndspeak.com/

Generated history should be a result of both randomness and game systems interacting
Basically if there is a flag for an event to take place, it will, and if not, then a randomly selectd event can take place
Either way, need to ensure that historical events which take place actually have historical impact in shaping the world
	e.g. they're not just stories with zero repercussions
		Civilizations should rise and fall, heros and monsters are born and slain, magical artifacts are created and lost, etc.

Historic Entities
* Historic Figure - person
* Historic Site - place
* Historic Artifact - thing

Need list of random events which can be generated and their Effects
* Will need separate lists for each category - e.g. need to separate Tribe/King/Hero events from each other
* Effects can be as simple as a tribe gaining/losing territory, tibe dispositions changing, etc.
* Effects can also include the destruction of settlements, death of Historic Entities, creation of Historic Entities, and so on

Historical Figure Types
* Leader (of City/Town/Village/Hamlet)
        Generated randomly for each Settlement. Successors become Historical Figures
* Hero/Paragon/Champion (Can be evil or good)
        Generated randomly by chance from each Settlement
* Legendary and Mythic Monsters
        Generated randomly and placed in desired biomes. Claims territory like Settlements

Events relating to settlement
* Attack on Settlement (Siege/Raid)
		(Primary) Results in Stalemate/Withdrawal of Attackers
			Results in a random Tertiary Outcome
		(Primary) Results in Repelling/Routing of Attackers
		(Primary) Results in Defeat of Defenders
			(Secondary) Results in Occupation of Settlement
				Would need to figure out how to manage multi-tribal communities
			(Secondary) Results in Pillaging of Settlement
				(Tertiary) Results in removal of all Historic Artifacts
			(Secondary) Results in Razing of Settlement
				(Tertiary) Complete destruction of settlement and occupants
					Requires Disposition of -75 or less (maybe -50?)

		(Tertiary) Results in transfer of territory from Losers to Winners
		(Tertiary) Results in capture of X Historic Entities from losing tribe (Persons or Artifacts)
		(Tertiary) Results in Death or Destruction of Historic Entities (Persons, Artifacts, Sites)
	
	Reconstruction of a Settlment (not really an instant event)
		have a time dependent upon size of settlement, hamlet and village could be "instant"
		Dependent on the previous Pillaging of said Settlement
	Reconstruction of a Historic Site (non-settlement)
		would first require the desruction of said site and acolytes who would rebuild it
	Establishment of Trade Relations between two Settlements
		Results in increased Disposition between the two
		Requires Disposition of 25+
	Marriage of Historic Entities from two same-tribe Settlements
		Results in huge increase in Disposition
		Requires Disposition 25+
		Requires two unwed offspring of leaders
	Construction of a Historic Site
		Results in registering a new Historic Site
	Establishment of a new Settlement
		Results in registering a new Historic Site
	Expansion of an existing Settlement
		Results in hamlet => village => town => city

Historical Figure Life Events
Copying Caves of Qud, each Historical Figure should have a series of Life Events which outline their experiences and give depth to the world. 

Depending on the nature of these events, they should also have an impact on the world itself by invoking certain events. 
For example, a historical figure (king) sieging a city would leave that mark on the aforementioned city.
The siege would also result in the destruction of said city, or the darkening of relations between the two factions

Each historical figure will have 4-10 Core Life Events which define their actual accomplishments and which have impact on the world. In addition to this, they will have a Birth and Death Life Event. An ill-timed Death Event may result in having fewer Core Life Events.

Each of these Events will also have further effects upon their addition and learning of them
* Learn of Historic Site (upon learning about event)
* Adds new Historic Site (Monument, Building)
* Adds new Historic Artifact (Weapon, Gear)
* Adds new Magic
* Adds a Domain to the Historical Figure
* Adds a Relation to the Historical Figure
* Destruction of Historical Site
* Renaming of Historical Site
* Expansion of/loss of Territory

Example Core Life Events
* Corrupt Minister (CoQ)
* Captured by Bandits (CoQ)
* Killed Bandit Leader / Languished in Captivity
* Inspiring Experience (CoQ)
* Adds new Domain
* Meet Faction (CoQ)
* Become Allies / Become Enemies (Relation)
* Secret Ritual (CoQ)
* Assassinated / Did the Assassinating
* Challenged / Was Challenged
* Won/Lost Life/Leadership role
* Crafted Item
* Adds new Artifact
* Acquired Item
* Adds new Artifact
* Siege
* Liberated City / Razed City
* Lost City / City was Razed
* Warpath
* Expanded Territory
* Was in the warpath, lost territory
* Faction Battle
* Liberate / Subjugate / Was Liberated/Subjugated
* Misfortune
* Lost Artifact / Spouse / Settlement
* Travel Incident
* Accident / Attacked
* Rescued / Captured / Death
* Exiled Shift
* Was Exiled / Returned from Exile
* Marriage

## Tarot-Based Historical Event Generation
This method is really just random selection of preset events but with a little flavor and abstraction.

Within each cycle during history generation, Historical Figures are dealt one tarot card which is randomly dealt as being upright or upside down. Upright means a positive event and upside down means a negative event. 

Each Tarot card will have a list of possible events which can occur based on their meaning (e.g. Lovers card may mean a marriage)

A Minor Arcana card can then be dealt which will further determine the severity of the event

For example, the Joker card can be dealt up or down, and accompanied by a Wand, Cup, Sword, or Pentacle. The suit of the Minor Arcana will determine which of the possible events from the available list is selected, and the number of the Minor Arcana will determine the severity.
