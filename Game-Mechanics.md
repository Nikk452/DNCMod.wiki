# Stats

### STR
Strength would increase the carry capacity of items and mining speed and capability, it is also used to calculate the extra damage you do with your weapon
### CON
Constitution increases your health based on the con modifier
### DEX
Dexterity would increase your AC and is used to calculate melee damage like STR
### INT
Intelligence increases your mana pool
### CHA
Charisma helps to deal with traders and some skills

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
Each player has a carry capacity that is equal STRx15 (in pounds), once 50% of the capacity reached, debuffs are applied accordingly.
The weight system is initializing weight values based on the crafting recipes of items, the value is in grams by default and showing in kg, you can change it to show in lb from your client config.

# Leveling

When killing mobs you gain xp equaled to half their max hp, when killing players you gain half their total xp(including levels)
Mining ores gives small xp as well as smelting items and destroying grown crops.
On lvl up your hp and mana are restored plus you roll for additional hp. The roll depends on your class, Some classes would also give extra speed boost.

# Death

Players are divided to mortals and celestials, by default every player is celestial, upon death the following happens:
### Mortal
If you die as mortal you would loose your character and have to start over however people can revive you with magic.
### Celestial
when dying you can resurrect yourself at the cost of one level, if you die at level zero, no one can revive you so you start over

# XP Sharing
When any living being dies they drop all their xp, half that xp goes to mother nature, other half is distributed among all living beings in range of 5 chunks. In addition every mob other than player gets 1 xp per 60 min, players get 1 per 6 min