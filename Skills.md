[Editor](https://fabled.magemonkey.studio/) - [Wiki](https://github.com/magemonkeystudio/fabled/wiki)<br>
Class and Skill files are placed in _/home/ec2-user/MazeRunner/MazeRunner Server/plugins/Fabled/dynamic_ <br>
Use Command _/class reload_ to refresh the server
ProSkillAPI Skills using Stats to effect their damage and other components<br>
Skills are modified by [Stats](Stats)
## Player Damage Categories
_Distinction Between Skill Melee Damage and Bow/Sword Hit Damage_
- _vanilla_generic
- Melee
- Projectile (DIVINITY_projectile)
- Lightning
- Fire
- Ice
- Energy

## Player Defense Categories
_Mob's Don't Deal Melee Damage_
- _vanilla_generic (Lvl. 1)
- Projectile (Lvl. 1)
- Lightning (Lvl. 10)
- Fire (Lvl. 10)
- Ice (Lvl. 10)
- Energy (Lvl. 10)

## Mob Defense Categories
_Vanilla Generic and Melee should be tied together, both or none_
_May End up only using Flat Life_
- _vanilla_generic
- Melee
- Projectile (DIVINITY_projectile)
- Lightning
- Fire
- Ice
- Energy

## Mob Damage Categories
_Mob's Don't Deal Melee Damage_
- _vanilla_generic (Lvl. 1)
- Projectile (Lvl. 1)
- Lightning (Lvl. 10)
- Fire (Lvl. 10)
- Ice (Lvl. 10)
- Energy (Lvl. 10)

## Setup
Attributes: plugins\ProSkillAPI\Attributes.yml<br>

We have Skills that utilize Attributes from GenItems-Divinity,<br>
Skills Damage Can be upgraded through<br>
skill-damage-<classification>  | The amount of damage done by skills with the specified classification<br>

plugins\ProRPGItems\modules\item_generator\items\MazeRunnerInner<br>
Under skillapi-attributes, you can roll random attributes that are the stats we will use<br>
Defense & Damage Types for the Armor are found here <br>
Defense and & Damage types can be defined at plugins\ProRPGItems\item_stats<br>


## Gems
Gems apply the permissions through luck permissions to allow for a player to use Fabled Skills<br>
This is through the /slots command made by skript to open a GUI to place gems inside.<br>
These gems are generated through the Divinity Custom Items and droppped by mobs through Drops module.<br>

## Add a New Skill:
Create the skill in fabled editor<br>
Add it to the respective Class<br>
Create the Custom Item through Divinity<br>
Add it to drop tables and phatloot tables<br>
