Major character limitations

Creatures need the Magical Aptitude Trait to be able to take levels in Mage classes. 
All humanoid races have this Trait by default, maybe half of demihumans, and a select few of base monstrous races
Demihumans and monstrous races which do not have this trait likely have a subclass down the line which grants it. However, it may be specific to a single school of magic. 

Magical Aptitude: all
Arcane/Divine/Primal/Occult Aptitude
specific to discipline

Armor comes in sizes and form
default is Medium Humanoid <Armor>
Can have armor custom made for other sizes and forms, but is more expensive
Size also determines cost and amount of material required. A pixie can get away with a single squirrel pelt, a giant may need several bears-worth of leather


Traits
Movement
Flying
the creature has the innate ability to fly
Burrowing
unarmed attacks made by the creature deal increased damage to walls
Swimming
no movement penalty while in water
Web Walker
the creature is unaffected by web hazards
Slime Walker
the creature is unaffected by slime hazards
Needs-Based
Water breathing
the creature can breathe normally while underwater
Unbreathing
the creature has no need to breathe
Vision
Dark vision
can see in complete darkness
Lowlight vision
can see with minimal light
Magic sight
See invisible, see through illusions
Elemental Immunity/Resistance
the creature is immune/ has 50 Resistance to select elemental damage type
Natural Weapons XY
Unarmed attacks made by the creature deal an amount of damage of the type as detailed by this Trait

NPC features
Upon speaking to a character
description of character (physical appearance, type of clothes, cleanliness)
how they hold themselves,
 verbal ticks, 
defining characteristics 
What has changed since last speaking to them? Random Life Events, Non-Random Life Events
(Non) Random Life Events
each time that the player returns to speak to an NPC, there is a chance that they had a life event occur. These can be anything from a new scar due to a farming accident, to the birth of a child or death of a spouse. 
Minimum time for one of these to occur should be 1 week (ten day)
Chance = days since last speaking - 10


Character class
int ID
Physical characteristics
Mental characteristics
both of these are just an array of ints 
Physical[
Race,
Gender,
Occupation (general?)
Height
Weight
Head hair
Color
Face hair
Color
Skin color
Etc. 
]
The first number would be checked (race) and based on that template is how the rest of the numbers can be interpreted
Mental[
Mercy
Kindness
Justice
Education
Religion
etc. 
]
Values can be either 0-10 or -10 to 10
Either way, all words need to be consistent in higher number = better
A dictionary of relationships with the key being the other character’s ID, and the value being a Relationship class which holds relevant values
Relationship{
Type (mother, father, rival, business partner)
Disposition - their feelings towards them
}



