This page is here for historical purposes. It was written in August of 2016 when the game was originally being planned. Please keep in mind that most of the ideas seen here are not relevant to the current plans for the game and never saw the light of day.

***

Welcome to the Star Wars: A Rogue's Story wiki!

The main purpose of this wiki is to outline features that need to be added/completed before 1.0.

Please note that this page is still under construction and is nowhere near completion.

Content here is listed alphabetically.

* [Attributes](https://github.com/roocey/Star-Wars-A-Rogue-s-Story/wiki/Old-Home-Page#attributes)
* [Challenge rating](https://github.com/roocey/Star-Wars-A-Rogue-s-Story/wiki/Old-Home-Page#challenge-rating)
* [Character creation](https://github.com/roocey/Star-Wars-A-Rogue-s-Story/wiki/Old-Home-Page#character-creation)
* [Galaxy](https://github.com/roocey/Star-Wars-A-Rogue-s-Story/wiki/Old-Home-Page#galaxy)
* [Planets](https://github.com/roocey/Star-Wars-A-Rogue-s-Story/wiki/Old-Home-Page#planets)
* [Skills](https://github.com/roocey/Star-Wars-A-Rogue-s-Story/wiki/Old-Home-Page#skills)

## Content

### Attributes

The player will have five attributes: Agility (AGI), Constitution (CON), Dexterity (DEX), Force (FOR), and Strength (STR).

Attributes will be represented on a percentage scale that typically ranges from 0 to 100%. Certain status effects may cause attributes to fall below 0% (but never below -100%).

Agility will represent the majority of the player's ability to avoid incoming. An AGI score of 35% is roughly equivalent to a 35% chance to dodge an incoming attack or Force power. 

Constitution will allow the player to earn more hit points from leveling up (+1 per 20% [+5 per level @ 100%]) and increase their rate of regeneration. A player with 0% CON will regenerate 1% of their HP per turn. A player with 100% CON will regenerate 2% of their HP per turn.

Dexterity makes up a part of the player's to-hit score. By default, both the player and their foes have a 60% chance to hit. Dexterity is added to this chance and the target's ability to dodge is subtracted from it.

Force is the player's overall connection to the Force. A higher Force score will grant the player more Force points (FP), FP regeneration, and Force power success rate. Force will also give the player a chance to sense enemies that aren't in sight (Force sense).

Strength represents the player's ability to exploit targets and deal bonus damage. Strength can be thought of as critical strike chance. If the player has a Strength score of 60%, there is a 60% chance they will add one die to their damage roll. For example, if the player normally deals 1d8 damage, they will deal 2d8 damage 60% of the time.

### Challenge rating

Because the game isn't strictly linear there is a compelling need to ensure that some degree of challenge is maintained. The map generator will likely use a challenge rating system to determine the appropriate type and number of enemies to place.

A possible formula for challenge rating: (player_level + dungeon_floor + planetary_bonus)/2. Player level is literally just the player's character level. The "dungeon floor" is how many levels of the current planet the player has done. The planetary bonus can be thought of as a subcategory of the dungeon floor that is meant for more challenging planets. For example, a planet that unlocks at player level 10 might have a planetary bonus value of 10.

A level 6 player entering the 4th floor of a planet with a planetary bonus of 2 would encounter a challenge rating of 6 ([6+4+2]/2). That challenge rating will inform the map maker what types of enemies to spawn, how many to spawn, what the average quality of the loot should be, and what kind of "interesting" objects to spawn.

Note that the challenge rating system will try to keep the challenge varied. For example, a level 8 player still on the starting planet is likely to encounter a great number of very weak enemies. If that same player traveled to a planet meant for level 10 players, they would encounter a smaller number of difficult enemies.

### Character creation

The current goal is to allow the player to select between 5 different species and 5 different professions.

Species and professions will provide the player with unique combinations of attributes, feats, and skill accessibility. 

### Galaxy

The player should be able to find spaceports on the individual levels of planets that allow them to travel to other planets.

Planets will be added to the spaceport menu as the player advances in level. 

Traveling between planets should cost credits. More challenging planets should cost more credits and require the player to be a higher level before appearing in the spaceport menu.

### Planets

The game represents "dungeons" as planets. The individual "floors" of a planet are similar to a traditional Roguelike dungeon.

Every planet should have their own unique terrain features. For example, Hoth has large piles of snow that block the player's vision. These piles of snow can be destroyed via movement. Other possible examples of unique terrain include water, ice, lava, wind, poisonous gas (e.g., Bespin), or crystal formations.

Every planet should have its own pool of unique content. This includes unique items and enemies. It also includes more thematic ideas. For example, the player might be able to discover a special floor on Tatooine that represents Jabba's Palace.

### Skills

Skills represent a player's ability to do some specific things, typically within a category of tools (although not always). There are some generic skills - like "Dodging" - but there will likely be more narrow skills such as "1H Melee".

Skill design is incomplete at best, but below is an example of what a skill might look like.

1H Melee
* Unskilled: -10 accuracy
* Novice: no bonuses or penalties
* Adept: +3 accuracy & +1 damage
* Expert: +6 accuracy, +2 damage, and +1 blows per round
* Master: +9 accuracy, +3 damage, and +2 blows per round

Most players will start Unskilled or Novice in every skill, depending on the player's profession. The player's profession will also determine the maximum attainable rating in a skill. For example, a melee-focused profession might allow the player to Master 1H Melee, but a ranged-focused one would likely cap out at Novice or Adept. 

All professions can obtain at least Novice ranking in every skill.

The exact method of advancing skills is not yet decided, but it will very likely be tied to the player's experience level. There should be no "level 1 masters". Master and even Expert should feel like real, strategic investments while the earlier ranks will be much more casually available. 