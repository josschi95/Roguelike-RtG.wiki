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