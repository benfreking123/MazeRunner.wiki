## Damage Categories (
- Melee
- Projectile (PRORPGITEMS_physical)
- Lightning
- Fire
- Ice
- Energy
- Poison
- Chaos

## Types
- Melee
- Projectile
- Spell
- AOE
- Buff
- Shield
- Movement

## Stats
- Dexterity [Projectile Dmg, Range]
- Intelligence [Skill Dmg, Mana Regen]
- Strength [Melee Dmg, Health]
- Vitality [Armor, Hunger, Hunger-Heal]
- Agility [Move-speed, armor-toughness, attack-speed]
- Wisdom [mana, cooldown]
- Projectile Damage (projectile_damage)
- Cooldown
- Mana
- Mana Modifier (mana_mod)


## Examples
### Baseliner
- Dash (Movement)
- Dart (Physical|Projectile)
- Scatter Bolt (Spell|Lightning)
- Bomb (AOE|Fire)
- Strike (Physical|Melee)

Future Skills:<br>
- Boost (Buff|Movement)

Attributes: plugins\ProSkillAPI\Attributes.yml

## Main Stats
- Strength (health, melee-damage) [Global]
- Vitality (hunger-heal, hunger, armor) [Global]
- Dexterity (skill-damage-projectile-damage,range) [Global]
- Agility (move-speed, armor-toughness)[Global]
- Wisdom (mana, cooldown) [Global]
- Intelligence (skill-damage-spell, mana-regen) [Global]
- Luck (exp)
## Additional Stats
- Skill Cooldown Reduction [Global]
- Movement Speed [Global]
- % AOE Increase [Global]
- % & Mod Skill Damage [Global]
- [Skill, Category, Type]Cooldown Reduction
- Projectile Increase
{Category or Type} % Damage Increase
{Category or Type} + Damage Increase

We have Skills that utilize Attributes from GenItems-ProRPGItems,
Skills Damage Can be upgraded through
skill-damage-<classification>  | The amount of damage done by skills with the specified classification

plugins\ProRPGItems\modules\item_generator\items\MazeRunnerInner
Under skillapi-attributes, you can roll random attributes that are the stats we will use
Defense & Damage Types for the Armor are found here 
Defense and & Damage types can be defined at plugins\ProRPGItems\item_stats

