[Editor](https://fabled.magemonkey.studio/) - [Wiki](https://github.com/magemonkeystudio/fabled/wiki)<br>
Class and Skill files are placed in _/home/ec2-user/MazeRunner/MazeRunner Server/plugins/Fabled/dynamic_ <br>
Use Command _/class reload_ to refresh the server
ProSkillAPI Skills using Stats to effect their damage and other components<br>
Skills are modified by [Stats](Stats)
## Damage Categories
- Melee
- Projectile (PRORPGITEMS_physical)
- Lightning
- Fire
- Ice
- Energy
- Poison
- Chaos


## Examples
### Baseliner
- Dash (Movement)
- Dart (Physical|Projectile)
- Scatter Bolt (Spell|Lightning)
- Bomb (AOE|Fire)
- Strike (Physical|Melee)

Future Skills:<br>
- Boost (Buff|Movement)<br>

## Setup
Attributes: plugins\ProSkillAPI\Attributes.yml<br>

We have Skills that utilize Attributes from GenItems-ProRPGItems,<br>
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
