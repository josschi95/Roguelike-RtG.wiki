### Gas Cloud (Space)
* Gas Clouds slowly diffuse and dissipate over time, flowing to tiles where there is a lower density of gasses.
* The density of a Gas Cloud in a space may determine the magnitude of its effect, or the difficulty to overcome its effect.
* Gasses are classified as either a Contact Gas or an Inhalant Gas
    * Inhalant Gasses can be overcome through some sort of Respirator
        * Also has no effect on creatures which do not breathe (Undead, Constructs, Oozes)
    * Contact Gasses affect anything they are in contact with
    * May just switch this to IsInhalant True/False
* Gas Density ranges from 1 to 100 (0 = no gas)
* Gas is considered a Timed Entity with default Speed
* Each turn, a Gas Cloud entity will evaluate its state and determine whether it remains stagnant, diffuses, or dissipates. 
    * If its density is less than or equal to 10, there is a 50% chance that it dissipates, else it stagnates
    * If its density is greater than 10, it has an X% chance of diffusing into non-wall neighbors, where X is equal to its density, else it stagnates.
* A gas which Dissipates is destroyed
* A gas which Stagnates has its density reduced by 1
* A gas which Diffuses will check all non-wall neighbors and diffuse to all or a random number of neighbors, giving up a random amount between 1 and 30 Density to be spread between those neighbors. In this way, it “spawns” a new gas entity in that tile
    * If a gas entity of the same type already exists in that tile, they join and combine their density.
* Strong winds can repel gasses, pushing the object 1 tile further away from the source. 
* Example Gas Types
    * Confusion (mind effect, confuses)
    * Sleep (mind effect, sleeps)
    * Pacification (mind effect, pacifies)
    * Enraging (mind effect, enrages)
    * Sparkling (no invisible)
    * Poison (poisons)
    * Caustic (acid damage, corrodes equipment)
    * Stun (chance to stun)
    * Fog (lowers visibility)
    * Noxious (sickening)
    * Frost (slows, weak frost damage)
    * Flame (burns)
    * Flammable (no effect until lit)
    * Hot Ash (lowers visibility and burns)
    * Plague (disease)

# Gas Simulation

For gas simulation, I have two approaches that I can take. 
* in the first approach (the simplest) I have a single grid which houses gas and each node holds a type and a density/volume. At the start of each round, each node averages itself with all surrounding neighbors. The major drawback of this approach is that there can only ever be a single type of gas in a node, so the presence of one gas blocks another. 
* In the second approach each instance of a gas in a node is treated as its own entity, so a 5x5 cloud of gas would be 25 separate entities. In the same way, at the start of each round the gas averages it’s density/volume with all surrounding neighbors, spawning a new entity if a gas of that type is not present. This approach is more complicated but allows gasses to mix. 

https://github.com/tmewett/BrogueCE/blob/f5869113c174c50ec5215d46598c72bcbb0a7234/src/brogue/Time.c#L1215

Either approach would use a GasSystem to handle all dynamics, and all actions would be taken at the start of a round. 

Some Gasses would also be flammable, igniting all flammable neighbors when a fire source is introduced. 
