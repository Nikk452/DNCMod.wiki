# Stats

### STR
Strength would increase the carry capacity of items and mining speed and capability, it is also used to calculate the extra damage you do with your weapon
### CON
Constitution increases your health and Stamina
### DEX
Dexterity would increase your movement speed and is used to calculate melee damage like STR
### INT
Intelligence increases your mana pool
### CHA
Charisma helps to deal with traders and some skills

# Classes
### Fighter:
<div align="left" dir="ltr" style="margin-left:0.0pt;" id="docs-internal-guid-16dfd195-7fff-c70d-7809-8e7fa8b482a0">

Hit point dice: | 1d10 per level
-- | --
Weapon list: (Trined) | All simple weapons, 5 martial weapons and 1 exotic weapon of their choice.
Attack speed: | 10/(fighter level/4 rounded up)
Armor List: | ClothLightMedimum
Stat requirement: | Strength or Dexterity of 15
Speed: | 100%+(2.5% per fighter level)
Trained Skills (T): | 1 strength skill, 1 dexterity skill and 2 skills from any.
Trained Saving Throws (T): | Strength, Dexterity, Constitution
Proficient Saving Throw (P): | Strength

</div>

# Mining

Mining is different from vanilla, each second you mine a roll is thrown to determine your progress, your str stat and mining skill proficiency can contribute to the mining progress

# Combat

When attacking another living object you do an attack vs AC check to determine if attack hit, if AC is lower then you deal damage based on weapon and your dex or str stats mod depends on which is higher.
Full formulas:
```
Attack= 1d20 + (atk||dex)modifier + proficiency
Damage= 1d(weapon max damage) + (atk||dex)modifier
AC= 10 + (dex)modifier + armor

1d20 == 1 -> critical miss
1d20 == 20 -> natural crit
AC > Attack -> Damage x0
AC < Attack -> Damage
AC x2 < Attack -> Damage * crit
Crit = 2
```
# Skills
# Health
Player has 4 hp by default and gets additional hp based on con modifier and level up boost. Some races like dwarfs get double the amount from con.

# Weight
Each player has a carry capacity that is equal STRx15 (in pounds), once 50% of the capacity reached, debuffs are applied according.
The weight system is initializing weight values based on the crafting recipes of items, the value is I grams by default and showing in kg, you can change it to show in lb from your client config.

# Leveling

When killing mobs you gain xp equaled to half their max hp, when killing players you gain half their total xp(including levels)
Mining ores gives small xp as well as smelting items and destroying grown crops.
On lvl up your ho and mana are restores plus you roll for additional hp. The roll depends on your class, Some classes would also give extra speed boost.

# Death

Players are divided to mortals and celestials, by default every player is celestial, upon death the following happens:
### Mortal
If you die as mortal you would loose your character and have to start over however people can revive you with magic.
### Celestial
when dying you can resurrect yourself at the cost of one level, if you die at level zero, no one can revive you so you start over