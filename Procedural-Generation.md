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
*        Generated randomly for each Settlement. Successors become Historical Figures

* Hero/Paragon/Champion (Can be evil or good)
*        Generated randomly by chance from each Settlement

* Legendary and Mythic Monsters
*        Generated randomly and placed in desired biomes. Claims territory like Settlements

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

# Procedural Quests

Procedural quests should be locked down as an implemented feature before procedural campaigns becomes a thing

When a quest is generated, it is not “activated” until the player learns of it, whether through rumors or directly. In this way, timed quests aren’t discarded unnecessarily, but once the player learns of a quest, it has a timer that can run out and select an auto-resolution option. 

Two Overarching Categories
* Reactive: a quest generated as a result of another actor’s actions. (e.g. plague outbreak, goblin raid)
* Active: a quest generated as a result of conditions being met for an actor (e.g. territory expansion)
* In Maslow’s hierarchy, Reactive would fall under the bottom two categories (physiological needs, and safety) while Active would fall above that


Notes on Quest Design
* The biggest issue with procedural quests is they're implemented to be introduced and completed with no influence from or impact on the rest of the story or game. It doesn't matter how many twists there are (surprise location, bonus enemies, etc.), a quest to save a nameless NPC from a nameless villian in a nameless cave, and which results in all previous instances disappearing afterwards, is not engaging.

Essential Elements of Quest Design
* Source: Where is the quest coming from?
An official quest given by an NPC
An unofficial quest to find place/thing mentioned in a tome/statue/engraving
* Reason for quest existing
* Goal: What must the player do to complete the quest?
Fetch/Delivery Quest (Obtain an item and/or take said item to a person/place)
Protect Quest (Escort person, defend person/location/thing from enemies)
Destroy Quest (Kill person/monster, destroy item/artifact, destroy town defenses/raze village)
Discovery Quest (Solve a mystery/crime, Scout out passage/encampment/region, research source of curse/ailment)
Negotiation Quest (Diplomacy, Intrigue, and Trade. Broker a peace treaty, alliance, or trade deal between two parties)
These each can be broken down further into more exact requirements, and combined into a multi-phase quest
* Subject: What is the central object of the quest?
A person/place/thing or possibly knowledge
* Location: Where does the quest primarily take place?
The quest may start, develop, and end in a single room, or may start and end on opposite ends of the world
Most quests should be limited to the same region
* Opposition: who/what is the primary antagonist for this quest and how do they tie in?
* (Time) Restrictions
Does the quest require action to be taken at or before a specific time?
Time limits should be reasonably set so that the player always has enough time  to reach the destination on foot
* Cause: What is the reason for this quest being created?
Why must the item be obtained/delivered/destroyed?
Why does the person need an escort/protection/need to be killed?
Why does the location need to be discovered/protected/destroyed/scouted?
* Journey: What happens on the way to/from the quest destination?
* Outcome !!! : What happens when the player succeeds/fails?
Both of these are equally important
What material worth does the player lose or gain?
What knowledge does the player gain? About the world, about the parties involved
What social connections are made/lost/improved/worsened?
Victory doesn't always result in a positive, and Defeat doesn't always result in a negative

!!! In reference to all of the notes below, I think the best approach may be a combination of what's listed below
* Use multiple methods to generate quests, a Needs/Desires-based system, and Event-based system, and add in a randomly generated system as well
* Generated history should play a role in quest generation: obtain historical artifacts, uncover lost sites, and so on
	These could be 'granted' through archaeologists, scholars, or reading history texts

System-Generated Quests
* Rather than generating quests through a "pick one in each column" random generation technique,
	quests could be genereated as the direct result of in-game systems creating needs and notable events
* So how would I do this?
* A QuestRequest is generated when an NPC has a desire or need that they are unable to satisfy
	Need some sort of behaviour-tree system to determine what type of quest is generate
		What are all of the ways that the need can be resolved?
			Do any of these methods align with/oppose the NPCs behaviour?

Quests should be generated based on either A) Need or B) Desire
* Each NPC/Group should be tracking both. Needs are simple, Desires are slightly more complicated. Possibly use Maslow's Hierarchy? Each day check
	Physiological Needs
	* Enough food?
	* Enough water?
	* Enough buildings for all occupants?
	Safety Needs
	* Are there bandits or monsters nearby or threatening self/settlement?
	* Resource Safety Net - are production and stockpile levels at an adequate level? Need to be some % based on total population, extrapolated out
	- Is the self/settlement health? Plague? Infection? Injury
	- Is there an outstanding threat of harm - generated by the presence of monsters and bandits
	- Is there a threat to property? Another settlement encroaching on territory
	Love and Belonging
	- Does the NPC have a partner?
	- Does the NPC belong to a collective?
	Esteem
	- What does the NPC need to gain respect?
	- What does the NPC need to gain status and recognition?
	- What does the NPC need to gain strength?
	- Does the NPC have freedom?

The village elder or whatever title they hold should be the one managing Physiological and Safety Needs
- Whether the village is in need of resources or requires an entity or group to be removed, negotiated with, etc.
- Individual NPCs shouldn't have to worry about day-to-day needs like these unless a flag goes up that they're now starving

Individual NPCs will manage their desires
- Desire for a partner/children
- Desire to be a part of a collective
- Desire for respect, for status, for recognition
- Desire for strength and freedom

Alternatively, generate quests through events?
- Monster/Bandit attacks/sightings on the road/nearby prompt a kill quest
	- add in specifics whether just a sighting, if there have been casualties, where it was spotted
- A settlement's resource stores drop below a certain percentage/Production Rate < Consumption Rate
	- Prompts Negotiation Quest to trade with nearby settlement
	- Prompts Kill quest to remove hostiles from a resource site previously ignored
	- Prompts Negotiation Quest to request aid from larger, allied settlement
- A plague or curse has descended upon a village, need magic/medicine
	- Prompts Fetch Quest for medicine
	- Prompts Escort Quest to bring in cleric/doctor
	- Prompts Discovery Quest to uncover source of Plage/Curse 
- (Need) A curse/possession has taken hold of an NPC, they must be excorcised. 

	A village has a deficiency in food/water production - they generate a Fetch quest for said goods
	A village has a deficiency in food/water production as the result of: A monster, a competing tribe, 	

	A Fetch quest may be generated when an NPC comes into contact with a tome that mentions an artifact
	A Delivery quest may be generated when an NPC refuses to travel to sell an item
	A Delivery quest may be generated when an NPC needs to make an offering? 
	An Escort quest may be generated when an NPC tries to travel somewhere but the Perceived Safety Rating of the route is too high
	A Defend quest may be generated when a village learns of an incoming raid/attack

# Procedural Magic System

- Reference The Burning Wheel Magic Burner
	Magic Systems - how it is cast
- Biggest thing is that it has to fit into a tick/turn-based system
	e.g. a spell that takes 5 ticks to cast is possible but also incredibly limited
	at the same time, I also need to figure out how real-time tick-based combat will work
		is it... an action of any type (move 1 square, attack, use item) is a turn? 
			Severely limits movement and favors range
				maybe that's a good thing for ranged combat?

Braindump
- Magic is divided into Sources and Schools
- The Source is how the spell is created
	expending energy (mana, Evocation?), a corporal offering (blood magic), devotion (divine, Invocation?), spirits (spirit(ual)), etc.
- The Schools determine the broad category for spell effects
	Conjuration, Necromancy, Elementalism, etc.
- Theoretically, all sources can have all schools, but there should be limitiation (e.g. life deity doesn't like necromancy)
- Pros and Cons of each Source?
	Evocation - cost mana, mana potions, straightforward
		Learn spells actively, possibly convert from other Sources
	Invocation - "endless" casting, limited by devotion to that single deity, requires upkeep and evangelicization(?)
		Learn new spells as devotion to deity increases
		(Will also need to generate list of spells for each deity(Which will also be procedurally generated))
			Deities can be Meta-Physical (created from nothing) or Ascendant (a mortal being who arose to godhood through action or collective worship)
	Spirit - Requires communing with and offerings to the region's Primordial (Ancient Nature Spirit), otherwise same as Invocation minus casting time
		
	Shaman - All spells are instants, casting requires the use of Tokens/Effigies/Totems which are created through Rituals
	Corporal - can use own or spilt blood to cast, using own blood costs HP

Spell Casting
- Spells can be cast in 3 forms (placeholder names)
	Instant: immediately cast the spell
	Bloom: Cast the spell over a sequence of turns, resulting in a more powerful effect
		Increase in effect needs to outweigh just repeatedly casting the spell consecutive times
	Ritual: Cast the spell over a long period of time, not viable in combat
		May remove or modify the cost of the spell

Source should affect the casting
	e.g. Evocation Rituals don't cost Mana, Invocations cannot be Instant (literally praying), all Shaman spells are Instant, 

Spell Properties
- Effect (duh), magnitude, target, range, duration, cost

The generation of magic could also be linked directly to the generated civilizations of the world,
	so a world with no civilizations would have no magic
	a civilization that worhsips deity A who has a domain of B would generate Divine spells of that comain

# Mysteries
Each needs to fall into a template which will determine how it is set up

Theft of a valuable item
* needs item of interest, could be anything with a standardized value of 100+
* Needs owner of said item
* Needs person who wants that item

Murder mystery
* needs murderer
* Needs victim
* Needs cause of death- tied to murderer
* Needs reason- this could be tricky

Monster Hunt
* this is entirely dependent on the monster
* Signs begin appearing around the settlement which are semi unique to each monster
* Lair or regional effects: manifests in appearance or disappearance of items, villagers, monsters. Changes in the behavior of monsters or villagers 
* Finding the lair is an easier step
* Identifying the monster (and thus it’s strengths and weaknesses) should be the harder step

Missing persons case
* this could evolve into either a monster hunt or a murder mystery
