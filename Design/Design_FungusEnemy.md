# How To Design A Group of Enemies For Fungus Cave

< **[Back to Design](../wiki/Design_Home)** >

## Foreword

In this article, we will start from PC's resource list, and ends with a spreadsheet filled with enemy data. See tables below.

![IMG: Dungeon](../wiki/Image/Design_FungusEnemy/EnemyDungeonLevel.png)

Table 1: Enemies on each dungeon level.

![IMG: Data](../wiki/Image/PDesign_FungusEnemy/EnemyData.png)

Table 2: Enemy data.

[Fungus Cave](https://github.com/Bozar/FungusCave) has three dungeon levels. On each level there are four types of enemies (see Table 1, above), who belong to one of three groups: Animal, Ooze and Undead.

Animal:

*   Blood Fly
*   Cursed Frog
*   Scavenger Beetle
*   Carnivorous Beetle

Ooze:

*   Yellow Ooze
*   Acid Ooze

Undead:

*   Swollen Corpse
*   Specter

In order to design a memorable and challenging enemy, the first step is to understand why do we need an enemy?

## Enemy As A Resource Converter

What do enemies do in a game? If we think of everything that PC can use as resource, be it HP, consumables, or remaining time, we can say that enemies act as a resource converter. They consume PC's HP and potions, and reward him with experience points and a shiny flame long sword. A game designer's job is to make such a conversion enjoyable.

Before designing the first enemy for Fungus Cave, I made a list of PC's resource. Some of them are related to our topic.

*   HP
*   Damage
*   Energy restoration
*   Infection rate
*   Infection duration

The next step is to design enemy prototypes following the SSD rule.

## The SSD Rule

SSD refers to Same, Simplified and Different.

*   Enemies should be the Same as PC in the beginning.
*   Enemies should be Simplified.
*   Enemies should be radically Different from each other.

We start from supposing that an enemy is yet another PC. Then we can simplify him in two ways. First, PC can level up. His damage will raise from 1 to 10, but this does not apply to NPCs. Use static data for NPCs to make designing and programming easier. Let's say a goblin always deals 5 damage and a hobgoblin deals 10. Second, PC might be able to swing a flame sword or an ice sword. Things could be simpler for NPCs. Just give the hobgoblin one and only one weapon, the flame sword.

One enemy should be different from another. Again, we can interpret this rule in two ways. We can give every enemy group a unique power. It could be high HP or damage, fast energy restoration, or each attack can definitely infect PC. As you can see in Table 1:

*   Ooze (Yellow Ooze and Acid Ooze) can deal high damage.
*   Undead (Swollen Corpse and Specter) has a lot of HP.

Inside a group, we can set a series of levels. For example:

*   Blood Fly is Level 1 Animal, who has 5 HP and 3 Damage.
*   Cursed Frog is Level 2 Animal, who has 8 HP and 4 Damage.

Actually, we should not deal with game data at this moment. The SSD rule is meant to help us design the enemy framework. We shall fill in the framework with data in our next step.

## Set HP And Damage

Let's consider a simple situation. Suppose PC and NPC stand adjacent to each other, and attacks are guaranteed to hit, then:

*   Who will survive the duel?
*   If PC wins, how many attacks does it take to kill the NPC?

Here exists two resource conversions:

*   PC's Damage --> NPC's HP
*   NPC's Damage --> PC's HP

PC pays 3 points of Damage for NPC's 3 Hit Points. And NPC does the same thing to PC. The first conversion involves two questions:

*   Can we set three values for PC's damage: high, normal and low?
*   How many attacks does it take to kill an NPC with normal or high HP?

In Fungus Cave, PC's normal damage is 2. He can deal at most 3 points of damage or 1 in the worst case. Averagely speaking, PC needs 3 attacks to kill a normal enemy (Animal and Ooze) or 5 to a tank (Undead).

If it takes 3 attacks to kill an enemy, how many hits will PC take in return? If PC acts first, the answer is 2. If the enemy acts first, the answer is 3. This is reflected in `PC Damage - MinHit` and `PC Damage MaxHit` (see Table 2, above). NPC's damage and PC's HP can be decided in three steps:

*   Set three values for NPC's damage: low, normal and high.
*   Based on these values, we can tell how many Hit Point will PC lose during a one-on-one duel.
*   Set PC's max HP that makes sense to the game.

PC in Fungus Cave has at most 10 HP. It means a Level 1 enemy cannot kill PC. But in order to beat a Level 2 enemy, PC needs at least one potion to revive after death. Potion is consumed automatically when PC's HP is below 1 and will usually resotre HP to 10.

## Continue To Set Enemy Data

Enemies can do more things in addition to dealing damage. Blood Fly, for example, has 180% infection rate (`Attack - Rate`) and can restore 400 energy every turn (`Defense - Energy`). Specter's infection duration is reduced by 2 (`Defense - Duraton`) instead of 1 every turn. Such data is specific to Fungus Cave, but I hope you can make your own decisions from now on. :)

< **[Back to Design](../wiki/Design_Home)** >

