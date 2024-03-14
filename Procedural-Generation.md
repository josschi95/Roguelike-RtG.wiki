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

